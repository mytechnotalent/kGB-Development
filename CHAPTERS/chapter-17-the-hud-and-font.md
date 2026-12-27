# Chapter 17 - The HUD and Font

By the end of this chapter you will have written hud.asm: a tiny bitmap font, a routine that prints a byte as three decimal digits, and a heads-up display that draws the level, score and health across the top of the screen.

The game needs to tell the player three numbers: which level they are on, how many enemies they have defeated, and how much health they have left. kGB has no built-in text, so we supply our own. `hud.asm` carries a small font of fourteen glyphs, loads it into video RAM, and once per frame writes the labels and numbers onto the top background row. The one piece of real work is turning a binary byte like `100` into the three tiles `'1' '0' '0'`, which a short routine called `Print_Dec3` handles.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "HUD", ROM0                                   ; code section
```

## Loading the font into VRAM

The font glyphs live in ROM as `FontData` (we list it at the end). At boot we copy them into VRAM, placing the first glyph at tile index `16` so it sits just above the four game tiles `0` to `3`:

```asm
Load_Font::
.Load_Font_Init:
  ld   hl, FontData                                   ; load the font source address
  ld   de, $8000 + 16 * 16                            ; load the VRAM destination (tile 16)
  ld   bc, FontData_End - FontData                    ; load the number of bytes to copy
.Load_Font_Loop:
  ld   a, [hl+]                                       ; load a font byte, advance source
  ld   [de], a                                        ; store the byte into VRAM
  inc  de                                             ; advance the VRAM destination
  dec  bc                                             ; decrement the byte counter
  ld   a, b                                           ; load the counter high byte
  or   a, c                                           ; test whether the counter reached zero
  jr   nz, .Load_Font_Loop                            ; loop until every byte is copied
.Load_Font_Return:
  ret                                                 ; return to caller
```

The destination `$8000 + 16 * 16` is computed by the assembler: VRAM tile data starts at `$8000`, each tile is `16` bytes, so tile `16` begins `16 * 16` = `256` bytes in, at `$8100`. The length `FontData_End - FontData` is also computed at assembly time, so the copy is always exactly as long as the data. The loop is the standard byte copy: read with post-increment, store, advance the destination, and count `BC` down to zero by testing `b or c`.

## Printing a decimal byte

The hardware knows nothing of decimal. To show `100` we must extract the hundreds, tens and ones ourselves. `Print_Dec3` does it by repeated subtraction, with the value in `A` and the destination background address in `HL`:

```asm
Print_Dec3::
.Print_Dec3_Hundreds:
  ld   b, 0                                           ; clear the hundreds counter
.Print_Dec3_Hundreds_Loop:
  cp   a, 100                                         ; compare with one hundred
  jr   c, .Print_Dec3_Hundreds_Done                   ; stop when below one hundred
  sub  a, 100                                         ; remove one hundred
  inc  b                                              ; count a hundred
  jr   .Print_Dec3_Hundreds_Loop                      ; keep counting hundreds
.Print_Dec3_Hundreds_Done:
  push af                                             ; save the remainder
  ld   a, b                                           ; load the hundreds count
  add  a, 16                                          ; convert to a digit tile
  ld   [hl+], a                                       ; write the hundreds digit
  pop  af                                             ; restore the remainder
.Print_Dec3_Tens:
  ld   b, 0                                           ; clear the tens counter
.Print_Dec3_Tens_Loop:
  cp   a, 10                                          ; compare with ten
  jr   c, .Print_Dec3_Tens_Done                       ; stop when below ten
  sub  a, 10                                          ; remove ten
  inc  b                                              ; count a ten
  jr   .Print_Dec3_Tens_Loop                          ; keep counting tens
.Print_Dec3_Tens_Done:
  push af                                             ; save the ones
  ld   a, b                                           ; load the tens count
  add  a, 16                                          ; convert to a digit tile
  ld   [hl+], a                                       ; write the tens digit
  pop  af                                             ; restore the ones
.Print_Dec3_Ones:
  add  a, 16                                          ; convert the ones to a digit tile
  ld   [hl+], a                                       ; write the ones digit
  ret                                                 ; return to caller
