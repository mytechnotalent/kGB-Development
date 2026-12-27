# Chapter 11 - The Player

By the end of this chapter you will have written player.asm: Init_Player, which places the player at its start position, and Update_Player, which moves it one clamped pixel per frame and records which way it faces.

The player is the one entity the human controls. Its logic is small but it must feel right: a held direction should move smoothly one pixel at a time, movement must stop cleanly at the edges of the playfield, and the game needs to remember which way the player last moved so a bullet can fly in that direction. We write both routines in `player.asm`.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "Player", ROM0                                ; code section
```

## Placing the player

```asm
Init_Player::
.Init_Player_Set_Position:
  ld   a, PLAYER_X0                                   ; load the player start X
  ld   [wPlayerX], a                                  ; store the player X
  ld   a, PLAYER_Y0                                   ; load the player start Y
  ld   [wPlayerY], a                                  ; store the player Y
.Init_Player_Set_Facing:
  xor  a, a                                           ; load the downward facing value
  ld   [wPlayerDir], a                                ; store the player facing
.Init_Player_Return:
  ret                                                 ; return to caller
```

`Init_Player` writes the start coordinates `PLAYER_X0` (80) and `PLAYER_Y0` (72) into `wPlayerX` and `wPlayerY`, then sets the facing. The facing is a small code: 0 is down, 1 is up, 2 is left, 3 is right. `xor a, a` gives us zero, so the player starts facing down. This is the routine `Init_State` calls to put the player in place at the start of every run.

## Moving the player

`Update_Player` runs once per frame. It reads the current input and nudges the position for each pressed direction. We will take it one direction at a time; here is the full routine:

```asm
Update_Player::
.Update_Player_Right:
  ld   a, [wInput]                                    ; load the input bitmask
  ld   b, a                                           ; keep the input in b
  bit  4, b                                           ; test the right bit (PADF_RIGHT)
  jr   z, .Update_Player_Left                         ; skip if right is not pressed
  ld   a, [wPlayerX]                                  ; load the player X
  cp   a, PLAYER_XMAX                                 ; compare with the right bound
  jr   nc, .Update_Player_Face_Right                  ; do not move past the bound
  inc  a                                              ; move one pixel right
  ld   [wPlayerX], a                                  ; store the player X
.Update_Player_Face_Right:
  ld   a, 3                                           ; load the right facing value
  ld   [wPlayerDir], a                                ; store the player facing
.Update_Player_Left:
  bit  5, b                                           ; test the left bit (PADF_LEFT)
  jr   z, .Update_Player_Up                           ; skip if left is not pressed
  ld   a, [wPlayerX]                                  ; load the player X
  cp   a, PLAYER_XMIN                                 ; compare with the left bound
  jr   c, .Update_Player_Face_Left                    ; do not move past the bound
  jr   z, .Update_Player_Face_Left                    ; do not move past the bound
  dec  a                                              ; move one pixel left
  ld   [wPlayerX], a                                  ; store the player X
.Update_Player_Face_Left:
  ld   a, 2                                           ; load the left facing value
  ld   [wPlayerDir], a                                ; store the player facing
.Update_Player_Up:
  bit  6, b                                           ; test the up bit (PADF_UP)
  jr   z, .Update_Player_Down                         ; skip if up is not pressed
  ld   a, [wPlayerY]                                  ; load the player Y
  cp   a, PLAYER_YMIN                                 ; compare with the top bound
  jr   c, .Update_Player_Face_Up                      ; do not move past the bound
  jr   z, .Update_Player_Face_Up                      ; do not move past the bound
  dec  a                                              ; move one pixel up
  ld   [wPlayerY], a                                  ; store the player Y
.Update_Player_Face_Up:
  ld   a, 1                                           ; load the up facing value
  ld   [wPlayerDir], a                                ; store the player facing
.Update_Player_Down:
  bit  7, b                                           ; test the down bit (PADF_DOWN)
  jr   z, .Update_Player_Return                       ; skip if down is not pressed
  ld   a, [wPlayerY]                                  ; load the player Y
  cp   a, PLAYER_YMAX                                 ; compare with the bottom bound
  jr   nc, .Update_Player_Face_Down                   ; do not move past the bound
  inc  a                                              ; move one pixel down
  ld   [wPlayerY], a                                  ; store the player Y
.Update_Player_Face_Down:
  ld   a, 0                                           ; load the down facing value
  ld   [wPlayerDir], a                                ; store the player facing
.Update_Player_Return:
  ret                                                 ; return to caller
```

We read `wInput` once and keep it in `B` so the whole routine tests the same frame's buttons. The input byte uses the `PADF_` layout from earlier: right is bit 4, left bit 5, up bit 6, down bit 7. Each direction follows the same shape. `bit n, b` tests one button and `jr z` skips the whole block when it is not pressed.

The two increasing directions, right and down, load the position and `cp` it against the maximum bound (`PLAYER_XMAX` is 152, `PLAYER_YMAX` is 128). `jr nc` means "at or past the bound", so we skip the `inc` and leave the position where it is; otherwise we move one pixel and store. The two decreasing directions, left and up, compare against the minimum bound (`PLAYER_XMIN` and `PLAYER_YMIN`, both 8) and guard with both `jr c` and `jr z`: carry means already below the bound and zero means exactly on it, and in either case we skip the `dec`. That double guard is why the player stops exactly at 8 rather than sliding one pixel under it.

Notice the facing label sits after the movement for each direction and is reached whether or not the move happened. So pressing a direction always updates `wPlayerDir`, even when the player is pinned against a wall. That is deliberate: aiming should still work when you are standing at the edge. Since the directions are handled in sequence, holding two at once moves the player diagonally and leaves it facing the last direction tested that was pressed.

## Try it

Hold Right for ten frames from the start position and the player should walk ten pixels right and end up facing right. Save this as `/tmp/player_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
print("start X=%d dir=%d" % (pb.memory[0xC0A2], pb.memory[0xC0A4]))
pb.button_press("right")
for _ in range(10):
    pb.tick()
print("after X=%d dir=%d" % (pb.memory[0xC0A2], pb.memory[0xC0A4]))
pb.stop(save=False)
```

Expected:

```bash
start X=80 dir=0
after X=90 dir=3
```

The player began at X 80 facing down (0), and ten frames of Right moved it exactly ten pixels to X 90 and set the facing to 3, the right code. Keep holding and X climbs one pixel per frame until it reaches 152, where the bound test stops it.

---
[<- Previous](chapter-10-game-state.md) | [Home](README.md) | [Next ->](chapter-12-enemies.md)
