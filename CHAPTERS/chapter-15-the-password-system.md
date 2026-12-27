# Chapter 15 - The Password System

By the end of this chapter you will have written password.asm: an XOR-and-checksum password that encodes the player's progress, a decoder that validates and restores it, and a round-trip self-test that proves the pair are inverses.

Old Game Boy games without a battery kept your progress with passwords: a short code the game shows you and that you type back later. kGB does the same. A password is four bytes. The first three carry the level, score and health, each lightly obfuscated by exclusive-oring it with a fixed key so the raw numbers are not sitting in plain sight. The fourth byte is a checksum, so a mistyped code is rejected rather than silently loading garbage. We write three routines: `Make_Password` to build a code, `Check_Password` to validate and decode one, and `Verify_Password` to test the two against each other at boot.

## Setting up the file

```asm
INCLUDE "constants.inc"

SECTION "Password", ROM0                              ; code section
```

From `constants.inc` we use the four keys, which are fixed values chosen once and never changed: `PW_KEY0` is `$3B` (level), `PW_KEY1` is `$5D` (score), `PW_KEY2` is `$1E` (health) and `PW_KEY3` is `$7C` (the checksum key). We also use `wLevel`, `wScore`, `wHealth`, `wPassword` and `wSelfTest`.

## Building a password

```asm
Make_Password::
.Make_Password_Level:
  ld   a, [wLevel]                                    ; load the level
  xor  a, PW_KEY0                                     ; obfuscate with the level key
  ld   [wPassword + 0], a                             ; store password byte 0
  ld   c, a                                           ; start the running sum
.Make_Password_Score:
  ld   a, [wScore]                                    ; load the score
  xor  a, PW_KEY1                                     ; obfuscate with the score key
  ld   [wPassword + 1], a                             ; store password byte 1
  add  a, c                                           ; add to the running sum
  ld   c, a                                           ; keep the running sum
.Make_Password_Health:
  ld   a, [wHealth]                                   ; load the health
  xor  a, PW_KEY2                                     ; obfuscate with the health key
  ld   [wPassword + 2], a                             ; store password byte 2
  add  a, c                                           ; add to the running sum
.Make_Password_Checksum:
  add  a, PW_KEY3                                     ; add the checksum key
  ld   [wPassword + 3], a                             ; store the checksum byte
  ret                                                 ; return to caller
```

The three data bytes are built the same way. Load the value, `xor` it with that field's key, and store it into `wPassword`. XOR is its own inverse, so whatever `a ^ key` produces, applying the same key again recovers `a`; that is the property the decoder will lean on.

Running alongside the stores is a checksum. `ld c, a` seeds `C` with password byte 0. After the score byte is written, `add a, c` adds the previous sum back in and `ld c, a` keeps the new total; the health byte does the same. Finally `add a, PW_KEY3` folds in the checksum key `$7C` and we store the low byte of that sum as password byte 3. So byte 3 is `(P0 + P1 + P2 + $7C) AND $FF`, where the `AND $FF` is automatic because `A` is only eight bits wide.

Work the new-game values by hand to see a real code. At boot the level is `1`, the score `0` and the health `100`. Then P0 = `1 ^ $3B = $3A`, P1 = `0 ^ $5D = $5D`, P2 = `100 ^ $1E = $7A`, and P3 = `($3A + $5D + $7A + $7C) AND $FF = $8D`. The boot password is `3A 5D 7A 8D`.

## Validating and decoding

```asm
Check_Password::
.Check_Password_Sum:
  ld   a, [wPassword + 0]                             ; load password byte 0
  ld   c, a                                           ; start the running sum
  ld   a, [wPassword + 1]                             ; load password byte 1
  add  a, c                                           ; add to the running sum
  ld   c, a                                           ; keep the running sum
  ld   a, [wPassword + 2]                             ; load password byte 2
  add  a, c                                           ; add to the running sum
  add  a, PW_KEY3                                     ; add the checksum key
  ld   b, a                                           ; keep the expected checksum
.Check_Password_Compare:
  ld   a, [wPassword + 3]                             ; load the stored checksum
  cp   a, b                                           ; compare with the expected checksum
  jr   nz, .Check_Password_Fail                       ; reject on mismatch
.Check_Password_Decode:
  ld   a, [wPassword + 0]                             ; load password byte 0
  xor  a, PW_KEY0                                     ; recover the level
  ld   [wLevel], a                                    ; store the level
  ld   a, [wPassword + 1]                             ; load password byte 1
  xor  a, PW_KEY1                                     ; recover the score
  ld   [wScore], a                                    ; store the score
  ld   a, [wPassword + 2]                             ; load password byte 2
  xor  a, PW_KEY2                                     ; recover the health
  ld   [wHealth], a                                   ; store the health
  scf                                                 ; set carry to report success
  ret                                                 ; return to caller
.Check_Password_Fail:
  or   a, a                                           ; clear carry to report failure
  ret                                                 ; return to caller
```

