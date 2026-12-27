![image](kGB-Development.png)

<br>

## FREE Reverse Engineering Self-Study Course [HERE](https://github.com/mytechnotalent/kGB-Hacking)

<br>

# kGB Development

A FREE comprehensive step-by-step course on building kGB: a complete Game Boy action game written entirely in Sharp SM83 assembly with the RGBDS toolchain, from an empty folder to a finished, bootable cartridge. You will write the cartridge header, the joypad reader, a random-number generator, collision math, enemy AI, a bullet system, three levels, a password-and-checksum save system, an on-screen HUD with a hand-built font, and a deterministic self-check that proves the whole game runs the same way every time.

<br>

# FREE Book [Read Online](CHAPTERS/README.md)

<br>

# Required Skills

Students need only curiosity and patience. Everything else is taught from the ground up:

- **Command Line Interface (CLI):** navigating directories and running a build script and Python.

  - Training Link [HERE](https://www.freecodecamp.org/news/command-line-commands-cli-tutorial)

- **Binary and Hexadecimal:** bits, bytes and twos complement. Covered in Preamble 2.

- **SM83 Assembly:** the Game Boy's instruction set. Covered in the preambles and used throughout.

<br>

# Development Environment Setup

Everything installs natively. No VM is required.

### macOS

```
brew install rgbds mgba
python3 -m pip install pyboy
```

### Linux

Install **RGBDS** (<https://rgbds.gbdev.io>), **mGBA** (<https://mgba.io>) and PyBoy:

```
python3 -m pip install pyboy
```

### Windows

Install RGBDS and mGBA from their release pages, and PyBoy with `pip install pyboy`. The build script runs under Git Bash or WSL.

Full setup instructions: [Preamble 0 - Setup](CHAPTERS/preamble-00-setup.md).

<br>

# Datasheets & References

This repository builds everything from first principles. The reference appendices collect what you need:

- **SM83 instruction set** (see CHAPTERS/appendix-1-sm83-instruction-reference.md)

- **Game Boy hardware registers** (see CHAPTERS/appendix-2-hardware-register-reference.md)

- **The Game Boy memory map** (see CHAPTERS/appendix-4-the-game-boy-memory-map.md)

- **Pan Docs**, the community hardware reference (<https://gbdev.io/pandocs/>)

The book's reference appendices live in [CHAPTERS/](CHAPTERS/README.md).

<br>

# Syllabus

## Preambles - Game Boy Foundations

### Preamble 0 - Setup
install RGBDS, PyBoy and mGBA, then build and run the finished kGB so your tools work before you write a line.

-> Click [HERE](CHAPTERS/preamble-00-setup.md) to read the preamble.

### Preamble 1 - What Is the Game Boy?
the DMG hardware at a glance: the SM83 CPU, the PPU, the memory map and the cartridge.

-> Click [HERE](CHAPTERS/preamble-01-what-is-the-game-boy.md) to read the preamble.

### Preamble 2 - Binary and Hexadecimal
bits, bytes, nibbles, hex and twos complement -- the number systems every byte in this book uses.

-> Click [HERE](CHAPTERS/preamble-02-binary-and-hexadecimal.md) to read the preamble.

### Preamble 3 - The Sharp SM83 CPU
the registers, the flags, and how the Game Boy CPU differs from a Z80 and from an 8080.

-> Click [HERE](CHAPTERS/preamble-03-the-sharp-sm83-cpu.md) to read the preamble.

### Preamble 4 - The Memory Map
ROM, VRAM, WRAM, OAM, HRAM and the I/O registers, and what lives where.

-> Click [HERE](CHAPTERS/preamble-04-the-memory-map.md) to read the preamble.

### Preamble 5 - SM83 Assembly Basics
loads, arithmetic, the stack, jumps and calls -- enough assembly to read every routine in kGB.

-> Click [HERE](CHAPTERS/preamble-05-sm83-assembly-basics.md) to read the preamble.

### Preamble 6 - The RGBDS Toolchain
how rgbasm, rgblink and rgbfix turn .asm files into a bootable cartridge.

-> Click [HERE](CHAPTERS/preamble-06-the-rgbds-toolchain.md) to read the preamble.

### Preamble 7 - Tiles, Sprites and Palettes
how the Game Boy draws: 2bpp tiles, the background map, OAM sprites and the palettes.

-> Click [HERE](CHAPTERS/preamble-07-tiles-sprites-and-palettes.md) to read the preamble.

### Preamble 8 - Interrupts and the Game Loop
VBlank, the halt instruction, OAM DMA and the shape of a frame.

-> Click [HERE](CHAPTERS/preamble-08-interrupts-and-the-game-loop.md) to read the preamble.

### Preamble 9 - The Code Style
the strict file-header, Doxygen and naming style every kGB source file follows.

-> Click [HERE](CHAPTERS/preamble-09-the-code-style.md) to read the preamble.

## Chapters - Building kGB

### Chapter 1 - The Project Skeleton
lay out src/, the include files and build.sh, and assemble an empty ROM that boots.

-> Click [HERE](CHAPTERS/chapter-01-the-project-skeleton.md) to read the chapter.

### Chapter 2 - hardware.inc
name every hardware register and bit the engine touches.

-> Click [HERE](CHAPTERS/chapter-02-hardware-inc.md) to read the chapter.

### Chapter 3 - constants.inc
the WRAM map and the game constants in one authoritative include.

-> Click [HERE](CHAPTERS/chapter-03-constants-inc.md) to read the chapter.

### Chapter 4 - The Cartridge Header
header.asm: the entry point at $0100, the header space and the VBlank vector.

-> Click [HERE](CHAPTERS/chapter-04-the-cartridge-header.md) to read the chapter.

### Chapter 5 - OAM DMA
oam_dma.asm: copy the sprite DMA routine into HRAM so it can run during transfer.

-> Click [HERE](CHAPTERS/chapter-05-oam-dma.md) to read the chapter.

### Chapter 6 - Reading the Joypad
input.asm: strobe the P1 register and build an active-high button byte.

-> Click [HERE](CHAPTERS/chapter-06-reading-the-joypad.md) to read the chapter.

### Chapter 7 - Random Numbers
rng.asm: a 16-bit xorshift that gives the enemies their wander.

-> Click [HERE](CHAPTERS/chapter-07-random-numbers.md) to read the chapter.

### Chapter 8 - Collision Math
math.asm: an axis-aligned box overlap test with no multiply and no negate.

-> Click [HERE](CHAPTERS/chapter-08-collision-math.md) to read the chapter.

### Chapter 9 - The Level Table
levels.asm: a data table of enemy spawns and the code that loads a level.

-> Click [HERE](CHAPTERS/chapter-09-the-level-table.md) to read the chapter.

### Chapter 10 - Game State
state.asm: initialise health, score, level, the RNG, the player and the first level.

-> Click [HERE](CHAPTERS/chapter-10-game-state.md) to read the chapter.

### Chapter 11 - The Player
player.asm: clamped one-pixel-per-frame movement and the facing direction.

-> Click [HERE](CHAPTERS/chapter-11-the-player.md) to read the chapter.

### Chapter 12 - Enemies
enemy.asm: a random walk, boundary clamping and contact damage.

-> Click [HERE](CHAPTERS/chapter-12-enemies.md) to read the chapter.

### Chapter 13 - Bullets
bullet.asm: edge-triggered firing, travel, off-screen cull and enemy hits.

-> Click [HERE](CHAPTERS/chapter-13-bullets.md) to read the chapter.

### Chapter 14 - Win and Lose
game.asm: level progression when the room is clear, and the win and lose modes.

-> Click [HERE](CHAPTERS/chapter-14-win-and-lose.md) to read the chapter.

### Chapter 15 - The Password System
password.asm: an XOR-and-checksum password, its decoder and a round-trip self-test.

-> Click [HERE](CHAPTERS/chapter-15-the-password-system.md) to read the chapter.

### Chapter 16 - The Demo Self-Check
demo.asm: a scripted run of the real game loop folded into a deterministic digest.

-> Click [HERE](CHAPTERS/chapter-16-the-demo-self-check.md) to read the chapter.

### Chapter 17 - The HUD and Font
hud.asm: a small font and a decimal printer that draw level, score and health.

-> Click [HERE](CHAPTERS/chapter-17-the-hud-and-font.md) to read the chapter.

### Chapter 18 - Video
video.asm: turning the LCD on and off, the palettes, clearing the background and the VBlank handler.

-> Click [HERE](CHAPTERS/chapter-18-video.md) to read the chapter.

### Chapter 19 - Sprites
oam.asm: build the shadow-OAM entries for the player, the enemies and the bullet.

-> Click [HERE](CHAPTERS/chapter-19-sprites.md) to read the chapter.

### Chapter 20 - Tiles
tiles.asm: the 2bpp tile graphics and loading them into VRAM.

-> Click [HERE](CHAPTERS/chapter-20-tiles.md) to read the chapter.

### Chapter 21 - main.asm and the Complete Game
wire every module together into Start and the main loop, and ship the finished ROM.

-> Click [HERE](CHAPTERS/chapter-21-main-asm-and-the-complete-game.md) to read the chapter.

## Appendices

### Appendix 1 - SM83 Instruction Reference
every SM83 instruction kGB uses, with its flags and timing.

-> Click [HERE](CHAPTERS/appendix-1-sm83-instruction-reference.md) to read the appendix.

### Appendix 2 - Hardware Register Reference
the I/O registers kGB touches, bit by bit.

-> Click [HERE](CHAPTERS/appendix-2-hardware-register-reference.md) to read the appendix.

### Appendix 3 - The RGBDS Toolchain Reference
rgbasm, rgblink and rgbfix options used in this book.

-> Click [HERE](CHAPTERS/appendix-3-the-rgbds-toolchain-reference.md) to read the appendix.

### Appendix 4 - The Game Boy Memory Map
the full address space in one table.

-> Click [HERE](CHAPTERS/appendix-4-the-game-boy-memory-map.md) to read the appendix.

### Appendix 5 - Testing with PyBoy
driving the ROM headless and reading memory to verify behaviour.

-> Click [HERE](CHAPTERS/appendix-5-testing-with-pyboy.md) to read the appendix.

### Appendix 6 - Debugging with mGBA
breakpoints, the memory viewer and the GDB stub.

-> Click [HERE](CHAPTERS/appendix-6-debugging-with-mgba.md) to read the appendix.

### Appendix 7 - The Code Style
the full style guide the source follows.

-> Click [HERE](CHAPTERS/appendix-7-the-code-style.md) to read the appendix.

### Appendix 8 - Troubleshooting
build and runtime problems and how to fix them.

-> Click [HERE](CHAPTERS/appendix-8-troubleshooting.md) to read the appendix.

### Appendix 9 - Glossary
the terms used throughout the book.

-> Click [HERE](CHAPTERS/appendix-9-glossary.md) to read the appendix.

### Appendix 10 - Sources
the references this book is built on.

-> Click [HERE](CHAPTERS/appendix-10-sources.md) to read the appendix.

<br>

# Credits

The kGB game and this book are by Kevin Thomas.

<br>

# License

[MIT](LICENSE)
