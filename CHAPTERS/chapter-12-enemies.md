# Chapter 12 - Enemies

By the end of this chapter you will have written enemy.asm: Update_Enemies, which steps over the enemy slots, and Update_One_Enemy, which gives each living enemy a clamped random-walk step and drains the player's health on contact.

The enemies are the opposition. There are two of them per level, and each one wanders the playfield one pixel per frame in a direction drawn from the RNG, bounded to the screen, and hurts the player whenever it touches them. We write a tiny loop over the slots and a per-enemy routine that does the real work.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "Enemy", ROM0                                 ; code section
```

## The loop

```asm
Update_Enemies::
.Update_Enemies_Init:
  ld   c, 0                                           ; start at enemy index zero
.Update_Enemies_Loop:
  ld   a, c                                           ; load the current index
  cp   a, ENEMY_COUNT                                 ; compare with the enemy count
  ret  z                                              ; return when every enemy is done
  push bc                                             ; save the loop index
  call Update_One_Enemy                               ; update the current enemy
  pop  bc                                             ; restore the loop index
  inc  c                                              ; advance to the next enemy
  jr   .Update_Enemies_Loop                           ; loop over the remaining enemies
```

We keep the enemy index in `C` and count up from zero. Each pass compares the index with `ENEMY_COUNT` (which is 2) and returns with `ret z` once they are equal, so both slots get processed and then we stop. The index lives in `C` because `Update_One_Enemy` uses it to address its arrays, but that routine also clobbers `C`, so we `push bc` before the call and `pop bc` after to preserve our loop counter, then `inc c` and go round again.

## One enemy

`Update_One_Enemy` receives the enemy index in `C`. It bails immediately on dead enemies:

```asm
Update_One_Enemy::
.Update_One_Enemy_Alive:
  ld   b, 0                                           ; clear the index high byte
  ld   hl, wEnemyAlive                                ; point at the alive flags
  add  hl, bc                                         ; index the current enemy
  ld   a, [hl]                                        ; load the alive flag
  and  a, a                                           ; test whether the enemy is alive
  ret  z                                              ; return if the enemy is dead
.Update_One_Enemy_Random:
  call Next_RNG                                       ; get a random byte (index c preserved)
  ld   d, a                                           ; keep the random bits in d
```

The arrays `wEnemyAlive`, `wEnemyX` and `wEnemyY` are indexed the same way throughout: clear `B` to zero so `BC` is just the index, load the array base into `HL`, and `add hl, bc` to point at this enemy's byte. We read the alive flag, and `and a, a` sets the zero flag when it is zero, so `ret z` leaves dead enemies untouched. For a living enemy we call `Next_RNG` once and stash the random byte in `D`; we will spend two of its bits on the two axes.

```asm
.Update_One_Enemy_Move_X:
  ld   b, 0                                           ; clear the index high byte
  ld   hl, wEnemyX                                    ; point at the enemy X array
  add  hl, bc                                         ; index the current enemy
  ld   a, [hl]                                        ; load the enemy X
  bit  0, d                                           ; test random bit 0 for direction
  jr   z, .Update_One_Enemy_Move_X_Minus              ; step left when the bit is clear
  inc  a                                              ; step one pixel right
  jr   .Update_One_Enemy_Clamp_X_Low                  ; clamp the result
.Update_One_Enemy_Move_X_Minus:
  dec  a                                              ; step one pixel left
.Update_One_Enemy_Clamp_X_Low:
  cp   a, PLAYER_XMIN                                 ; compare with the left bound
  jr   nc, .Update_One_Enemy_Clamp_X_High             ; keep when at or past the bound
  ld   a, PLAYER_XMIN                                 ; clamp to the left bound
.Update_One_Enemy_Clamp_X_High:
  cp   a, PLAYER_XMAX                                 ; compare with the right bound
  jr   c, .Update_One_Enemy_Store_X                   ; keep when under the bound
  ld   a, PLAYER_XMAX                                 ; clamp to the right bound
.Update_One_Enemy_Store_X:
  ld   [hl], a                                        ; store the enemy X
