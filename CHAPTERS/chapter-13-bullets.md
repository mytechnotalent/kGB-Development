# Chapter 13 - Bullets

By the end of this chapter you will have written bullet.asm: Fire_Bullet, which spawns a single bullet on a fresh A press, and Update_Bullet, which travels the bullet, culls it off-screen, and defeats the first enemy it strikes.

The player fights back with bullets. kGB keeps exactly one bullet in flight at a time, fired with the A button in whichever direction the player is facing. Two routines carry this: one that decides whether to spawn a bullet this frame, and one that moves the bullet and resolves what it hits.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "Bullet", ROM0                                ; code section
```

## Firing on a fresh press

```asm
Fire_Bullet::
.Fire_Bullet_Check_Active:
  ld   a, [wBulletActive]                             ; load the bullet active flag
  and  a, a                                           ; test whether a bullet is in flight
  ret  nz                                             ; return when one already exists
.Fire_Bullet_Check_Press:
  ld   a, [wInput]                                    ; load the current input
  bit  0, a                                           ; test the A button (PADF_A)
  ret  z                                              ; return when A is not pressed
  ld   a, [wPrevInput]                                ; load the previous input
  bit  0, a                                           ; test whether A was held
  ret  nz                                             ; return when A was already down
.Fire_Bullet_Spawn:
  ld   a, [wPlayerX]                                  ; load the player X
  ld   [wBulletX], a                                  ; set the bullet X
  ld   a, [wPlayerY]                                  ; load the player Y
  ld   [wBulletY], a                                  ; set the bullet Y
  ld   a, [wPlayerDir]                                ; load the player facing
  ld   [wBulletDir], a                                ; set the bullet direction
  ld   a, 1                                           ; load the active flag
  ld   [wBulletActive], a                             ; activate the bullet
  ret                                                 ; return to caller
```

Two guards protect the spawn. The first, `wBulletActive` tested with `and a, a` and `ret nz`, enforces the one-bullet rule: if a bullet is already flying we leave at once. The second is edge detection. A is bit 0 of the input (`PADF_A`), so we test it in `wInput` and `ret z` if it is not pressed this frame. Then we test the same bit in `wPrevInput`, last frame's buttons, and `ret nz` if A was already down. Together those mean we only spawn on the frame A goes from up to down, so holding A fires once rather than streaming bullets. (This is why the main loop copies `wInput` into `wPrevInput` at the end of every frame.)

When both guards pass we spawn: copy the player's X, Y and facing into the bullet's state and set `wBulletActive` to 1. The bullet starts life exactly where the player is, aimed the way the player faces.

## Travelling and hitting

`Update_Bullet` runs every frame. It first ignores inactive bullets, then moves the active one according to its direction:

```asm
Update_Bullet::
.Update_Bullet_Check_Active:
  ld   a, [wBulletActive]                             ; load the bullet active flag
  and  a, a                                           ; test whether the bullet is active
  ret  z                                              ; return when there is no bullet
.Update_Bullet_Move:
  ld   a, [wBulletDir]                                ; load the bullet direction
  cp   a, 0                                           ; compare with down
  jr   nz, .Update_Bullet_Up                          ; not down, try up
  ld   a, [wBulletY]                                  ; load the bullet Y
  add  a, BULLET_SPEED                                ; move down
  ld   [wBulletY], a                                  ; store the bullet Y
  jr   .Update_Bullet_Bounds                          ; check the bounds
.Update_Bullet_Up:
  cp   a, 1                                           ; compare with up
  jr   nz, .Update_Bullet_Left                        ; not up, try left
  ld   a, [wBulletY]                                  ; load the bullet Y
  sub  a, BULLET_SPEED                                ; move up
  ld   [wBulletY], a                                  ; store the bullet Y
  jr   .Update_Bullet_Bounds                          ; check the bounds
.Update_Bullet_Left:
  cp   a, 2                                           ; compare with left
  jr   nz, .Update_Bullet_Right                       ; not left, must be right
  ld   a, [wBulletX]                                  ; load the bullet X
  sub  a, BULLET_SPEED                                ; move left
  ld   [wBulletX], a                                  ; store the bullet X
  jr   .Update_Bullet_Bounds                          ; check the bounds
.Update_Bullet_Right:
  ld   a, [wBulletX]                                  ; load the bullet X
  add  a, BULLET_SPEED                                ; move right
  ld   [wBulletX], a                                  ; store the bullet X
```

The direction code matches the player's facing: 0 down, 1 up, 2 left, anything else right. We compare `wBulletDir` against each value in turn and, on a match, move the relevant coordinate by `BULLET_SPEED` (which is 4 pixels). Down and right add; up and left subtract. The bullet travels four pixels a frame, noticeably faster than the one-pixel entities, so it reads as a shot.

```asm
.Update_Bullet_Bounds:
  ld   a, [wBulletX]                                  ; load the bullet X
  cp   a, 4                                           ; compare with the left edge
  jr   c, .Update_Bullet_Off                          ; off-screen to the left
  cp   a, 169                                         ; compare with the right edge
  jr   nc, .Update_Bullet_Off                         ; off-screen to the right
  ld   a, [wBulletY]                                  ; load the bullet Y
  cp   a, 4                                           ; compare with the top edge
  jr   c, .Update_Bullet_Off                          ; off-screen at the top
  cp   a, 161                                         ; compare with the bottom edge
  jr   nc, .Update_Bullet_Off                         ; off-screen at the bottom
  jr   .Update_Bullet_Hits                            ; still on screen, test hits
