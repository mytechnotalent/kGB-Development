# Appendix 8 - Troubleshooting

This appendix collects the build and runtime problems you are most likely to hit, with the cause and the fix for each.

Assembly is unforgiving, but the failures are few and each has a clean explanation. Work through this list top to bottom when something goes wrong; most problems are one of these.

## Build problems

### rgbasm: symbol not defined

You referenced a label or constant that another module owns, but it was not exported. Make sure the definition ends in a double colon (`Next_RNG::`, not `Next_RNG:`); a single colon keeps the label file-local. Constants must be defined with `DEF name EQU value` in an included file.

### rgbasm: file not found on INCLUDE

`INCLUDE "hardware.inc"` fails if the include path is not set. Assemble with `-i src/` as `build.sh` does: `rgbasm -i src/ -o build/<f>.o src/<f>.asm`.

### The ROM is not 32768 bytes

kGB is a 32 KiB ROM-only cartridge and must be exactly 32768 bytes. `rgbfix -p 0xFF kgb.gb` pads the image up to a valid size with `$FF`. The build prints `built kgb.gb: 32768 bytes` on success; if you see a different number, the pad step did not run.

## The ROM will not boot

### "Cartridge header checksum mismatch!" in PyBoy

This is the single most common runtime failure, and it almost always follows a byte patch. The header checksum at `$014D` must match the header bytes, and PyBoy refuses a ROM where it does not. The fix: after any change to the ROM bytes, re-run `rgbfix -v kgb.gb`, which rewrites the Nintendo logo and recomputes the checksum. A fresh `./build.sh` already does this; only hand-patched ROMs need the manual re-fix.

### The LCD never turns on; the game hangs at a blank screen

If the PC runs off into low memory and the LCD stays dark, suspect the demo. `Run_Demo` feeds a scripted input table through the real game loop with the LCD off. The demo pointer in `HL` and the current `(input, count)` in `DE` must be pushed and popped around the `Update_*` calls, because those routines clobber `HL` and `DE`. Omit the save/restore and the demo walks into garbage, the PC runs off, and the LCD never turns on. The source does this correctly with `push de` / `pop de` around the updates; if you are reimplementing it, that pairing is mandatory.

## The self-checks fail

### wSelfTest is 0, not 1

`wSelfTest` at `$C0BA` is the password round-trip result; it must read 1. `Verify_Password` builds a password for level 2 / score 5 / health 77, clobbers the state, decodes it with `Check_Password`, and confirms the decoded values match. A 0 means the encode/decode pair disagrees -- check the four keys (`PW_KEY0 $3B`, `PW_KEY1 $5D`, `PW_KEY2 $1E`, `PW_KEY3 $7C`) and the checksum formula `P3 = (P0 + P1 + P2 + $7C) AND $FF`.

### wResult is not $6A

`wResult` at `$C0B4` is the deterministic demo digest, and a clean ROM reads `$6A`. If it reads anything else, something that affects the simulation changed. This is by design -- the digest is the measurement backbone. Known shifts: seeding the RNG with `$1234` instead of `$ACE1` makes it `$3E`; editing level 1's enemy spawn table (`40, 40, 120, 100`) makes it `$E4`. If you did not mean to change the simulation, find what you touched. The digest folds level, score, health, player X and Y, enemy 0 X and Y, and both RNG bytes, so any of those drifting moves it.

### Two boots give different digests

The game is fully deterministic; two fresh boots must read the same `wResult`. If they differ, you are reading too early -- read after at least ~240 frames (the harness uses 300), because cartridge code does not run until frame 64 and the demo needs time to complete. A non-deterministic digest otherwise would mean an uninitialized value leaked into the simulation.

## Tooling problems

### "pyboy is not installed"

The harness prints `pyboy is not installed. Run: pip install pyboy` and exits with code 2. Install it with `python3 -m pip install pyboy`.

### mGBA rejects the ROM after a patch

Like PyBoy, mGBA validates the header checksum. Re-run `rgbfix -v kgb.gb` after any byte patch before loading it in mGBA.

## Try it

Reproduce the most instructive failure safely on a copy. From the repo root:

```bash
cp kgb.gb /tmp/broken.gb
printf '\xFF' | dd of=/tmp/broken.gb bs=1 seek=308 count=1 conv=notrunc   # corrupt a header byte at offset 0x134
python3 -c "from pyboy import PyBoy; PyBoy('/tmp/broken.gb', window='null')"
```

PyBoy prints `Cartridge header checksum mismatch!`. Now re-fix the header and it loads again:

```bash
rgbfix -v /tmp/broken.gb
python3 -c "from pyboy import PyBoy; PyBoy('/tmp/broken.gb', window='null')"
```

The second run boots without complaint -- the fix for the most common failure, demonstrated end to end.

---
[<- Previous](appendix-7-the-code-style.md) | [Home](README.md) | [Next ->](appendix-9-glossary.md)
