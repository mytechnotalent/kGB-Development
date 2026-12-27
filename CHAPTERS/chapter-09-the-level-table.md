# Chapter 9 - The Level Table

By the end of this chapter you will have written levels.asm: a ROM data table of enemy spawn positions and Load_Level, the routine that copies the current level's row into the enemy state.

kGB has three levels, and each one differs only in where its two enemies start. That is pure data, so we keep it as data: a flat table in ROM with one fixed row per level, and a small routine that reads the row for the current level into work RAM. Separating the data from the code this way means adding a level later is just adding four bytes.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "Levels", ROM0                                ; code section
```

## Loading a level

```asm
Load_Level::
.Load_Level_Index:
  ld   a, [wLevel]                                    ; load the current level number
  dec  a                                              ; convert to a zero-based index
  add  a, a                                           ; multiply the index by two
  add  a, a                                           ; multiply again for four bytes per level
  ld   e, a                                           ; place the offset low byte
  ld   d, 0                                           ; clear the offset high byte
  ld   hl, LEVELS                                     ; load the level table base
  add  hl, de                                         ; point at the current level row
.Load_Level_Enemy0:
  ld   a, [hl+]                                       ; load enemy 0 X, advance
  ld   [wEnemyX + 0], a                               ; store enemy 0 X
  ld   a, [hl+]                                       ; load enemy 0 Y, advance
  ld   [wEnemyY + 0], a                               ; store enemy 0 Y
.Load_Level_Enemy1:
  ld   a, [hl+]                                       ; load enemy 1 X, advance
  ld   [wEnemyX + 1], a                               ; store enemy 1 X
  ld   a, [hl+]                                       ; load enemy 1 Y, advance
  ld   [wEnemyY + 1], a                               ; store enemy 1 Y
.Load_Level_Alive:
  ld   a, 1                                           ; load the alive flag
  ld   [wEnemyAlive + 0], a                           ; mark enemy 0 alive
  ld   [wEnemyAlive + 1], a                           ; mark enemy 1 alive
.Load_Level_Return:
  ret                                                 ; return to caller
```

`wLevel` is one-based (the game starts on level 1), so the first thing we do is `dec a` to turn it into a zero-based index. Each level row is four bytes, so we need to multiply the index by four to get the byte offset into the table. There is no multiply instruction, but we do not need one: `add a, a` doubles the accumulator, and doing it twice multiplies by four. We put the offset in `DE` (low byte in `E`, zero in `D`), load the table base address into `HL` with `ld hl, LEVELS`, and `add hl, de` to point at the start of the current level's row.

From there we walk the row with the post-increment load `ld a, [hl+]`, which reads the byte at `HL` and then advances `HL` by one. Four of those reads copy enemy 0's X and Y and enemy 1's X and Y into their work-RAM slots in order. Finally we load `1` and store it into both `wEnemyAlive` flags, because loading a level always brings its enemies to life. Then we return.

## The table itself

```asm
;
; The level table. Four bytes per level: enemy 0 X, Y then enemy 1 X, Y.
;
LEVELS::
  db   40, 40, 120, 100                               ; level 1 enemy positions
  db   30, 110, 136, 24                               ; level 2 enemy positions
  db   80, 24, 80, 120                                ; level 3 enemy positions
```

Each `db` line is one level: enemy 0's X and Y, then enemy 1's X and Y. Level 1 spawns enemies at (40, 40) and (120, 100); level 2 at (30, 110) and (136, 24); level 3 at (80, 24) and (80, 120). Because `LEVELS` is exported with the double colon, `Load_Level` and the rest of the engine can all reach it by name, and the linker resolves the address for us.

## Try it

We do not need to know where the table landed in ROM to prove it works: we can let the game load a level for us. When both enemies are dead, the game advances to the next level and calls `Load_Level`, which should repopulate the enemy state with the next row. Save this as `/tmp/level_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
m = pb.memory
print("level=%d" % m[0xC0A9])
m[0xC0AE] = 0; m[0xC0AF] = 0        # clear both enemy alive flags
pb.tick()                           # one frame: the game advances and loads
print("level=%d enemy0=(%d,%d) enemy1=(%d,%d)" % (
    m[0xC0A9], m[0xC0AA], m[0xC0AC], m[0xC0AB], m[0xC0AD]))
pb.stop(save=False)
```

Expected:

```bash
level=1
level=2 enemy0=(30,110) enemy1=(136,24)
```

Clearing both alive flags makes the game decide the level is cleared; it advances `wLevel` to 2 and calls `Load_Level`, which copies level 2's row straight out of the table. The positions it writes, (30, 110) and (136, 24), are exactly the second `db` line we wrote.

---
[<- Previous](chapter-08-collision-math.md) | [Home](README.md) | [Next ->](chapter-10-game-state.md)