.Update_Bullet_Off:
  xor  a, a                                           ; load zero
  ld   [wBulletActive], a                             ; deactivate the bullet
  ret                                                 ; return to caller
```

After moving, we check whether the bullet has left the play area. The X must stay in [4, 169) and the Y in [4, 161); any edge failing sends us to `.Update_Bullet_Off`, which clears `wBulletActive` and returns, freeing the slot for the next shot. A bullet that is still on screen falls through to the hit test.

```asm
.Update_Bullet_Hits:
  ld   c, 0                                           ; start at enemy index zero
.Update_Bullet_Hits_Loop:
  ld   a, c                                           ; load the current index
  cp   a, ENEMY_COUNT                                 ; compare with the enemy count
  ret  z                                              ; return when every enemy was tested
  push bc                                             ; save the loop index
  ld   b, 0                                           ; clear the index high byte
  ld   hl, wEnemyAlive                                ; point at the alive flags
  add  hl, bc                                         ; index the current enemy
  ld   a, [hl]                                        ; load the alive flag
  and  a, a                                           ; test whether the enemy is alive
  jr   z, .Update_Bullet_Hits_Next                    ; skip dead enemies
  ld   hl, wEnemyX                                    ; point at the enemy X array
  add  hl, bc                                         ; index the current enemy
  ld   d, [hl]                                        ; load the enemy X into d
  ld   hl, wEnemyY                                    ; point at the enemy Y array
  add  hl, bc                                         ; index the current enemy
  ld   e, [hl]                                        ; load the enemy Y into e
  ld   a, [wBulletX]                                  ; load the bullet X
  ld   b, a                                           ; first box X is the bullet X
  ld   a, [wBulletY]                                  ; load the bullet Y
  ld   c, a                                           ; first box Y is the bullet Y
  call Boxes_Overlap                                  ; test bullet-enemy contact
  jr   nc, .Update_Bullet_Hits_Next                   ; no hit, try the next enemy
.Update_Bullet_Hits_Kill:
  pop  bc                                             ; restore the hit enemy index
  ld   b, 0                                           ; clear the index high byte
  ld   hl, wEnemyAlive                                ; point at the alive flags
  add  hl, bc                                         ; index the hit enemy
  xor  a, a                                           ; load zero
  ld   [hl], a                                        ; mark the enemy defeated
  ld   a, [wScore]                                    ; load the score
  inc  a                                              ; add one point
  ld   [wScore], a                                    ; store the score
  xor  a, a                                           ; load zero
  ld   [wBulletActive], a                             ; deactivate the bullet
  ret                                                 ; return to caller
.Update_Bullet_Hits_Next:
  pop  bc                                             ; restore the loop index
  inc  c                                              ; advance to the next enemy
  jr   .Update_Bullet_Hits_Loop                       ; loop over the remaining enemies
```

The hit test loops over the enemies much like the enemy update did, saving the index across the work with `push bc` and `pop bc`. Dead enemies are skipped. For a living one we load its position into `D` and `E`, the bullet's into `B` and `C`, and call `Boxes_Overlap`. No overlap (`jr nc`) moves on to the next enemy. On the first overlap we fall into `.Update_Bullet_Hits_Kill`: mark that enemy dead, add one to `wScore`, and deactivate the bullet, then return. Because we return on the first hit, one bullet defeats at most one enemy, and the loop naturally stops.

## Try it

Fire straight down from the start position and watch the bullet spawn, then leave the screen a couple of dozen frames later. Save this as `/tmp/bullet_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
m = pb.memory
print("before: active=%d playerDir=%d" % (m[0xC0B3], m[0xC0A4]))
pb.button_press("a")
pb.tick()
print("after fire: active=%d X=%d Y=%d dir=%d" % (
    m[0xC0B3], m[0xC0B0], m[0xC0B1], m[0xC0B2]))
pb.button_release("a")
for _ in range(40):
    pb.tick()
print("after 40 frames: active=%d" % m[0xC0B3])
pb.stop(save=False)
```

Expected:

```bash
before: active=0 playerDir=0
after fire: active=1 X=80 Y=76 dir=0
after 40 frames: active=0
```

Before firing there is no bullet. The fresh A press spawns one at the player's X of 80 facing down (direction 0); in that same frame `Update_Bullet` already advanced it one step of `BULLET_SPEED`, so its Y reads 76 rather than the player's 72. Travelling four pixels a frame it clears the bottom edge well within forty frames, and `wBulletActive` falls back to 0, ready for the next shot.

---
[<- Previous](chapter-12-enemies.md) | [Home](README.md) | [Next ->](chapter-14-win-and-lose.md)
