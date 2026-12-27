# Chapter 18 - Video

By the end of this chapter you will have written video.asm: the routines that turn the LCD off and on, program the palettes, wait for VBlank, clear the background, and service the VBlank interrupt that refreshes the sprites.

The display is the one piece of hardware you must handle with care about timing. You may write freely to video RAM only when the LCD is off or during the vertical blanking period; touch it mid-scan and you get glitches. `video.asm` gives us the small set of routines that respect those rules: a VBlank wait, an LCD off and on pair, the palette setup, a background clear, and the interrupt handler that fires once per frame to push our sprites to the screen.

## Setting up the file

```asm
INCLUDE "hardware.inc"
INCLUDE "constants.inc"

SECTION "Video", ROM0                                 ; code section
```

Here we need `hardware.inc` for the registers `rLY`, `rLCDC`, `rBGP` and `rOBP0` and the `LCDCF_` control flags.

## Waiting for VBlank

Before the LCD may be safely switched off we wait for the display to reach the blanking period:

```asm
Wait_VBlank::
.Wait_VBlank_Loop:
  ldh  a, [rLY]                                       ; load the current scanline
  cp   a, 144                                         ; compare with the first VBlank line
  jr   c, .Wait_VBlank_Loop                           ; loop until the scanline reaches VBlank
.Wait_VBlank_Return:
  ret                                                 ; return to caller
```

`rLY` reports the scanline currently being drawn, counting `0` to `143` for the visible lines and `144` to `153` for VBlank. We read it with `ldh`, the fast high-page load, and compare against `144`. `cp` sets carry while `rLY` is below `144`, so `jr c` spins until the scanline reaches line `144`, the first line of VBlank. Only then do we return, with VRAM and OAM free to touch.

## Turning the LCD off and on

```asm
LCD_Off::
.LCD_Off_Clear:
  xor  a, a                                           ; load zero
  ldh  [rLCDC], a                                     ; clear the LCD control register
.LCD_Off_Return:
  ret                                                 ; return to caller
```

Turning the display off is a single write: `xor a, a` makes `A` zero and `ldh [rLCDC], a` clears the control register, which blanks the screen and makes VRAM and OAM fully accessible. The comment in the source is a warning worth heeding: only call this during VBlank, which is why `Start` runs `Wait_VBlank` first.

```asm
LCD_On::
.LCD_On_Set:
  ld   a, LCDCF_ON_BG_OBJ                             ; load the LCD control value
  ldh  [rLCDC], a                                     ; write the LCD control register
.LCD_On_Return:
  ret                                                 ; return to caller
```

Turning it back on builds a control byte by oring four flags together. `LCDCF_ON` enables the display, `LCDCF_BG8000` selects the `$8000` tile-data block (the one we load our tiles into, where indices are unsigned `0` upward), `LCDCF_OBJON` enables sprites, and `LCDCF_BGON` enables the background. Those four bits combine to `$93`. That is the value the live display runs with.

## Programming the palettes

```asm
Init_Palettes::
.Init_Palettes_Set:
  ld   a, %11100100                                   ; build the four-shade palette value
  ldh  [rBGP], a                                      ; set the background palette
  ldh  [rOBP0], a                                     ; set object palette 0
.Init_Palettes_Return:
  ret                                                 ; return to caller
```

A Game Boy palette packs four two-bit shades into one byte, read from the top: bits `7-6` are colour `3`, `5-4` are colour `2`, `3-2` are colour `1` and `1-0` are colour `0`. The value `%11100100` maps colour `0` to shade `0` (white), `1` to `1`, `2` to `2` and `3` to `3` (black), the natural identity mapping. We write it to both the background palette `rBGP` and object palette `rOBP0`, so `%11100100`, which is `$E4`, governs everything on screen.

## Clearing the background

```asm
Clear_BG::
.Clear_BG_Init:
  ld   hl, $9800                                      ; background map start
  ld   bc, 1024                                       ; number of map entries
.Clear_BG_Loop:
  xor  a, a                                           ; blank tile index (reloaded each pass)
  ld   [hl+], a                                       ; clear a map entry, advance
  dec  bc                                             ; decrement the counter
  ld   a, b                                           ; load the counter high byte
  or   a, c                                           ; test for zero
  jr   nz, .Clear_BG_Loop                             ; loop until the map is clear
  ret                                                 ; return to caller
```

The background map at `$9800` has `32 * 32 = 1024` entries, one tile index each. We walk all `1024` and write tile `0`, the blank tile, into every one. This matters because the DMG boot ROM leaves its Nintendo logo sitting in the map; clearing it is what leaves the screen empty for just our HUD and sprites. Note `xor a, a` sits inside the loop because `ld a, b` later in the body overwrites `A`, so we reload the blank value each pass. The `dec bc` then `ld a, b` / `or a, c` pattern is the usual way to loop on a 16-bit counter, since `dec bc` alone does not set the zero flag.

## The VBlank handler

```asm
VBlank_Handler::
.VBlank_Handler_Save:
  push af                                             ; save the accumulator and flags
.VBlank_Handler_DMA:
  call hOAMDMA                                        ; refresh OAM from the shadow page
.VBlank_Handler_Restore:
  pop  af                                             ; restore the accumulator and flags
  reti                                                ; return from interrupt and enable interrupts
```

This runs once per frame, triggered by the VBlank interrupt. Because it interrupts whatever the main loop was doing, it must leave the CPU exactly as it found it: `push af` saves the accumulator and flags on entry and `pop af` restores them on exit. In between it does the one job that absolutely must happen in VBlank, `call hOAMDMA`, which runs the high-RAM routine from Chapter 5 to DMA the shadow OAM into real OAM, so the sprites we prepared appear this frame. It ends with `reti`, which returns from the interrupt and re-enables interrupts in one instruction.

## Try it

Boot the ROM and read the three video registers this file programs. Save this as `/tmp/video_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):          # boot past the logo; LCD is on and running
    pb.tick()
print("LCDC = 0x%02X" % pb.memory[0xFF40])   # rLCDC
print("BGP  = 0x%02X" % pb.memory[0xFF47])   # rBGP
print("OBP0 = 0x%02X" % pb.memory[0xFF48])   # rOBP0
pb.stop(save=False)
```

You should see the display running exactly as we configured it:

```bash
LCDC = 0x93
BGP  = 0xE4
OBP0 = 0xE4
```

`LCDC = 0x93` is `LCD_On`'s four-flag value: the display, the `$8000` tile block, objects and the background are all enabled. `BGP` and `OBP0` both read `0xE4`, which is the `%11100100` identity palette `Init_Palettes` wrote to each. The LCD is on, the palettes are set, and the VBlank handler is quietly refreshing the sprites every frame.

---
[<- Previous](chapter-17-the-hud-and-font.md) | [Home](README.md) | [Next ->](chapter-19-sprites.md)
