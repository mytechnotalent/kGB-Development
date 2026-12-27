# Chapter 20 - Tiles

By the end of this chapter you will have written tiles.asm: the four 8x8 tile graphics the game draws with, and the routine that copies them into video RAM at boot.

Every pixel kGB puts on screen comes from a tile, an 8x8 block of graphics. The game needs only four: a blank, the player blob, the enemy ring and the bullet dot. `tiles.asm` holds those four as raw bytes and a short loop, `Load_Tiles`, that copies them into VRAM at `$8000`, where both the background and the sprites read their pixels. We write the pixel data by hand, two bytes per row, in the Game Boy's 2bpp format.

## Setting up the file

```asm
SECTION "Tiles", ROM0                                 ; code section
```

This module needs no includes: it uses no constants and no hardware registers by name, only the literal VRAM address `$8000`.

## Loading the tiles

```asm
Load_Tiles::
.Load_Tiles_Init:
  ld   hl, TileData                                   ; load the tile source address
  ld   de, $8000                                      ; load the VRAM destination address
  ld   bc, TileData_End - TileData                    ; load the number of bytes to copy
.Load_Tiles_Loop:
  ld   a, [hl+]                                       ; load a tile byte, advance source
  ld   [de], a                                        ; store the byte into VRAM
  inc  de                                             ; advance the VRAM destination
  dec  bc                                             ; decrement the byte counter
  ld   a, b                                           ; load the counter high byte
  or   a, c                                           ; test whether the counter reached zero
  jr   nz, .Load_Tiles_Loop                           ; loop until every byte is copied
.Load_Tiles_Return:
  ret                                                 ; return to caller
```

This is the same byte-copy shape we used for the font, aimed at the base of tile memory. `HL` points at `TileData` in ROM, `DE` at `$8000` in VRAM, and `BC` gets `TileData_End - TileData`, the length computed by the assembler so it can never drift from the data. The loop reads a byte with post-increment, stores it to VRAM, advances `DE`, and counts `BC` down, testing `b or c` for zero because `dec bc` does not set the zero flag. `Start` calls `Load_Tiles` with the LCD off, so writing straight to VRAM is safe.

Because `$8000` is the first tile, the four tiles land at indices `0`, `1`, `2` and `3`, which is exactly where the HUD font (loaded at index `16`) and the sprites (`TILE_PLAYER` = `1`, `TILE_ENEMY` = `2`, `TILE_BULLET` = `3`) expect them.

## The pixel data

```asm
TileData:
  db   $00,$00,$00,$00,$00,$00,$00,$00                ; tile 0 rows 0-3 (blank)
  db   $00,$00,$00,$00,$00,$00,$00,$00                ; tile 0 rows 4-7 (blank)
  db   $00,$00,$3C,$3C,$7E,$7E,$7E,$7E                ; tile 1 rows 0-3 (player)
  db   $7E,$7E,$7E,$7E,$3C,$3C,$00,$00                ; tile 1 rows 4-7 (player)
  db   $00,$00,$7E,$7E,$42,$42,$42,$42                ; tile 2 rows 0-3 (enemy)
  db   $42,$42,$42,$42,$7E,$7E,$00,$00                ; tile 2 rows 4-7 (enemy)
  db   $00,$00,$00,$00,$18,$18,$18,$18                ; tile 3 rows 0-3 (bullet)
  db   $18,$18,$18,$18,$00,$00,$00,$00                ; tile 3 rows 4-7 (bullet)
TileData_End:
```

Each tile is `16` bytes: eight rows of eight pixels, two bytes per row. A Game Boy pixel is two bits, so one row needs two bytes, one holding the low bit of each of the eight pixels and the other the high bit. kGB keeps things simple by storing identical pairs, like `$3C,$3C`: when both bitplanes carry the same bit, every lit pixel takes colour `3`, the darkest shade, and the art is effectively one-colour.

Read a byte in binary to see the shape. Tile `1`, the player, has rows of `$3C` = `%00111100` and `$7E` = `%01111110`: a rounded filled blob, narrow at top and bottom and wide in the middle. Tile `2`, the enemy, uses `$7E` = `%01111110` for the top and bottom edges and `$42` = `%01000010` for the sides, which draws a hollow ring. Tile `3`, the bullet, is a run of `$18` = `%00011000`, a small centred dot two pixels wide. Tile `0` is all zeros, the blank used to clear the background.

## Try it

Build the ROM and dump the tile data straight out of it. On bank `0` the file offset equals the address, so find `TileData` in the symbol map and `xxd` it:

```bash
./build.sh
grep " TileData$" kgb.sym
```

```bash
00:05a0 TileData
```

Dump all sixty-four bytes at offset `0x5a0`:

```bash
xxd -s 0x5a0 -l 64 kgb.gb
```

You should see the four tiles exactly as we wrote them:

```bash
000005a0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
000005b0: 0000 3c3c 7e7e 7e7e 7e7e 7e7e 3c3c 0000  ..<<~~~~~~~~<<..
000005c0: 0000 7e7e 4242 4242 4242 4242 7e7e 0000  ..~~BBBBBBBB~~..
000005d0: 0000 0000 1818 1818 1818 1818 0000 0000  ................
```

The first sixteen bytes are all zero, tile `0` the blank. The `3c3c 7e7e...` run is the player blob, the `7e7e 4242...` run is the hollow enemy ring, and the `1818` run is the bullet dot. At boot `Load_Tiles` copies these same sixty-four bytes to `$8000`, and from there every blob, ring and dot on screen is drawn.

---
[<- Previous](chapter-19-sprites.md) | [Home](README.md) | [Next ->](chapter-21-main-asm-and-the-complete-game.md)
