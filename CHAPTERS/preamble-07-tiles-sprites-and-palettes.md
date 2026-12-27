# Preamble 7 - Tiles, Sprites and Palettes

By the end of this preamble you will understand how the Game Boy draws: 2bpp tiles, the background map, OAM sprites and the palettes that colour them.

The Game Boy has no framebuffer you poke pixel by pixel. Instead it draws from small reusable pictures called tiles. Everything on screen, the background and the moving objects alike, is tiles arranged on a grid and tinted through palettes. Once you see the four pieces, tile data, the background map, object attribute memory, and the palettes, the whole display makes sense, and kGB uses each in the plainest possible way.

## Tiles are 8x8 pictures at 2 bits per pixel

A tile is an 8-by-8 square of pixels. Each pixel is not a colour but a number from 0 to 3, a colour index. Two bits per pixel, so "2bpp". The encoding is the one part people trip over: a row of 8 pixels is stored as two bytes, and the two bytes are bitplanes. The first byte holds the low bit of all eight pixels, the second byte holds the high bit. You read them column by column, bit 7 first. So one tile is 8 rows times 2 bytes, exactly 16 bytes. kGB defines four game tiles in `tiles.asm`:

```asm
TileData:
  db   $00,$00,$00,$00,$00,$00,$00,$00                ; tile 0 rows 0-3 (blank)
  db   $00,$00,$00,$00,$00,$00,$00,$00                ; tile 0 rows 4-7 (blank)
  db   $00,$00,$3C,$3C,$7E,$7E,$7E,$7E                ; tile 1 rows 0-3 (player)
  db   $7E,$7E,$7E,$7E,$3C,$3C,$00,$00                ; tile 1 rows 4-7 (player)
```

Take tile 1, the player blob. Its third row is the byte pair `$7E,$7E`. In binary `$7E` is `%01111110`. Because both bitplane bytes are identical, every pixel whose bit is set gets colour index 3 (high bit 1, low bit 1) and the rest get index 0. `%01111110` has its middle six bits set, so that row draws six solid pixels with a blank pixel at each end. The `$3C` rows (`%00111100`) draw four pixels, and the `$00` rows draw nothing. Stack them and you get a rounded blob: that is the player. Tile 0 is all zeros, a blank tile, which is why it is the obvious choice for clearing the screen.

The tiles have to live in video RAM before the hardware can use them. `Load_Tiles` copies them to `$8000`, the tile data block both the background and the objects read from:

```asm
  ld   hl, TileData                                   ; load the tile source address
  ld   de, $8000                                      ; load the VRAM destination address
  ld   bc, TileData_End - TileData                    ; load the number of bytes to copy
```

kGB uses game tiles 0 through 3 (blank, player, enemy, bullet) and a small font in tiles 16 through 29: the digits '0' through '9' in tiles 16-25, then 'L', 'S', 'H' and a blank.

## The background map

The background is a grid of 32 by 32 tile slots, 1024 of them, stored at `$9800`. Each slot holds one byte: the index of the tile to draw there. The screen shows a 20-by-18 window onto that grid. kGB does not use the background for scenery; it wipes the whole map to the blank tile at boot so the DMG logo disappears, then writes only the top row as a HUD. `Clear_BG` does the wipe:

```asm
  ld   hl, $9800                                      ; background map start
  ld   bc, 1024                                       ; number of map entries
```

The HUD reads "L1 S000 H100" at boot, drawn by placing font tile indices into the first row of the map: the 'L' is tile 26, the '1' is tile 17 (that is 16 plus the digit 1).

## Sprites and object attribute memory

Tiles that move freely, not locked to the background grid, are objects, or sprites. The hardware keeps their state in Object Attribute Memory (OAM), room for 40 sprites at 4 bytes each: Y position, X position, tile index, and an attribute byte. The positions carry an offset built into the hardware: a sprite's stored Y is its screen Y plus 16, and its stored X is its screen X plus 8, so that a sprite can be scrolled fully off the top or left edge. kGB builds its sprites in `Update_Sprites`, and the player is sprite 0:

```asm
  ld   hl, wShadowOAM                                 ; point at shadow OAM sprite 0
  ld   a, [wPlayerY]                                  ; load the player Y
  add  a, 16                                          ; convert to the sprite Y
  ld   [hl+], a                                       ; store sprite Y, advance
  ld   a, [wPlayerX]                                  ; load the player X
  add  a, 8                                           ; convert to the sprite X
  ld   [hl+], a                                       ; store sprite X, advance
  ld   a, TILE_PLAYER                                 ; load the player tile
  ld   [hl+], a                                       ; store the tile, advance
  xor  a, a                                           ; load zero attributes
  ld   [hl+], a                                       ; store the attributes, advance
```

Those four stores are exactly the four OAM bytes for one sprite. The `add a, 16` and `add a, 8` apply the hardware offset. The tile byte is `TILE_PLAYER`, which is 1, the blob we decoded above. The attribute byte is zero, meaning normal palette, not flipped, drawn in front. kGB assigns sprite 0 to the player, sprites 1 and 2 to the two enemies, and sprite 3 to the bullet; a dead enemy or an inactive bullet is written as a zero entry, parking it harmlessly off-screen. We do not write OAM directly, though: these go to a "shadow OAM" copy in work RAM and reach the hardware by DMA each frame, which is the subject of Preamble 8.

## Palettes

A colour index of 0 to 3 is not yet a shade; a palette maps each index to one of the four grey shades the DMG can display. One byte holds all four mappings, two bits each. kGB programs the background and object palettes identically in `Init_Palettes`:

```asm
  ld   a, %11100100                                   ; build the four-shade palette value
  ldh  [rBGP], a                                      ; set the background palette
  ldh  [rOBP0], a                                     ; set object palette 0
```

The value `%11100100` is `$E4`. Read it as four 2-bit fields from the low end: index 0 maps to shade `00` (white), index 1 to `01`, index 2 to `10`, and index 3 to `11` (black). It is the identity mapping, the natural default, and it is why our colour-3 player pixels show up as solid black on a white field. The background palette is `rBGP` and object palette 0 is `rOBP0`; both end up `$E4`.

## Try it

Build the ROM and read the first two tiles straight out of it. The tile data is stored starting at the `TileData` label:

```bash
./build.sh
xxd -s 0x5a0 -l 32 kgb.gb
```

`TileData` is at `00:05a0`, so you are looking at tile 0 followed by tile 1:

```bash
000005a0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
000005b0: 0000 3c3c 7e7e 7e7e 7e7e 7e7e 3c3c 0000  ..<<~~~~~~~~<<..
```

The first sixteen bytes are all zero: that is tile 0, the blank tile. The next sixteen are the player. Read them as eight row-pairs and you get `0000`, `3c3c`, `7e7e`, `7e7e`, `7e7e`, `7e7e`, `3c3c`, `0000`, the exact bytes from the `db` lines in `tiles.asm`. The `3c3c` and `7e7e` rows in the middle are the widening and narrowing of the blob we decoded by hand. You have just read a picture out of a cartridge with nothing but `xxd`.

---
[<- Previous](preamble-06-the-rgbds-toolchain.md) | [Home](README.md) | [Next ->](preamble-08-interrupts-and-the-game-loop.md)