The decoder recomputes the checksum exactly as `Make_Password` did, summing the three stored data bytes plus `PW_KEY3`, and keeps that expected value in `B`. `Check_Password_Compare` loads the stored byte 3 and does `cp a, b`; on a mismatch `jr nz` jumps to `Check_Password_Fail`, which does `or a, a` (clearing carry) and returns. Carry clear is our "rejected" signal.

On a match we decode. Each data byte is `xor`-ed with the same key used to build it, which undoes the obfuscation, and the recovered level, score and health are written back into the live state. `scf` sets the carry flag, our "valid" signal, and we return. A caller tests carry: set means the state was restored, clear means the code was rejected and nothing was touched except the throwaway computation.

## The round-trip self-test

We do not want to ship a decoder that disagrees with the encoder. `Verify_Password` proves they agree, in the ROM itself, every boot:

```asm
Verify_Password::
.Verify_Password_Known_State:
  ld   a, 2                                           ; load a known level
  ld   [wLevel], a                                    ; set the level
  ld   a, 5                                           ; load a known score
  ld   [wScore], a                                    ; set the score
  ld   a, 77                                          ; load a known health
  ld   [wHealth], a                                   ; set the health
.Verify_Password_Build:
  call Make_Password                                  ; build the password
.Verify_Password_Clobber:
  xor  a, a                                           ; load zero
  ld   [wLevel], a                                    ; clear the level
  ld   [wScore], a                                    ; clear the score
  ld   [wHealth], a                                   ; clear the health
.Verify_Password_Check:
  call Check_Password                                 ; validate and decode the password
  jr   nc, .Verify_Password_Fail                      ; fail if rejected
  ld   a, [wLevel]                                    ; load the decoded level
  cp   a, 2                                           ; compare with the known level
  jr   nz, .Verify_Password_Fail                      ; fail on mismatch
  ld   a, [wScore]                                    ; load the decoded score
  cp   a, 5                                           ; compare with the known score
  jr   nz, .Verify_Password_Fail                      ; fail on mismatch
  ld   a, [wHealth]                                   ; load the decoded health
  cp   a, 77                                          ; compare with the known health
  jr   nz, .Verify_Password_Fail                      ; fail on mismatch
.Verify_Password_Pass:
  ld   a, 1                                           ; load the success value
  ld   [wSelfTest], a                                 ; record success
  ret                                                 ; return to caller
.Verify_Password_Fail:
  xor  a, a                                           ; load zero
  ld   [wSelfTest], a                                 ; record failure
  ret                                                 ; return to caller
```

The test plants a known progress (level `2`, score `5`, health `77`), builds a password from it, then deliberately clobbers the live state to zero so a passing result cannot be an accident of leftover values. It calls `Check_Password` and immediately checks carry with `jr nc`: a rejected code is a failure. Then it reads back each field and compares it with the original. Any mismatch jumps to `Verify_Password_Fail`, which stores `0` in `wSelfTest`. Only if the decode succeeded and all three fields match does it reach `Verify_Password_Pass` and store `1`. `Start` runs this before the player ever presses a button, so a broken password system announces itself instantly instead of corrupting a save.

## Try it

Boot the ROM headless and read both the self-test flag and the live password. Save this as `/tmp/pw_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):          # boot past the logo into the game
    pb.tick()
print("wSelfTest = %d" % pb.memory[0xC0BA])                 # 1 means round-trip passed
pw = [pb.memory[0xC0B6 + i] for i in range(4)]              # wPassword, 4 bytes
print("password  = " + " ".join("%02X" % b for b in pw))
pb.stop(save=False)
```

With the clean ROM you should see:

```bash
wSelfTest = 1
password  = 3A 5D 7A 8D
```

The `1` is `Verify_Password` reporting that the encoder and decoder round-tripped level `2`, score `5`, health `77` exactly. The four bytes are the live password for the new-game state (level `1`, score `0`, health `100`), and they match the `3A 5D 7A 8D` we worked out by hand, confirming keys `$3B`, `$5D`, `$1E` and the checksum key `$7C` are all doing what we wrote them to.

---
[<- Previous](chapter-14-win-and-lose.md) | [Home](README.md) | [Next ->](chapter-16-the-demo-self-check.md)
