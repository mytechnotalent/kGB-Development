# Preamble 4 - The Memory Map

By the end of this preamble you will know every region of the Game Boy's address space -- ROM, VRAM, WRAM, OAM, HRAM and the I/O registers -- and what kGB keeps in each.

The SM83 reaches everything through one flat 64 KiB address space, from `$0000` to `$FFFF`. There is no separate "I/O space" and no memory protection; a single `ld` can touch cartridge code, video memory, or a hardware control register depending only on the address. The machine's design lives entirely in how that address space is carved up, because each region is wired to different hardware. Learn the map once and you will know where every byte in the book belongs.

## The regions

From the bottom of the address space up:

- **`$0000`-`$7FFF` -- ROM.** The cartridge. On kGB this is a single 32 KiB bank, so a byte's address equals its offset in `kgb.gb`. All code, the level tables, and the tile graphics live here, and it is read-only at runtime. The CPU starts executing at `$0100`; the interrupt vectors, including VBlank at `$0040`, sit just below.
- **`$8000`-`$9FFF` -- VRAM (video RAM).** The PPU's memory. kGB's tile graphics load to `$8000` and the background map it draws the HUD into starts at `$9800`. You can only safely write here while the LCD is off or during VBlank, which shapes a lot of the game's timing.
- **`$A000`-`$BFFF` -- external (cartridge) RAM.** Where a cartridge with a save chip would map its battery-backed RAM. kGB is ROM-only with no RAM and no battery, so this region is simply unused; the game saves progress with passwords instead.
- **`$C000`-`$DFFF` -- WRAM (work RAM).** The console's own 8 KiB of read/write memory, and the home of every piece of mutable game state. All of kGB's variables live in the first page here.
- **`$FE00`-`$FE9F` -- OAM.** Object Attribute Memory, the PPU's 160-byte sprite table. kGB does not poke it directly; it builds a copy in WRAM and lets DMA fill it (see below).
- **`$FF00`-`$FF7F` -- I/O registers.** The hardware control panel. Writing `$FF40` configures the LCD; `$FF47` sets the background palette; `$FF00` reads the joypad. These are not memory, they are the hardware, mapped so that `ld` reaches it.
- **`$FF80`-`$FFFE` -- HRAM (high RAM).** 127 bytes of fast scratch memory. It stays accessible even during OAM DMA, which is why kGB copies a tiny DMA routine here and runs it from `$FF80`. It is also where the stack lives, which is why `Start` sets `SP` to `$FFFE`, the top of HRAM.
- **`$FFFF` -- the interrupt enable register.** One special byte at the very top, deciding which interrupts may fire. kGB sets it to `$01`, enabling VBlank alone.

## Where kGB keeps its state

Every variable in the game is a named WRAM address, and they are packed into one tidy block starting at `$C000`. The shadow sprite table comes first, then a run of one- and two-byte variables:

```asm
DEF wShadowOAM    EQU $C000                            ; shadow OAM, 160 bytes ($C000-$C09F)
DEF wInput        EQU $C0A0                            ; current pressed-button bitmask
DEF wPlayerX      EQU $C0A2                            ; player X position in pixels
DEF wPlayerY      EQU $C0A3                            ; player Y position in pixels
DEF wRNG          EQU $C0A5                            ; 16-bit RNG state ($C0A5-$C0A6)
DEF wHealth       EQU $C0A7                            ; player health
DEF wScore        EQU $C0A8                            ; enemies defeated this run
DEF wLevel        EQU $C0A9                            ; current level number (1-based)
```

The 160-byte `wShadowOAM` at `$C000` is a working copy of the sprite table. kGB edits it freely in WRAM, then during VBlank a DMA transfer copies all 160 bytes into the real OAM at `$FE00` in one burst. That is why the shadow copy exists at all: writing OAM directly is restricted, but DMA-ing a WRAM buffer into it is fast and safe. The rest of the block is the live game: the player's position and facing, the random-number state, health, score, level, the enemies, the bullet, the password bytes at `wPassword` (`$C0B6`), and the two self-check results, `wResult` at `$C0B4` and `wSelfTest` at `$C0BA`.

Because these are fixed addresses, you can watch the game's mind from outside it with an emulator, which is exactly what the test harness does.

## Try it

Boot the ROM headless and read three variables straight out of the WRAM map:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
print(pb.memory[0xC0A2], pb.memory[0xC0A7], pb.memory[0xC0A9])  # X, health, level
pb.stop(save=False)
```

After `./build.sh`, you should see:

```bash
80 100 1
```

Those are `wPlayerX`, `wHealth` and `wLevel`: the player starts at X 80 with 100 health on level 1, precisely the values the game writes when it initialises its state. You just read the running game's variables by name and address, with no access to its code -- the map is the interface.

---
[&lt;- Previous](preamble-03-the-sharp-sm83-cpu.md) | [Home](README.md) | [Next -&gt;](preamble-05-sm83-assembly-basics.md)
