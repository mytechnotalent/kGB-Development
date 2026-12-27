# Chapter 1 - The Project Skeleton

By the end of this chapter you will have a source tree, a build script and a Makefile that assemble a complete 32 KiB kGB ROM that boots.

Every real project starts as an empty folder, and ours is no different. Before we write a single instruction of game logic, we lay down the scaffolding that turns a pile of `.asm` files into a cartridge the Game Boy will run. Get this right once and you never think about it again: for the rest of the book you just add code and type one command.

## The layout

kGB keeps all of its source in a single `src/` directory. Each module is one `.asm` file with one clear job, and two shared include files hold the things every module needs to agree on. Here is the shape we are building toward:

```bash
kGB-Development/
  build.sh          # assemble, link and fix the ROM
  Makefile          # make / make test / make clean
  src/
    hardware.inc    # hardware register names and bits
    constants.inc   # the WRAM map and game constants
    header.asm      # the cartridge header and entry point
    oam_dma.asm     # the sprite DMA routine
    input.asm       # the joypad reader
    rng.asm         # the random-number generator
    math.asm        # collision math
    levels.asm      # the level table
    state.asm       # game-state initialisation
    player.asm      # player movement
    enemy.asm       # enemy AI
    bullet.asm      # the bullet system
    game.asm        # win and lose logic
    password.asm    # the password save system
    demo.asm        # the deterministic self-check
    hud.asm         # the on-screen HUD and font
    video.asm       # the LCD, palettes and VBlank
    oam.asm         # shadow-OAM sprite building
    tiles.asm       # the tile graphics
    main.asm        # Start and the main loop
  test/
    check.py        # the PyBoy verification harness
```

The `.inc` files are not assembled on their own. They are text we pull into other files with `INCLUDE`, so that a register address or a WRAM label is written down in exactly one place. We build those two includes in the next two chapters; from Chapter 4 on, every `.asm` file begins by including them.

## The build script

The whole toolchain lives in one short shell script. We write `build.sh` in the project root:

```bash
#!/usr/bin/env bash
#
# build.sh - assemble, link and fix the kGB ROM with RGBDS.
#
# Usage: ./build.sh
# Output: kgb.gb (32 KiB) and kgb.sym (symbol map).
#
set -euo pipefail
cd "$(dirname "$0")"

# Module link order. Dependencies are resolved by the linker, but keeping a
# deliberate order documents how the engine is layered.
MODS="header oam_dma input rng math levels state player enemy bullet game password demo hud video oam tiles main"

mkdir -p build
OBJS=""
for f in $MODS; do
  rgbasm -i src/ -o "build/$f.o" "src/$f.asm"
  OBJS="$OBJS build/$f.o"
done

rgblink -o kgb.gb -n kgb.sym $OBJS
rgbfix -v -p 0xFF kgb.gb

echo "built kgb.gb: $(wc -c < kgb.gb) bytes"
```

Read it top to bottom. `set -euo pipefail` tells the shell to stop the instant anything fails, so a broken build never hides behind a later success. `cd "$(dirname "$0")"` moves into the project root no matter where you ran the script from.

The `MODS` line is the heart of it. It lists every module in a deliberate order:

```bash
header oam_dma input rng math levels state player enemy bullet game password demo hud video oam tiles main
```

The linker would happily accept these modules in any order, because it fixes up cross-references after the fact. We fix the order anyway because it documents how the engine is layered: the header first, then the low-level helpers (DMA, input, RNG, math), then the data and state, then the actors (player, enemy, bullet), then the systems built on top, and `main` last because it ties everything together.

The loop runs `rgbasm` once per module. The `-i src/` flag adds `src/` to the include path so that `INCLUDE "hardware.inc"` finds the file. Each run turns one `src/$f.asm` into one `build/$f.o` object file, and we collect the object names in `OBJS`.

Then two commands finish the job. `rgblink` stitches the object files into `kgb.gb` and writes a symbol map to `kgb.sym` with `-n`. `rgbfix -v -p 0xFF` stamps the Nintendo logo and the header checksums into the ROM and pads the file out with `0xFF` bytes. That padding is why the output is always exactly 32768 bytes: a 32 KiB ROM-only cartridge.

## The Makefile

For convenience we wrap the script in a tiny `Makefile`:

```bash
# Makefile - convenience wrapper around build.sh and the test harness.
#
#   make        build kgb.gb
#   make test   build and run the PyBoy check harness
#   make clean  remove build artifacts

.PHONY: all test clean

all: kgb.gb

kgb.gb: $(wildcard src/*.asm) $(wildcard src/*.inc) build.sh
	./build.sh

test: kgb.gb
	python3 test/check.py

clean:
	rm -rf build kgb.gb kgb.sym
```

The `kgb.gb` rule depends on every `.asm` and `.inc` file and on `build.sh` itself, so `make` rebuilds whenever any source changes and does nothing when nothing has changed. `make test` builds and then runs the PyBoy harness in `test/check.py`, which boots the ROM headless and asserts the golden values this book relies on. `make clean` throws away the build directory and the ROM so you can start fresh.

## Try it

Make the script executable and run it:

```bash
chmod +x build.sh
./build.sh
```

You should see exactly this line:

```bash
built kgb.gb: 32768 bytes
```

A 32768-byte `kgb.gb` and a `kgb.sym` symbol map now sit in the project root. That is a real, bootable cartridge: load it in an emulator and the DMG boot ROM will scroll its logo and jump into our code. There is nothing to see yet because we have not drawn anything, but the skeleton is standing. Everything from here is filling it in.

---
[<- Previous](preamble-09-the-code-style.md) | [Home](README.md) | [Next ->](chapter-02-hardware-inc.md)
