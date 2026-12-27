# Chapter 2 - hardware.inc

By the end of this chapter you will have written hardware.inc, giving a readable name to every Game Boy register and bit the engine touches.

The Game Boy talks to its own hardware through fixed memory addresses. Writing `$FF40` to turn the screen on works, but a program full of bare addresses is unreadable and easy to get wrong. So the first file we actually write is a dictionary: a set of `DEF ... EQU` definitions that give each address and each meaningful bit a name. `EQU` creates a compile-time constant; it costs nothing at run time, because the assembler substitutes the number wherever we use the name.

We only define what kGB uses. A full hardware include would list dozens of registers, but keeping this file to exactly what the game touches makes it a map of the engine's surface area.

## The registers

We open `src/hardware.inc` with the I/O register addresses:

```asm
DEF rP1    EQU $FF00                                   ; joypad register
DEF rDIV   EQU $FF04                                   ; divider register
DEF rIF    EQU $FF0F                                   ; interrupt flag register
DEF rLCDC  EQU $FF40                                   ; LCD control register
DEF rSTAT  EQU $FF41                                   ; LCD status register
DEF rSCY   EQU $FF42                                   ; background scroll Y
DEF rSCX   EQU $FF43                                   ; background scroll X
DEF rLY    EQU $FF44                                   ; LCD scanline register
DEF rDMA   EQU $FF46                                   ; OAM DMA start register
DEF rBGP   EQU $FF47                                   ; background palette
DEF rOBP0  EQU $FF48                                   ; object palette 0
DEF rOBP1  EQU $FF49                                   ; object palette 1
DEF rIE    EQU $FFFF                                   ; interrupt enable register
```

The `r` prefix is a convention meaning "register". Every one of these lives in the high page from `$FF00` upward, which the CPU can reach with the fast `ldh` instruction. `rP1` is the joypad; we strobe it in Chapter 6. `rDIV` is a free-running counter we will use as a seed source. `rIF` and `rIE` are the interrupt flag and enable registers. The block from `rLCDC` through `rOBP1` is the display: control, status, the two scroll registers, the current scanline `rLY`, the DMA trigger `rDMA`, and the three palettes. We will meet each one as the module that needs it arrives.

## The LCD control bits

A register's address is only half the story; we also need to know what its bits mean. `rLCDC` is a bitfield, so we name the bits the game sets:

```asm
DEF LCDCF_ON      EQU %10000000                        ; LCD on
DEF LCDCF_BG8000  EQU %00010000                        ; BG/Window tile data at $8000
DEF LCDCF_OBJON   EQU %00000010                        ; objects on
DEF LCDCF_BGON    EQU %00000001                        ; background on
```

The `%` prefix is binary, which makes a bitfield far clearer than hex. `LCDCF_ON` is bit 7, the master switch for the whole display. `LCDCF_BG8000` selects the `$8000` addressing mode for background tile data, so tile numbers are read as unsigned from `$8000`. `LCDCF_OBJON` enables sprites and `LCDCF_BGON` enables the background. When kGB turns the screen on it ORs these together, and the result is the `LCDC` value `$93` that the running game holds.

## The interrupt and joypad bits

Two more small groups finish the file. First the one interrupt bit we care about:

```asm
DEF IEF_VBLANK    EQU %00000001                        ; VBlank interrupt enable bit
```

kGB uses a single interrupt, VBlank, the signal that the display has finished drawing a frame. `IEF_VBLANK` is the bit we set in `rIE` to enable it; the running game holds `IE = $01`, exactly this bit and nothing else.

Finally the joypad selection bits:

```asm
DEF P1F_DPAD      EQU %00100000                        ; select the d-pad (P14 low)
DEF P1F_BUTTONS   EQU %00010000                        ; select the buttons (P15 low)
DEF P1F_NONE      EQU %00110000                        ; deselect both groups
```

The joypad register multiplexes eight keys onto four lines, and you choose which group to read by driving one of two select lines low. Writing `P1F_DPAD` selects the direction pad; writing `P1F_BUTTONS` selects A, B, Select and Start; writing `P1F_NONE` deselects both. The comments record the active-low reality of the hardware ("P14 low"), which is exactly why the reader in Chapter 6 has to invert what it reads.

That is the whole file. Every name here is referenced by a later module, and because each address is written down once, a typo in one place cannot silently poison the rest of the engine.

## Try it

Because `hardware.inc` defines constants and emits no code, the fastest way to check it is to ask the assembler to prove a value. Create a throwaway file next to your source:

```bash
cat > /tmp/probe.asm <<'EOF'
INCLUDE "hardware.inc"
SECTION "Probe", ROM0[0]
  db LCDCF_ON | LCDCF_BG8000 | LCDCF_OBJON | LCDCF_BGON
EOF
rgbasm -i src/ -o /tmp/probe.o /tmp/probe.asm
rgblink -o /tmp/probe.gb /tmp/probe.o
xxd -l1 /tmp/probe.gb
```

If `hardware.inc` is correct the file assembles and links without error, and `xxd` prints:

```bash
00000000: 93                                       .
```

That byte is `%10010011` = `$93`: the exact `LCDC` value the finished game runs with, built by ORing the four bits we just named. If `rgbasm` instead complains that a symbol is undefined, you have a typo in a `DEF` name. Delete `/tmp/probe.asm` when you are done.

---
[<- Previous](chapter-01-the-project-skeleton.md) | [Home](README.md) | [Next ->](chapter-03-constants-inc.md)
