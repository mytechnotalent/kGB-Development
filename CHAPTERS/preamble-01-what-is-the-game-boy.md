# Preamble 1 - What Is the Game Boy?

By the end of this preamble you will have a working mental picture of the DMG hardware: the SM83 CPU, the PPU, the memory map and the cartridge that kGB runs on.

Before we write code for a machine, we should know the machine. The original Game Boy, codenamed DMG (for "Dot Matrix Game"), is a wonderfully small computer. It has one 8-bit CPU, a dedicated picture processor, a few kilobytes of RAM, and a cartridge slot. There is no operating system, no filesystem, and no multitasking. When you write kGB you are the only program running, and you talk to the hardware directly. That is intimidating for about an hour and then it becomes the best part.

## The CPU

At the center is a Sharp SM83, an 8-bit processor clocked around 4 MHz. "8-bit" means its natural unit of work is one byte: it adds bytes, compares bytes, and moves bytes between a handful of registers and memory. It can pair some of its registers to hold 16-bit addresses, which is how it reaches across a 64 KiB address space, but the arithmetic it does is fundamentally byte-sized. The SM83 is a close cousin of the Z80 and the Intel 8080, sharing much of their flavor while dropping some features and adding a few of its own; Preamble 3 covers exactly how it differs.

The CPU is little-endian. When it stores a 16-bit value in memory, the low byte goes first. You can see this in kGB's own header: the entry point jumps to `Start`, which lives at address `$0150`, and the two bytes that encode that address appear in the ROM as `50 01` -- low byte, then high byte. Keep that order in mind; it shows up everywhere, including in the RNG state and the level pointers.

## The PPU

The CPU does not draw pixels. A separate picture processing unit, the PPU, scans out a 160 by 144 pixel screen in four shades of gray, sixty times a second. You never set individual pixels. Instead you give the PPU two kinds of graphics and it composes the frame for you.

The first kind is **tiles**: 8 by 8 pixel blocks of graphics stored in video RAM starting at `$8000`. kGB defines a small set of them -- tile 1 is the player, tile 2 an enemy, tile 3 a bullet -- plus a font for the on-screen text, with the digits `0` through `9` living at tile indices 16 through 25. The second kind is a **background map**, a grid of tile numbers the PPU tiles across the screen. kGB writes its heads-up display onto the top row of that map at `$9800`, so at boot the screen reads `L1 S000 H100`.

On top of the background the PPU draws **sprites**: freely positioned 8 by 8 objects described by a table called OAM (Object Attribute Memory). kGB uses four sprites -- the player, two enemies, and the bullet -- and moves them by changing their coordinates every frame. The PPU reads palettes to decide which gray each pixel becomes; kGB programs its background and object palettes to the value `$E4`, a standard darkest-to-lightest ramp.

## Memory and the cartridge

Everything the CPU can touch lives in one flat 64 KiB address space, and different regions of that space are wired to different hardware. The cartridge ROM is mapped at the bottom, from `$0000`, so the code you assemble is literally what the CPU fetches and runs. Video RAM, work RAM, the sprite table and the hardware control registers each occupy their own fixed range higher up. Preamble 4 walks the whole map; for now the point is that reading or writing an address is how you reach every part of the machine.

kGB ships as the simplest possible cartridge: 32 KiB of ROM, no memory-bank controller, no save RAM, no battery. The entire game -- code, graphics, level tables, everything -- fits in those 32768 bytes, and because there is only one ROM bank, a byte's position in the file is the same as its address in the CPU. That one-to-one mapping is why we can dump the ROM with `xxd` and read it as if it were memory.

## Try it

You do not need to understand any instructions yet to confirm the PPU turned on. Build the ROM and read the LCD control register after boot with a tiny PyBoy probe:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
print(hex(pb.memory[0xFF40]))   # rLCDC, the LCD control register
pb.stop(save=False)
```

Run it after `./build.sh` and you should see:

```bash
0x93
```

That value, `$93`, means the PPU is on, drawing the background from tiles at `$8000` with objects enabled -- exactly the hardware state kGB sets up at boot. You just read the CPU's picture settings straight out of its address space, which is the whole game in miniature.

---
[&lt;- Previous](preamble-00-setup.md) | [Home](README.md) | [Next -&gt;](preamble-02-binary-and-hexadecimal.md)
