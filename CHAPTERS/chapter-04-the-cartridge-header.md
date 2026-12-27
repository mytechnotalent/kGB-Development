# Chapter 4 - The Cartridge Header

By the end of this chapter you will have written header.asm, placing the entry point at $0100, reserving the header region, and installing the VBlank vector.

Every Game Boy cartridge begins at a fixed, non-negotiable place. When the DMG boot ROM finishes scrolling the Nintendo logo, it jumps to address `$0100` and starts running whatever it finds there. So the very first code we write is not game logic at all: it is a tiny launch pad that sits at `$0100`, hops over the reserved header region, and lands in our real start-up routine. This is `header.asm`, the first module in the link order.

Two facts shape the whole file. First, the bytes from `$0100` to `$014F` are reserved: the entry point gets only four bytes at `$0100`, and everything from `$0104` to `$014F` holds the Nintendo logo, the title and the checksums that rgbfix fills in. Second, the CPU's interrupt vectors live even lower, at fixed addresses, and the VBlank vector is at `$0040`. We place code at both spots using `SECTION` with an explicit address.

## The entry point

We start the file with the section that owns `$0100`:

```asm
SECTION "Header", ROM0[$0100]
  nop                                                 ; required no-op before the jump
  jp   Start                                          ; jump to the program start
  ds   $0150 - @, $00                                 ; reserve the rest of the header
```

`SECTION "Header", ROM0[$0100]` tells the linker to place this code in bank 0 starting at exactly `$0100`. On a ROM-only cartridge bank 0 is mapped so that a file offset equals its address, so this code really does land at byte `0x100` of `kgb.gb`.

The three lines are the standard Game Boy entry point. The `nop` is a one-byte no-operation; the convention is a `nop` followed by a jump, and the boot ROM expects exactly this shape. The `jp Start` is the leap into our real initialisation routine, which we write much later in `main.asm`. At this point `Start` is just a name; the linker resolves it once every module is assembled, which is why the project links as a whole rather than file by file.

The third line is the clever one. `ds $0150 - @, $00` reserves storage: `ds` means "define space", the `@` symbol is the current address, and `$0150 - @` is therefore however many bytes remain between here and `$0150`. We fill them with `$00`. This single directive pads across the entire reserved header region, from just after our jump all the way to the end of the header at `$014F`, so our next byte of code cannot accidentally collide with the logo or the checksums. We do not write the logo or the title bytes ourselves; `rgbfix -v -p 0xFF` stamps the Nintendo logo and computes the header checksum into `$014D` at build time. That is also why, after any byte patch to the ROM, you must re-run rgbfix: a bad header checksum makes a real Game Boy, and PyBoy, reject the cartridge.

## The VBlank vector

The second section handles interrupts:

```asm
SECTION "VBlank Interrupt", ROM0[$0040]
  jp   VBlank_Handler                                 ; jump to the VBlank handler
```

The SM83 has a small table of interrupt vectors at low, fixed addresses, and the VBlank interrupt, the one that fires each time the display finishes a frame, vectors through `$0040`. There are only eight bytes between one vector and the next, not enough room for real work, so the standard move is to put a single `jp` there that redirects to a full handler elsewhere. We jump to `VBlank_Handler`, which we will write in Chapter 18 (Video); it is the routine that pushes our shadow OAM into the hardware and redraws the HUD once per frame.

By placing this section at `$0040` explicitly, we reserve that vector now, before the handler exists. As with `Start`, the name `VBlank_Handler` is resolved at link time. The running game enables exactly this one interrupt: `IE = $01`, the VBlank bit alone.

That is the entire header: three instructions and a vector. Small as it is, it is load-bearing. Get the entry point's address or shape wrong and the cartridge never starts; forget to reserve the header space and the logo gets overwritten and the boot ROM refuses to hand over control.

## Try it

Build the full ROM and inspect the first bytes with a hex dump:

```bash
./build.sh
xxd -s 0x100 -l 8 kgb.gb
```

You should see the entry point at offset `0x100`:

```bash
00000100: 00c3 5001 ceed 6666                      ..P...ff
```

Read the first four bytes as instructions: `00` is the `nop`, `c3` is `jp`, and the next two bytes `50 01` are the little-endian address `$0150`, the real location of `Start` just past the reserved header. The bytes that follow, `ce ed 66 66`, are not ours: they are the start of the Nintendo logo, which `rgbfix` stamped into the header region from `$0104` onward, right on top of the space our `ds` reserved. That is exactly why we reserved it: our code stops at the jump and leaves the header bytes for rgbfix to own. Now look at the VBlank vector:

```bash
xxd -s 0x40 -l 3 kgb.gb
```

It begins with `c3`, a `jp`, confirming our redirect is sitting at `$0040` exactly where the hardware will look for it.

---
[<- Previous](chapter-03-constants-inc.md) | [Home](README.md) | [Next ->](chapter-05-oam-dma.md)