```

The hundreds digit is found by counting how many times `100` can be subtracted. `B` starts at `0`; while `A` is at least `100` (the `cp` leaves carry clear), we `sub a, 100` and `inc b`. When `A` drops below `100`, `jr c` exits with the hundreds count in `B` and the remainder in `A`. We `push af` to protect that remainder, load the count, and here is the key step: `add a, 16` turns a digit value `0`-`9` into a tile index, because glyph `'0'` was loaded at tile `16`. So digit `0` is tile `16`, digit `1` is tile `17`, and so on. We write it with `ld [hl+], a`, which stores and advances the cursor, then `pop af` to get the remainder back. The tens stage repeats the idea with `10`, and the ones stage is just the leftover, which is already below `10`, so we convert and write it directly. Three tiles, left to right, cursor advancing as we go.

## Drawing the HUD

`Draw_HUD` lays out the row by writing labels at fixed cells and calling `Print_Dec3` for the numbers:

```asm
Draw_HUD::
.Draw_HUD_Level:
  ld   hl, $9800                                      ; top-left background cell
  ld   a, 26                                          ; 'L' label tile
  ld   [hl], a                                        ; write the level label
  ld   hl, $9801                                      ; next cell
  ld   a, [wLevel]                                    ; load the level
  add  a, 16                                          ; convert to a digit tile
  ld   [hl], a                                        ; write the level digit
.Draw_HUD_Score:
  ld   hl, $9803                                      ; score label cell
  ld   a, 27                                          ; 'S' label tile
  ld   [hl], a                                        ; write the score label
  ld   a, [wScore]                                    ; load the score
  ld   hl, $9804                                      ; score digits cell
  call Print_Dec3                                     ; print the score
.Draw_HUD_Health:
  ld   hl, $9808                                      ; health label cell
  ld   a, 28                                          ; 'H' label tile
  ld   [hl], a                                        ; write the health label
  ld   a, [wHealth]                                   ; load the health
  ld   hl, $9809                                      ; health digits cell
  call Print_Dec3                                     ; print the health
  ret                                                 ; return to caller
```

The background map begins at `$9800`, and each cell on the top row is one byte. We write tile `26` (the `'L'` glyph) at `$9800`, then the level digit at `$9801` by loading `wLevel` and doing the same `add a, 16` conversion; the level is a single digit, so no `Print_Dec3` is needed. The score label `'S'` (tile `27`) goes at `$9803` and its three digits start at `$9804`. The health label `'H'` (tile `28`) goes at `$9808` and its three digits start at `$9809`. The main loop calls `Draw_HUD` right after `halt`, inside VBlank, so these VRAM writes happen while the display is not scanning and never tear.

## The font data

The glyphs are fourteen tiles, each `16` bytes of 2bpp data, in the order `'0'` through `'9'` then `'L'`, `'S'`, `'H'` and a blank:

```asm
FontData:
  db   $38,$38,$44,$44,$4C,$4C,$54,$54                ; '0' rows 0-3
  db   $64,$64,$44,$44,$38,$38,$00,$00                ; '0' rows 4-7
  db   $10,$10,$30,$30,$10,$10,$10,$10                ; '1' rows 0-3
  db   $10,$10,$10,$10,$38,$38,$00,$00                ; '1' rows 4-7
```

The pattern continues for `'2'` through `'9'`, then the three letters and the blank (see `src/hud.asm` for the full table). Each pair of identical bytes is one pixel row stored across both bitplanes, which makes every lit pixel use colour `3` of the palette.

## Try it

Boot the ROM and read the twelve tiles of the top background row back, decoding each one to the character it stands for. Save this as `/tmp/hud_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):          # boot into the game; Draw_HUD has run
    pb.tick()
row = [pb.memory[0x9800 + i] for i in range(12)]   # top background row

def glyph(t):
    if 16 <= t <= 25: return chr(ord("0") + t - 16)
    return {26: "L", 27: "S", 28: "H"}.get(t, " ")

print("tiles  = " + " ".join("%2d" % t for t in row))
print("reads  = " + "".join(glyph(t) for t in row))
pb.stop(save=False)
```

At the new-game state (level `1`, score `0`, health `100`) you should see:

```bash
tiles  = 26 17  0 27 16 16 16  0 28 17 16 16
reads  = L1 S000 H100
```

Tile `26` is the `'L'`, `17` is `'1'` (the level, `16 + 1`), `27` is `'S'` followed by `16 16 16` for `S000`, and `28` is `'H'` followed by `17 16 16` for `H100`. The HUD reads exactly `L1 S000 H100`, proving the font load, the decimal printer and the layout all line up.

---
[<- Previous](chapter-16-the-demo-self-check.md) | [Home](README.md) | [Next ->](chapter-18-video.md)
