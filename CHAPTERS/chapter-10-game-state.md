# Chapter 10 - Game State

By the end of this chapter you will have written state.asm: Init_State, the single routine that resets a run to its starting conditions.

Every new game, and the scripted demo the engine runs at boot, needs the world put back to a known starting point: full health, no score, level 1, a cleared bullet and input history, a freshly seeded RNG, the player at its start position, and the first level's enemies spawned. We gather all of that into one routine, `Init_State`, so there is exactly one place that defines what "the beginning" means. It leans on the subsystem initializers we have already written.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "State", ROM0                                 ; code section
```

## Resetting the run

```asm
Init_State::
.Init_State_Counters:
  ld   a, HEALTH_START                                ; load the starting health
  ld   [wHealth], a                                   ; store the health
  xor  a, a                                           ; load zero
  ld   [wScore], a                                    ; clear the score
  ld   [wBulletActive], a                             ; clear the bullet
  ld   [wPrevInput], a                                ; clear the input history
  ld   [wMode], a                                     ; set playing mode
  ld   a, 1                                           ; load level one
  ld   [wLevel], a                                    ; store the level
.Init_State_Subsystems:
  call Init_RNG                                       ; seed the RNG
  call Init_Player                                    ; place the player
  call Load_Level                                     ; load the first level's enemies
.Init_State_Return:
  ret                                                 ; return to caller
```

The first block sets the scalar counters. We load `HEALTH_START`, which is 100, and store it into `wHealth`. Then we clear a run of bytes to zero. Rather than reload zero each time, we do `xor a, a` once, which is the standard SM83 idiom for setting the accumulator to zero (any value XORed with itself is zero), and then store that same `A` into four places in a row: `wScore` starts the run with no enemies defeated, `wBulletActive` guarantees no stray bullet is in flight, `wPrevInput` clears last frame's buttons so the very first frame cannot misfire an edge-triggered action, and `wMode` set to zero means the playing mode (1 is won, 2 is lost). Finally we load `1` into `wLevel`, because a fresh run always starts on level 1.

The second block delegates the structured setup. `Init_RNG` reseeds the generator to `$ACE1` so the run is deterministic from the start. `Init_Player` places the player at its start coordinates with a default facing. `Load_Level` reads `wLevel`, which we just set to 1, and copies level 1's enemy row into the enemy state, marking both enemies alive. Order matters here only in that `wLevel` must be set before `Load_Level` runs, which it is. Then `Init_State` returns, and the world is ready for the first frame.

## Try it

After boot we can read the whole starting snapshot back out of work RAM and confirm it matches what `Init_State` wrote. Save this as `/tmp/state_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):          # boot and settle into the game
    pb.tick()
m = pb.memory
print("health=%d score=%d level=%d mode=%d player=(%d,%d) dir=%d" % (
    m[0xC0A7], m[0xC0A8], m[0xC0A9], m[0xC0B5], m[0xC0A2], m[0xC0A3], m[0xC0A4]))
pb.stop(save=False)
```

Expected:

```bash
health=100 score=0 level=1 mode=0 player=(80,72) dir=0
```

Health is `HEALTH_START`, the score is zero, the level is 1, the mode is the playing mode, and the player sits at its start position (80, 72) facing down. Every one of those values traces directly back to a line of `Init_State` or to the subsystem it called.

---
[<- Previous](chapter-09-the-level-table.md) | [Home](README.md) | [Next ->](chapter-11-the-player.md)
