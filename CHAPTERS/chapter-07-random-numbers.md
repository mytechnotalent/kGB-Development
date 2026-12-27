# Chapter 7 - Random Numbers

By the end of this chapter you will have written rng.asm: a seeded 16-bit Galois LFSR that advances eight bits per call, giving the enemies their wander while keeping every run perfectly repeatable.

The enemies need to move unpredictably, but the whole engine also has to be deterministic: the demo self-check in a later chapter replays a scripted game and folds the outcome into a single golden byte, and that only works if "random" means the same thing on every boot. A pseudo-random generator seeded from a fixed value gives us both at once. We write it in `rng.asm` as a 16-bit linear-feedback shift register.

## Setting up the file

We include the constants and open a code section:

```asm
INCLUDE "constants.inc"

SECTION "RNG", ROM0                                   ; code section
```

We only need `constants.inc` here, for `RNG_SEED` and the `wRNG` state variable.

## Seeding the state

```asm
Init_RNG::
.Init_RNG_Store_Seed:
  ld   a, LOW(RNG_SEED)                               ; load the seed low byte
  ld   [wRNG + 0], a                                  ; store the RNG state low byte
  ld   a, HIGH(RNG_SEED)                              ; load the seed high byte
  ld   [wRNG + 1], a                                  ; store the RNG state high byte
.Init_RNG_Return:
  ret                                                 ; return to caller
```

`wRNG` is a two-byte state living at `$C0A5`. `RNG_SEED` is `$ACE1`. We split it with the assembler's `LOW` and `HIGH` operators and write `$E1` into the low byte and `$AC` into the high byte. Because the seed is a fixed constant, every run that calls `Init_RNG` starts the sequence from the identical point, and the enemies always wander the same way for the same inputs. That is exactly what makes the self-check reproducible.

## Advancing the generator

```asm
Next_RNG::
.Next_RNG_Load_State:
  ld   a, [wRNG + 0]                                  ; load the RNG state low byte
  ld   l, a                                           ; place the low byte into l
  ld   a, [wRNG + 1]                                  ; load the RNG state high byte
  ld   h, a                                           ; place the high byte into h
.Next_RNG_Advance:
  ld   b, 8                                           ; advance eight bits for a fresh byte
.Next_RNG_Step:
  srl  h                                              ; shift the high byte right, bit 0 into carry
  rr   l                                              ; rotate the low byte right through carry
  jr   nc, .Next_RNG_No_Tap                           ; the shifted-out bit was zero, skip the tap
  ld   a, h                                           ; load the high byte
  xor  a, $B4                                         ; apply the 0xB400 tap polynomial high byte
  ld   h, a                                           ; store the high byte
.Next_RNG_No_Tap:
  dec  b                                              ; count down the eight shifts
  jr   nz, .Next_RNG_Step                             ; repeat until the byte is advanced
.Next_RNG_Store_State:
  ld   a, l                                           ; load the new low byte
  ld   [wRNG + 0], a                                  ; store the RNG state low byte
  ld   a, h                                           ; load the new high byte
  ld   [wRNG + 1], a                                  ; store the RNG state high byte
.Next_RNG_Return:
  ld   a, l                                           ; return the low byte as the result
  ret                                                 ; return to caller
```

We load the 16-bit state into `HL` (low byte in `L`, high byte in `H`) and set a counter of 8 in `B`, because we want a whole fresh byte out of each call. Each pass through `.Next_RNG_Step` advances the register one bit. `srl h` shifts the high byte right and drops its old bit 0 into the carry; `rr l` then rotates the low byte right and pulls that carry into the top of `L`. Together those two instructions shift the full 16-bit value right by one, and the carry now holds the bit that fell off the bottom.

That falling bit is the feedback. When it is zero we do nothing. When it is one (`jr nc` not taken) we XOR the high byte with `$B4`, the high half of the tap polynomial `0xB400`. This is a Galois-form LFSR: instead of computing feedback into a single input bit, we flip a fixed set of taps whenever a one shifts out. The `0xB400` polynomial is maximal-length, so the register cycles through all 65535 non-zero states before repeating. Eight steps later we store `HL` back and return the new low byte in `A` as the random result.

## Try it

The RNG is the engine's only source of variation, so its seed is a fingerprint for the entire simulation. The demo self-check folds the end-of-run state into one byte at `wResult` (`$C0B4`); on the clean ROM that byte is `$6A`. Build the ROM and read it back. Save this as `/tmp/rng_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):          # boot past the logo and run the self-check
    pb.tick()
print("wResult = 0x%02X" % pb.memory[0xC0B4])   # the demo digest
pb.stop(save=False)
```

On the clean ROM you see:

```bash
wResult = 0x6A
```

Now change one thing. In `constants.inc` temporarily set `DEF RNG_SEED EQU $1234` instead of `$ACE1`, run `./build.sh`, and probe again:

```bash
wResult = 0x3E
```

That single seed change rippled through every enemy step and produced a completely different digest, which is the clearest possible proof that the RNG drives the whole simulation. Restore `$ACE1` and rebuild to return to `0x6A`.

---
[<- Previous](chapter-06-reading-the-joypad.md) | [Home](README.md) | [Next ->](chapter-08-collision-math.md)
