# Chapter 16 - The Demo Self-Check

By the end of this chapter you will have written demo.asm: a scripted run of the real game loop, played with the screen off at boot, folded into a single deterministic digest byte that any change to the game will move.

How do you know a change you just made to the player, the enemies or the RNG did what you intended and nothing else? You could stare at the screen, but the eye is a poor instrument. kGB gives itself a better one. Before the player ever takes control, `Start` plays a fixed sequence of inputs through the exact same update routines the live game uses, with the LCD off so it costs only a few milliseconds, then sums the final state into one byte at `wResult`. Because the script is fixed and the RNG is seeded to a constant, that byte is the same on every boot of a given build. Change anything that touches the simulation and the byte changes. This is the measurement backbone of the whole project.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "Demo", ROM0                                  ; code section
```

We use the state variables and the `PADF_` button bits to spell out the scripted inputs.

## Replaying the script

```asm
Run_Demo::
.Run_Demo_Init:
  ld   hl, DEMO                                       ; point at the demo script
.Run_Demo_Next_Pair:
  ld   a, [hl+]                                       ; load the input byte, advance
  ld   d, a                                           ; keep the input in d
  ld   a, [hl+]                                       ; load the frame count, advance
  and  a, a                                           ; test for the end sentinel
  jr   z, .Run_Demo_Finish                            ; finish when the count is zero
  ld   e, a                                           ; keep the frame count in e
.Run_Demo_Frame:
  ld   a, d                                           ; load the scripted input
  ld   [wInput], a                                    ; publish it as this frame's input
  push de                                             ; save the input and frame count
  push hl                                             ; save the demo script pointer
  call Update_Player                                  ; move the player
  call Fire_Bullet                                    ; fire on a fresh A press
  call Update_Bullet                                  ; advance the bullet and resolve hits
  call Update_Enemies                                 ; move the enemies and apply contact
  call Update_Game                                    ; handle level progress and win or lose
  pop  hl                                             ; restore the demo script pointer
  pop  de                                             ; restore the input and frame count
  ld   a, d                                           ; load the scripted input again
  ld   [wPrevInput], a                                ; record it so A fires once per segment
  dec  e                                              ; decrement the frame count
  jr   nz, .Run_Demo_Frame                            ; loop over the segment's frames
  jr   .Run_Demo_Next_Pair                            ; advance to the next pair
.Run_Demo_Finish:
  call Compute_Result                                 ; checksum the final state
  ret                                                 ; return to caller
```

`Run_Demo` walks the `DEMO` table a pair at a time. `HL` points into the table; `ld a, [hl+]` reads the input bitmask and bumps `HL`, and we park it in `D`. The next `ld a, [hl+]` reads the frame count. `and a, a` tests it: a count of zero is the end sentinel, so `jr z` exits to `Run_Demo_Finish`. Otherwise the count goes into `E` and we enter the per-frame loop.

Each frame writes the scripted input to `wInput` and then calls the identical chain the main loop uses: `Update_Player`, `Fire_Bullet`, `Update_Bullet`, `Update_Enemies`, `Update_Game`. This is the point of the whole file: the demo is not a separate simulation, it is the real game driven by canned input.

The `push de` and `push hl` around those calls are not optional bookkeeping, they are correctness. The update routines freely use `HL` and `DE` as scratch, so without saving them the demo would lose both its script pointer and its `(input, count)` pair the moment `Update_Player` returned. `HL` would then point at garbage, the demo would run off into low memory, and the LCD would never come back on. We save them before the chain and restore them after.

After the chain, `ld a, d` reloads the scripted input and writes it to `wPrevInput`. That is what makes `Fire_Bullet` fire exactly once per segment: it looks for a fresh A press, the edge from "not pressed" to "pressed", and by copying this frame's input into `wPrevInput` we ensure A looks held, not freshly pressed, on the following frame. `dec e` counts down the segment and `jr nz` loops; when the segment is done we `jr` back for the next pair.

## Folding the state into a digest

```asm
Compute_Result::
.Compute_Result_Sum:
  ld   a, [wLevel]                                    ; load the level
  ld   c, a                                           ; start the running sum
  ld   a, [wScore]                                    ; load the score
  add  a, c                                           ; add to the sum
  ld   c, a                                           ; keep the sum
  ld   a, [wHealth]                                   ; load the health
  add  a, c                                           ; add to the sum
  ld   c, a                                           ; keep the sum
  ld   a, [wPlayerX]                                  ; load the player X
  add  a, c                                           ; add to the sum
  ld   c, a                                           ; keep the sum
  ld   a, [wPlayerY]                                  ; load the player Y
  add  a, c                                           ; add to the sum
  ld   c, a                                           ; keep the sum
  ld   a, [wEnemyX + 0]                               ; load enemy 0 X
  add  a, c                                           ; add to the sum
  ld   c, a                                           ; keep the sum
  ld   a, [wEnemyY + 0]                               ; load enemy 0 Y
  add  a, c                                           ; add to the sum
  ld   c, a                                           ; keep the sum
  ld   a, [wRNG + 0]                                  ; load the RNG low byte
  add  a, c                                           ; add to the sum
  ld   c, a                                           ; keep the sum
  ld   a, [wRNG + 1]                                  ; load the RNG high byte
  add  a, c                                           ; add to the sum
  ld   [wResult], a                                   ; store the state checksum
  ret                                                 ; return to caller