```

The X step uses random bit 0: `bit 0, d` set means step right (`inc a`), clear means step left (`dec a`). Then we clamp the result into the playfield with two bounds. `cp a, PLAYER_XMIN` followed by `jr nc` keeps the value when it is at or above 8; otherwise we force it to `PLAYER_XMIN`. The second test `cp a, PLAYER_XMAX` with `jr c` keeps the value when it is below 152; otherwise we force it to `PLAYER_XMAX`. The clamped X goes back to the array. The Y step, driven by random bit 1, is identical against `PLAYER_YMIN` and `PLAYER_YMAX`:

```asm
.Update_One_Enemy_Move_Y:
  ld   b, 0                                           ; clear the index high byte
  ld   hl, wEnemyY                                    ; point at the enemy Y array
  add  hl, bc                                         ; index the current enemy
  ld   a, [hl]                                        ; load the enemy Y
  bit  1, d                                           ; test random bit 1 for direction
  jr   z, .Update_One_Enemy_Move_Y_Minus              ; step up when the bit is clear
  inc  a                                              ; step one pixel down
  jr   .Update_One_Enemy_Clamp_Y_Low                  ; clamp the result
.Update_One_Enemy_Move_Y_Minus:
  dec  a                                              ; step one pixel up
.Update_One_Enemy_Clamp_Y_Low:
  cp   a, PLAYER_YMIN                                 ; compare with the top bound
  jr   nc, .Update_One_Enemy_Clamp_Y_High             ; keep when at or past the bound
  ld   a, PLAYER_YMIN                                 ; clamp to the top bound
.Update_One_Enemy_Clamp_Y_High:
  cp   a, PLAYER_YMAX                                 ; compare with the bottom bound
  jr   c, .Update_One_Enemy_Store_Y                   ; keep when under the bound
  ld   a, PLAYER_YMAX                                 ; clamp to the bottom bound
.Update_One_Enemy_Store_Y:
  ld   [hl], a                                        ; store the enemy Y
```

## Contact damage

With the enemy moved, we check whether it is now touching the player and, if so, take a point of health:

```asm
.Update_One_Enemy_Contact:
  ld   b, 0                                           ; clear the index high byte
  ld   hl, wEnemyX                                    ; point at the enemy X array
  add  hl, bc                                         ; index the current enemy
  ld   d, [hl]                                        ; load the enemy X into d
  ld   hl, wEnemyY                                    ; point at the enemy Y array
  add  hl, bc                                         ; index the current enemy
  ld   e, [hl]                                        ; load the enemy Y into e
  ld   b, d                                           ; first box X is the enemy X
  ld   c, e                                           ; first box Y is the enemy Y
  ld   a, [wPlayerX]                                  ; load the player X
  ld   d, a                                           ; second box X is the player X
  ld   a, [wPlayerY]                                  ; load the player Y
  ld   e, a                                           ; second box Y is the player Y
  call Boxes_Overlap                                  ; test enemy-player contact
  ret  nc                                             ; return when there is no contact
.Update_One_Enemy_Damage:
  ld   a, [wHealth]                                   ; load the player health
  and  a, a                                           ; test whether health is zero
  ret  z                                              ; return when already at zero
  dec  a                                              ; remove one health
  ld   [wHealth], a                                   ; store the player health
  ret                                                 ; return to caller
```

We gather the enemy's position into `B` and `C` and the player's into `D` and `E`, which is exactly the argument layout `Boxes_Overlap` from the collision chapter expects. It returns the result in the carry flag, so `ret nc` leaves us alone when there is no overlap. On contact we load `wHealth`; if it is already zero we return without wrapping it around (that `and a, a` plus `ret z` is the floor at zero), otherwise `dec a` removes one point and we store it back. Because the loop runs every frame, standing on an enemy bleeds one health per frame per enemy.

## Try it

Drop the player onto enemy 0 and watch a frame of contact cost one health. Save this as `/tmp/enemy_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
m = pb.memory
# watch enemy 0 wander one pixel per axis per frame
for _ in range(3):
    pb.tick()
    print("enemy0 = (%d, %d)" % (m[0xC0AA], m[0xC0AC]))
# now place the player exactly on enemy 0 and take a frame of contact
m[0xC0A7] = 100
m[0xC0A2] = m[0xC0AA]; m[0xC0A3] = m[0xC0AC]
m[0xC0AE] = 1; m[0xC0AF] = 0       # enemy 0 alive, enemy 1 disabled
before = m[0xC0A7]; pb.tick()
print("health: %d -> %d" % (before, m[0xC0A7]))
pb.stop(save=False)
```

The three wander lines show enemy 0's X and Y each drifting by at most one pixel per frame, never leaving the playfield. The contact line prints:

```bash
health: 100 -> 99
```

Placed right on top of the player, the enemy overlaps and drains exactly one health in a single frame.

---
[<- Previous](chapter-11-the-player.md) | [Home](README.md) | [Next ->](chapter-13-bullets.md)
