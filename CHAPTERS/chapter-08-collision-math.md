# Chapter 8 - Collision Math

By the end of this chapter you will have written math.asm: Boxes_Overlap, an axis-aligned overlap test that uses no multiply, folds each axis gap to its absolute value, and reports the answer in the carry flag.

Two questions in kGB reduce to the same geometry: did a bullet hit an enemy, and is an enemy touching the player? Both are "do these two boxes overlap?" The Sharp SM83 has no multiply instruction and no cheap signed comparison, so we write the smallest test that works: on each axis take the gap between the two centers, make it positive, and compare it against a single threshold. If both axes are within range, the boxes overlap. The threshold is `HIT_RANGE`, which is 8.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "Math", ROM0                                  ; code section
```

We pull in `constants.inc` for `HIT_RANGE` and open the `Math` section.

## The overlap test

The routine takes the first box center in `b` (X) and `c` (Y), and the second in `d` (X) and `e` (Y):

```asm
Boxes_Overlap::
.Boxes_Overlap_X:
  ld   a, b                                           ; load the first box X
  sub  a, d                                           ; subtract the second box X
  jr   nc, .Boxes_Overlap_X_Test                      ; skip negation when already positive
  cpl                                                 ; complement for two's-complement negate
  inc  a                                              ; finish the negate to get the absolute value
.Boxes_Overlap_X_Test:
  cp   a, HIT_RANGE                                   ; compare the X distance with the range
  jr   nc, .Boxes_Overlap_None                        ; no overlap when X distance is too large
.Boxes_Overlap_Y:
  ld   a, c                                           ; load the first box Y
  sub  a, e                                           ; subtract the second box Y
  jr   nc, .Boxes_Overlap_Y_Test                      ; skip negation when already positive
  cpl                                                 ; complement for two's-complement negate
  inc  a                                              ; finish the negate to get the absolute value
.Boxes_Overlap_Y_Test:
  cp   a, HIT_RANGE                                   ; compare the Y distance with the range
  jr   nc, .Boxes_Overlap_None                        ; no overlap when Y distance is too large
.Boxes_Overlap_Yes:
  scf                                                 ; set carry to report an overlap
  ret                                                 ; return to caller
.Boxes_Overlap_None:
  or   a, a                                           ; clear carry to report no overlap
  ret                                                 ; return to caller
```

Start with the X axis. We load the first center and `sub a, d` to get the signed gap. Subtraction sets the carry flag when it borrows, which happens exactly when the first value was smaller than the second, so carry set means the result went negative. If no borrow occurred (`jr nc`), `A` already holds the positive distance and we skip ahead. If a borrow did occur, `A` holds a negative number in two's-complement form, and the pair `cpl` then `inc a` negates it: `cpl` flips every bit and `inc` adds one, which is the definition of two's-complement negation. Either way `A` now holds the absolute distance on the X axis, computed with nothing but a subtract and, at worst, a complement and an increment.

Then `cp a, HIT_RANGE` compares that distance against 8. `cp` is a subtract that throws away the result and keeps only the flags, and it sets carry when the distance is below 8. We branch on `jr nc`: no carry means the distance is 8 or more, the boxes are too far apart on this axis, and we jump straight to `.Boxes_Overlap_None`. Only distances strictly under 8 fall through to test the Y axis, which repeats the identical logic.

If both axes survive, we reach `.Boxes_Overlap_Yes` and `scf` sets the carry flag to report an overlap. If either axis was too wide we land on `.Boxes_Overlap_None`, where `or a, a` clears the carry (ORing a register with itself never sets carry). The caller simply tests carry afterwards. The enemy code calls this with the enemy and player boxes, and the bullet code calls it with the bullet and enemy boxes.

## Try it

We can watch `Boxes_Overlap` fire through its caller in the enemy contact code: coincident boxes overlap and drain one health, boxes 60 pixels apart do not. Save this as `/tmp/overlap_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
m = pb.memory
# coincident: player and enemy 0 on the same pixel
m[0xC0A7] = 100                    # wHealth
m[0xC0A2] = 60; m[0xC0A3] = 60     # player X, Y
m[0xC0AA] = 60; m[0xC0AC] = 60     # enemy 0 X, Y
m[0xC0AE] = 1; m[0xC0AF] = 0       # enemy 0 alive, enemy 1 disabled
before = m[0xC0A7]; pb.tick()
print("coincident: %d -> %d" % (before, m[0xC0A7]))
# 60 pixels apart on the X axis
m[0xC0A7] = 100; m[0xC0AA] = 120; m[0xC0AC] = 60
m[0xC0AE] = 1; m[0xC0AF] = 0
before = m[0xC0A7]; pb.tick()
print("60 apart:   %d -> %d" % (before, m[0xC0A7]))
pb.stop(save=False)
```

Expected:

```bash
coincident: 100 -> 99
60 apart:   100 -> 100
```

Coincident boxes overlap, carry comes back set, and the enemy removes one health. Sixty pixels apart the X distance is far past `HIT_RANGE`, so the first axis test already clears carry and the health holds steady.

---
[<- Previous](chapter-07-random-numbers.md) | [Home](README.md) | [Next ->](chapter-09-the-level-table.md)
