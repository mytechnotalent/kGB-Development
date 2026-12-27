# Preamble 6 - The RGBDS Toolchain

By the end of this preamble you will understand how rgbasm, rgblink and rgbfix turn a pile of .asm files into a bootable cartridge.

An assembler does not run your program. It translates it. The three tools of the RGBDS suite form a short pipeline that takes human-readable `.asm` text at one end and emits a `kgb.gb` file at the other, a byte-for-byte image of a Game Boy cartridge. Each tool has one job, and understanding the split is what lets you reason about build errors, symbol maps and the exact size of the ROM. We install the suite with `brew install rgbds` (kGB targets v1.0.4 or newer) and drive all three from the `build.sh` script you wrote in Chapter 1.

## rgbasm: text into object code

`rgbasm` is the assembler proper. It reads one `.asm` file and produces one `.o` object file. The object file is not yet runnable: it holds the machine code for that module plus a list of unresolved references, the names of labels defined in other files that this module calls. kGB runs `rgbasm` once per module inside a loop:

```bash
for f in $MODS; do
  rgbasm -i src/ -o "build/$f.o" "src/$f.asm"
  OBJS="$OBJS build/$f.o"
done
```

The `-o` flag names the output object; the `-i src/` flag adds `src/` to the include search path so that a line like `INCLUDE "hardware.inc"` finds the file. That `INCLUDE` is pure text substitution done by the assembler: `hardware.inc` and `constants.inc` are never assembled on their own, because they contain only `DEF` definitions, no instructions. A `DEF` such as `DEF rDMA EQU $FF46` binds a name to a constant that exists only at assembly time; by the time the object file is written, every `rDMA` has become the literal `$FF46` and the name is gone.

`rgbasm` is also where `SECTION` directives take effect. A section is a named chunk of code or data with a memory region. Most of kGB uses floating sections like `SECTION "Math", ROM0` that the linker may place anywhere in bank 0. A few must sit at a fixed address: the cartridge header uses `SECTION "Header", ROM0[$0100]` because the CPU always begins executing at `$0100`, and `main.asm` pins `SECTION "Main", ROM0[$0150]` just past it.

## rgblink: objects into one image

`rgblink` takes every object file and stitches them into a single ROM image. This is where the cross-module references get resolved: when `main.asm` calls `Verify_Password`, the linker knows where `password.asm` ended up and fills in the real address. kGB links like this:

```bash
rgblink -o kgb.gb -n kgb.sym $OBJS
```

`-o kgb.gb` names the output image. `-n kgb.sym` asks the linker to also write a symbol map, a plain-text listing of every label and the address it landed at. That file is invaluable: it is how you find a routine in the finished ROM, and the whole hacking course leans on it. Because kGB is a 32 KiB ROM-only cartridge (MBC0) with a single bank, bank 0, the rule is simple and worth memorising: on bank 0 the file offset equals the address. A symbol listed at `00:0150` is at byte `0x150` of the file.

The module order in `build.sh` has no effect on the linker's correctness, because it resolves references after the fact. We keep a deliberate order anyway because it documents the engine's layering:

```bash
MODS="header oam_dma input rng math levels state player enemy bullet game password demo hud video oam tiles main"
```

## rgbfix: making it a real cartridge

The image `rgblink` produces is complete code but not yet a valid cartridge. Real Game Boy hardware checks a header near the start of every ROM: it contains the Nintendo logo bitmap and two checksums, and the boot ROM refuses to run a cartridge whose header is wrong. `rgbfix` writes those in:

```bash
rgbfix -v -p 0xFF kgb.gb
```

`-v` validates and fills in the header: it stamps the Nintendo logo and computes the header checksum stored at `$014D`. `-p 0xFF` pads the file up to its natural size with `0xFF` bytes. That padding is why the output is always exactly 32768 bytes, a full 32 KiB. This step matters beyond the first build: PyBoy and real hardware both reject a bad header checksum, so any time you patch a byte in the ROM by hand you must re-run `rgbfix -v` to repair the checksum, or the ROM will no longer boot.

The three tools form a clean chain: `rgbasm` turns each module into object code, `rgblink` resolves names and glues the modules into one image with a symbol map, and `rgbfix` turns that image into a cartridge the hardware will accept. One `./build.sh` runs all three.

## Try it

Run the build and then interrogate the symbol map the linker wrote:

```bash
./build.sh
grep -E ' Start$| Main_Loop$' kgb.sym
```

The build prints its one line of output:

```bash
built kgb.gb: 32768 bytes
```

and the `grep` reports where the linker placed two key routines:

```bash
00:0150 Start
00:0186 Main_Loop
```

`Start` sits at `00:0150`, exactly where `main.asm`'s fixed `SECTION "Main", ROM0[$0150]` demanded, just past the header that ends at `$0150`. `Main_Loop` follows at `00:0186`, placed automatically by the linker right after `Start`. Because this is bank 0, those are also file offsets: `xxd -s 0x150 -l 4 kgb.gb` would show you the first bytes of `Start` itself. That single symbol map is the bridge between the source you wrote and the bytes in the cartridge.

---
[<- Previous](preamble-05-sm83-assembly-basics.md) | [Home](README.md) | [Next ->](preamble-07-tiles-sprites-and-palettes.md)
