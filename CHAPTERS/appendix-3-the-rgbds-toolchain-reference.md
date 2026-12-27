# Appendix 3 - The RGBDS Toolchain Reference

This appendix is a reference for the rgbasm, rgblink and rgbfix options the book uses to turn `.asm` files into a bootable cartridge.

RGBDS (the Rednex Game Boy Development System) is the assembler suite kGB is built with. This book was written against v1.0.4 or newer (`brew install rgbds`). Three programs do the work: `rgbasm` assembles one source file into an object file, `rgblink` links the objects into a ROM image, and `rgbfix` stamps the cartridge header so a real Game Boy -- and PyBoy -- will accept it. The whole pipeline lives in `build.sh`.

## The build in one script

`build.sh` is the authoritative build. Its core is a loop that assembles each module in a deliberate order, then one link and one fix:

```bash
MODS="header oam_dma input rng math levels state player enemy bullet game password demo hud video oam tiles main"

mkdir -p build
OBJS=""
for f in $MODS; do
  rgbasm -i src/ -o "build/$f.o" "src/$f.asm"
  OBJS="$OBJS build/$f.o"
done

rgblink -o kgb.gb -n kgb.sym $OBJS
rgbfix -v -p 0xFF kgb.gb
```

The linker resolves cross-module references, so the order is not strictly required, but keeping it fixed documents how the engine is layered. A convenience `Makefile` wraps this: `make` builds `kgb.gb`, `make test` builds and runs the PyBoy harness, and `make clean` removes `build`, `kgb.gb` and `kgb.sym`.

## rgbasm -- the assembler

`rgbasm` turns one source file into one object file. kGB invokes it as `rgbasm -i src/ -o build/<f>.o src/<f>.asm`.

| Option | Meaning |
|--------|---------|
| `-i src/` | add `src/` to the include search path so `INCLUDE "hardware.inc"` resolves |
| `-o build/<f>.o` | write the object file to this path |
| `src/<f>.asm` | the one source file to assemble |

The directives kGB leans on inside those files:

| Directive | Purpose | kGB example |
|-----------|---------|-------------|
| `INCLUDE` | pull in another source file | `INCLUDE "hardware.inc"` |
| `DEF name EQU value` | define a constant | `DEF RNG_SEED EQU $ACE1` |
| `SECTION "name", ROM0[addr]` | place code/data at a fixed address | `SECTION "Header", ROM0[$0100]` |
| `SECTION "name", ROM0` | let the linker place the section | `SECTION "RNG", ROM0` |
| `db` / `dw` / `ds` | emit bytes / words / reserved space | `ds $0150 - @, $00` (header.asm) |
| `LOW()` / `HIGH()` | split a 16-bit value into bytes | `ld a, HIGH(wShadowOAM)` |
| `label::` | export a label for other modules | `Next_RNG::` |
| `.label:` | a local label scoped to the routine | `.Next_RNG_Step:` |
| `@` | the current address | `ds $0150 - @, $00` |

A double colon (`::`) exports a symbol so another module can `call` it; a single colon keeps it file-local. A leading dot makes a label local to the enclosing global label, which is how kGB names every loop target after its routine. `@` evaluates to the current program counter, used in the header to pad exactly up to `$0150`.

## rgblink -- the linker

`rgblink` stitches the object files into a single ROM image and writes a symbol map. kGB invokes it as `rgblink -o kgb.gb -n kgb.sym $OBJS`.

| Option | Meaning |
|--------|---------|
| `-o kgb.gb` | write the linked ROM image to this path |
| `-n kgb.sym` | write a symbol map (name -> bank:address) |
| `$OBJS` | every object file, in build order |

The `kgb.sym` file is what the hacking course reads to find routines by name. On ROM0 (bank 0) the file offset equals the address, so a symbol listed as `00:0043` -- `Make_Password` -- sits at file offset `0x43`. The map names every exported routine: `0043 Make_Password`, `0065 Check_Password`, `0097 Verify_Password`, `0150 Start`, `0186 Main_Loop`, `0438 Run_Demo`, `0466 Compute_Result`, `0026 LEVELS`, `065e VBlank_Handler` and the rest.

## rgbfix -- the header

`rgbfix` writes the cartridge header the hardware checks at boot. kGB invokes it as `rgbfix -v -p 0xFF kgb.gb`.

| Option | Meaning |
|--------|---------|
| `-v` | validate and fix: write the Nintendo logo and the header checksums |
| `-p 0xFF` | pad the ROM up to the next valid size, filling with `$FF` |

`-v` is the critical one. It writes the Nintendo logo bytes and computes the header checksum at `$014D`. PyBoy refuses a ROM with a bad header checksum ("Cartridge header checksum mismatch!"), so after any byte patch to the ROM you must re-run `rgbfix -v` or it will not boot. `-p 0xFF` rounds the image up to a legal cartridge size; for kGB that produces exactly 32768 bytes (32 KiB, ROM-only MBC0).

## Try it

Run the real build and confirm the output size:

```bash
./build.sh
```

The last line should read `built kgb.gb: 32768 bytes`. Then inspect the symbol map the linker produced:

```bash
grep -iE "Make_Password|Start|Run_Demo" kgb.sym
```

You will see `Make_Password` at `0043`, `Start` at `0150` and `Run_Demo` at `0438`, each symbol's address equal to its file offset on bank 0.

---
[<- Previous](appendix-2-hardware-register-reference.md) | [Home](README.md) | [Next ->](appendix-4-the-game-boy-memory-map.md)
