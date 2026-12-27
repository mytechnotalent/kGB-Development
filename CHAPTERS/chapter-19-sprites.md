# Chapter 19 - Sprites

By the end of this chapter you will have written oam.asm: a shadow copy of OAM in work RAM, a routine to clear it, and a routine that builds the four sprite entries for the player, the two enemies and the bullet from the live game state each frame.

The Game Boy draws moving objects from OAM, a 160-byte table of forty four-byte entries: Y position, X position, tile index and attributes. We never write OAM directly during the frame, because the window to do so is tiny. Instead we keep a full copy in work RAM, the shadow OAM at `wShadowOAM`, edit it freely whenever we like, and let the VBlank handler DMA the whole page into real OAM once per frame (the mechanism from Chapters 5 and 18). `oam.asm` owns that shadow copy. kGB uses only the first four entries: sprite `0` is the player, `1` and `2` are the two enemies, and `3` is the bullet.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "OAM", ROM0                                   ; code section
```

We use `wShadowOAM`, the entity state (`wPlayerX`, `wEnemyAlive`, and so on) and the tile constants `TILE_PLAYER`, `TILE_ENEMY` and `TILE_BULLET`.

## Clearing the shadow OAM

At boot we blank the whole table so no stale sprite is left showing:

```asm
Clear_Shadow_OAM::
.Clear_Shadow_OAM_Init:
  ld   hl, wShadowOAM                                 ; load the shadow OAM address
  ld   b, 160                                         ; load the number of bytes to clear
  xor  a, a                                           ; load the clear value
.Clear_Shadow_OAM_Loop:
  ld   [hl+], a                                       ; clear a byte, advance the pointer
  dec  b                                              ; decrement the byte counter
  jr   nz, .Clear_Shadow_OAM_Loop                     ; loop until the shadow OAM is clear
.Clear_Shadow_OAM_Return:
  ret                                                 ; return to caller
```

We point `HL` at `wShadowOAM`, set `B` to `160` (the size of OAM), load `0` into `A` once, and write it `160` times with `ld [hl+], a`, counting `B` down with `dec b` / `jr nz`. A sprite with Y position `0` is drawn entirely off the top of the screen, so a zeroed entry is an invisible sprite. Clearing the table parks all forty hardware sprites out of sight until we fill the ones we use.

## Building the sprites

`Update_Sprites` runs every frame to rebuild the four entries from the current state. We take it one entity at a time. First the player:

```asm
Update_Sprites::
.Update_Sprites_Player:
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

`HL` points at the start of the shadow table, sprite `0`. We build its four bytes in order. The hardware places a sprite with a `16`-pixel vertical and `8`-pixel horizontal bias: a sprite at OAM coordinates `(16, 8)` sits at the top-left visible pixel. So we take the player's game position and add `16` to Y and `8` to X to get the OAM coordinates. Then the tile index `TILE_PLAYER` (which is `1`) and zero attributes (no flip, palette `0`). Each `ld [hl+], a` writes a byte and advances, so `HL` ends pointing at sprite `1`.

The enemies each have a wrinkle: a dead enemy must vanish. Enemy `0`:

```asm
.Update_Sprites_Enemy0:
  ld   a, [wEnemyAlive + 0]                           ; load the enemy 0 alive flag
  and  a, a                                           ; test whether enemy 0 is alive
  jr   z, .Update_Sprites_Enemy0_Hide                 ; hide the sprite when dead
  ld   a, [wEnemyY + 0]                               ; load the enemy 0 Y
  add  a, 16                                          ; convert to the sprite Y
  ld   [hl+], a                                       ; store sprite Y, advance
  ld   a, [wEnemyX + 0]                               ; load the enemy 0 X
  add  a, 8                                           ; convert to the sprite X
  ld   [hl+], a                                       ; store sprite X, advance
  ld   a, TILE_ENEMY                                  ; load the enemy tile
  ld   [hl+], a                                       ; store the tile, advance
  xor  a, a                                           ; load zero attributes
  ld   [hl+], a                                       ; store the attributes, advance
  jr   .Update_Sprites_Enemy1                         ; continue to enemy 1
.Update_Sprites_Enemy0_Hide:
  xor  a, a                                           ; load zero
  ld   [hl+], a                                       ; park Y
  ld   [hl+], a                                       ; park X
  ld   [hl+], a                                       ; blank tile
  ld   [hl+], a                                       ; blank attributes
```

We load the alive flag and test it with `and a, a`. If it is zero the enemy is dead, and `jr z` jumps to `Update_Sprites_Enemy0_Hide`, which writes four zero bytes, the same invisible entry `Clear_Shadow_OAM` used. If the enemy is alive we build its entry just like the player's, with the `+16` / `+8` bias and `TILE_ENEMY` (which is `2`), then `jr` past the hide block to enemy `1`. Either path advances `HL` by exactly four bytes, so the next entity always lands in the right slot.

Enemy `1` is the identical pattern on `wEnemyAlive + 1`, `wEnemyY + 1` and `wEnemyX + 1`, and then the bullet closes the routine:

```asm
.Update_Sprites_Bullet:
  ld   a, [wBulletActive]                             ; load the bullet active flag
  and  a, a                                           ; test whether the bullet is active
  jr   z, .Update_Sprites_Bullet_Hide                 ; hide the sprite when inactive
  ld   a, [wBulletY]                                  ; load the bullet Y
  add  a, 16                                          ; convert to the sprite Y
  ld   [hl+], a                                       ; store sprite Y, advance
  ld   a, [wBulletX]                                  ; load the bullet X
  add  a, 8                                           ; convert to the sprite X
  ld   [hl+], a                                       ; store sprite X, advance
  ld   a, TILE_BULLET                                 ; load the bullet tile
  ld   [hl+], a                                       ; store the tile, advance
  xor  a, a                                           ; load zero attributes
  ld   [hl+], a                                       ; store the attributes, advance
  ret                                                 ; return to caller
.Update_Sprites_Bullet_Hide:
  xor  a, a                                           ; load zero
  ld   [hl+], a                                       ; park Y
  ld   [hl+], a                                       ; park X
  ld   [hl+], a                                       ; blank tile
  ld   [hl+], a                                       ; blank attributes
  ret                                                 ; return to caller
```

The bullet uses the same alive-or-hide shape, keyed on `wBulletActive`, with `TILE_BULLET` (which is `3`). When it is in flight it gets a real entry; when it is not, four zeros hide it. Both branches `ret`. After `Update_Sprites` runs, the shadow OAM holds exactly the sprites that should be on screen, and the next VBlank DMA makes them appear.

## Try it

Boot the ROM and read the player's shadow-OAM entry, the first four bytes at `wShadowOAM`. Save this as `/tmp/oam_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):          # boot into the game; Update_Sprites has run
    pb.tick()
e = [pb.memory[0xC000 + i] for i in range(4)]      # shadow OAM sprite 0 (player)
print("player sprite Y=%d X=%d tile=%d attr=%d" % (e[0], e[1], e[2], e[3]))
pb.stop(save=False)
```

At the new-game state the player sits at game position `(80, 72)`, so you should see:

```bash
player sprite Y=88 X=88 tile=1 attr=0
```

The Y of `88` is `72 + 16` and the X of `88` is `80 + 8`, exactly the `+16` / `+8` OAM bias we applied. The tile is `1`, `TILE_PLAYER`, and the attributes are `0`. Sprite `0` is the player, built straight from the live state.

---
[<- Previous](chapter-18-video.md) | [Home](README.md) | [Next ->](chapter-20-tiles.md)
