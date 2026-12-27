# Preamble 0 - Setup

By the end of this preamble you will have installed RGBDS, PyBoy and mGBA and used them to build and run the finished kGB, so your tools work before you write a line of your own.

We are going to build a complete Game Boy game from nothing but text files. Before the first line of that game makes sense, you need three tools on your machine and the confidence that they work together. The fastest way to earn that confidence is to build and run the finished kGB once, end to end. If the golden ROM assembles and the checks pass on your machine, every chapter after this one is just you reproducing that result one file at a time.

## The three tools

kGB uses a tiny, well-worn toolchain. Each tool does exactly one job:

- **RGBDS** is the assembler. It turns `.asm` text into a real Game Boy cartridge. We use `rgbasm` (assemble one file), `rgblink` (stitch the pieces into a ROM) and `rgbfix` (stamp the Nintendo logo and checksums). kGB is built and verified against RGBDS v1.0.4 or newer.
- **PyBoy** is a Game Boy emulator with a Python API. We run it headless (no window) to boot the ROM and read memory, which is how we check that the game actually does what we claim. This is the automated test harness behind every "Try it" in the book.
- **mGBA** is an interactive debugger-grade emulator. We use mGBA 0.10.5, which exposes a GDB stub with the `-g` flag so you can halt the CPU, step one instruction at a time, and inspect registers and memory by hand.

On macOS, Homebrew installs the two native tools:

```bash
brew install rgbds
brew install mgba
```

PyBoy is a Python package, so it comes from pip:

```bash
pip install pyboy
```

Confirm the assembler is present and new enough:

```bash
rgbasm --version
```

You want to see `rgbasm v1.0.4` or a higher number. If the command is not found, RGBDS did not install onto your `PATH`; fix that before going further, because nothing else in the book will work without it.

## Building the finished ROM

The whole build lives in one short shell script, `build.sh`, in the project root. It assembles every module in a fixed order, links them, and runs `rgbfix` to finish the cartridge. You do not need to read it line by line yet (Chapter 1 does exactly that); for now, just run it:

```bash
./build.sh
```

It prints one line:

```bash
built kgb.gb: 32768 bytes
```

That number is not an accident. kGB is a 32 KiB ROM-only cartridge, so the finished file is exactly 32768 bytes every single time. `rgbfix -v -p 0xFF` pads the ROM out to that size and writes the Nintendo logo plus the header checksum into address `$014D`. A real Game Boy, and PyBoy, will reject a cartridge whose header checksum is wrong, which is why you re-run `rgbfix` after any change to the bytes.

## Running the checks

Building proves the ROM assembles. Running it proves the ROM behaves. The test harness in `test/check.py` boots `kgb.gb` in PyBoy with no window, ticks past the boot logo, and asserts the golden values this book relies on: the LCD control register settles to `$93`, the player starts at X 80 and Y 72 with 100 health on level 1, the password self-test reports `1`, and the demo self-check digest comes out to `$6A`.

## Try it

Build the ROM and run the full check harness:

```bash
./build.sh && python3 test/check.py
```

Every line should read `PASS`, and the last line should be:

```bash
All checks passed.
```

If you see that, all three tools are installed and talking to each other, and the finished game runs correctly on your machine. You are ready to start building your own copy, one file at a time. If a check reports `FAIL` instead, the problem is your toolchain or your copy of the source, not the game logic, because this is the verified golden ROM; fix the environment here, while the surface area is tiny, rather than later.

---
[Home](README.md) | [Next -&gt;](preamble-01-what-is-the-game-boy.md)