```

`Compute_Result` is an additive checksum of the end state: it adds the level, score, health, player X and Y, the first enemy's X and Y, and both bytes of the RNG state, keeping the running total in `C` and the live addend in `A`. The sum wraps in eight bits, which is fine; the `AND $FF` is implicit in `A`. The digest is `wResult = (level + score + health + playerX + playerY + enemyX0 + enemyY0 + rngLo + rngHi) AND $FF`. Because the RNG state is included, even a change that leaves positions identical but advances the generator differently still shifts the byte.

## The script

```asm
DEMO:
  db   PADF_DOWN,             30                      ; move down
  db   PADF_DOWN | PADF_A,    2                       ; fire downward
  db   PADF_DOWN,             18                      ; keep moving down
  db   PADF_RIGHT,            34                      ; move right
  db   PADF_RIGHT | PADF_A,   2                       ; fire to the right
  db   PADF_RIGHT,            18                      ; keep moving right
  db   PADF_UP,               40                      ; move up
  db   PADF_UP | PADF_A,      2                       ; fire upward
  db   PADF_UP,               18                      ; keep moving up
  db   PADF_LEFT,             40                      ; move left
  db   PADF_LEFT | PADF_A,    2                       ; fire to the left
  db   PADF_LEFT,             30                      ; keep moving left
  db   0,                     0                       ; end of the demo
```

Each row is an input bitmask followed by a frame count. The robot walks down, right, up and left, slipping a two-frame segment with the A bit set into each leg to fire one bullet in that direction. The final `db 0, 0` is the sentinel `Run_Demo` looks for: a zero count ends the run.

## Try it

Boot the clean ROM and read the digest, then boot it again to prove it is deterministic. Save this as `/tmp/demo_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy

def boot_and_read():
    pb = PyBoy("kgb.gb", window="null")
    for _ in range(300):      # the demo has already run before frame 300
        pb.tick()
    v = pb.memory[0xC0B4]     # wResult, the digest byte
    pb.stop(save=False)
    return v

a = boot_and_read()
b = boot_and_read()
print("wResult = 0x%02X" % a)
print("deterministic: %s" % (a == b))
```

You should see the golden digest, identical across both boots:

```bash
wResult = 0x6A
deterministic: True
```

That `0x6A` is the fingerprint of a clean build. It is worth confirming the digest is actually sensitive: reseed the RNG with `$1234` instead of `$ACE1` and `wResult` becomes `$3E`; change level 1's enemy spawn table from `40, 40, 120, 100` to `100, 120, 8, 150` and it becomes `$E4`. Any byte you touch that reaches the simulation moves the number, which is exactly why this one byte can stand guard over the whole engine.

---
[<- Previous](chapter-15-the-password-system.md) | [Home](README.md) | [Next ->](chapter-17-the-hud-and-font.md)
