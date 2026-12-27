# Appendix 4 - The Game Boy Memory Map

This appendix lays out the whole Game Boy address space in one table and shows exactly where kGB lives in it.

The SM83 has a single 16-bit address bus: 65536 addresses, `$0000` to `$FFFF`, shared by ROM, RAM, video memory and the hardware registers. There is no separate I/O space; everything is memory. Learning this map is learning where every byte of kGB can be found.

## The full address space

| Range | Size | Region | In kGB |
|-------|------|--------|--------|
| `$0000`-`$3FFF` | 16 KiB | ROM bank 0 (fixed) | game code and data |
| `$4000`-`$7FFF` | 16 KiB | ROM bank 1+ (switchable) | fixed: kGB is 32 KiB ROM-only (MBC0) |
| `$8000`-`$9FFF` | 8 KiB | VRAM (tiles and maps) | tiles at `$8000`, BG map at `$9800` |
| `$A000`-`$BFFF` | 8 KiB | external cartridge RAM | none (no RAM, no battery) |
| `$C000`-`$DFFF` | 8 KiB | work RAM (WRAM) | all game state (`$C000`-`$C0BA`) |
| `$E000`-`$FDFF` | 7.5 KiB | echo of `$C000`-`$DDFF` | unused |
| `$FE00`-`$FE9F` | 160 B | OAM (sprite attributes) | DMA'd from `wShadowOAM` each frame |
| `$FEA0`-`$FEFF` | 96 B | unusable | unused |
| `$FF00`-`$FF7F` | 128 B | I/O registers | joypad, LCD, DMA, palettes (see Appendix 2) |
| `$FF80`-`$FFFE` | 127 B | high RAM (HRAM) | OAM DMA routine at `$FF80`, stack top at `$FFFE` |
| `$FFFF` | 1 B | interrupt enable (`rIE`) | VBlank enabled (`$01`) |

Because kGB is a 32 KiB ROM-only cartridge with no memory bank controller, the entire `$0000`-`$7FFF` range is one fixed block of game ROM -- there is nothing to switch. That is why the hacking course can say "file offset equals address": a symbol at `00:0466` sits at byte `0x466` of `kgb.gb`.

## ROM0 -- the fixed landmarks

A few addresses in bank 0 are fixed by the hardware or by kGB's own header:

| Address | What lives there |
|---------|------------------|
| `$0040` | VBlank interrupt vector -- `jp VBlank_Handler` |
| `$0100` | entry point -- `nop` then `jp Start` |
| `$0104`-`$014F` | cartridge header (logo, title, checksums; filled by rgbfix) |
| `$0150` | first byte after the header -- where normal code begins |

The CPU starts executing at `$0100` after the boot ROM hands off. kGB places a `SECTION` at `$0100` with the required `nop` / `jp Start`, reserves the header with `ds $0150 - @, $00`, and puts the VBlank vector at `$0040`.

Key routine addresses from `kgb.sym` (offset equals address on bank 0):

| Address | Symbol |
|---------|--------|
| `0618` | `Next_RNG` |
| `0043` | `Make_Password` |
| `0065` | `Check_Password` |
| `0097` | `Verify_Password` |
| `0150` | `Start` |
| `0186` | `Main_Loop` |
| `02fe` | `Fire_Bullet` |
| `0438` | `Run_Demo` |
| `0466` | `Compute_Result` |
| `0535` | `Update_Player` |
| `0026` | `LEVELS` |
| `0639` | `Wait_VBlank` |
| `065e` | `VBlank_Handler` |
| `0685` | `Boxes_Overlap` |

## VRAM -- what the screen reads

kGB loads its tile graphics to `$8000` and draws the HUD into the background map at `$9800`. Game tiles are 0-3 (blank, player, enemy, bullet); the font occupies tiles 16-29 ('0'-'9' at 16-25, 'L' at 26, 'S' at 27, 'H' at 28, blank at 29). The first background row at `$9800` holds the HUD string.

## WRAM -- all game state

Every mutable byte in kGB lives in a compact block of work RAM, defined in `constants.inc`:

| Address | Symbol | Bytes | Holds |
|---------|--------|-------|-------|
| `$C000` | `wShadowOAM` | 160 | shadow OAM, DMA'd to `$FE00` each VBlank |
| `$C0A0` | `wInput` | 1 | current buttons (active-high) |
| `$C0A1` | `wPrevInput` | 1 | previous frame buttons (edge detection) |
| `$C0A2` | `wPlayerX` | 1 | player X (8..152) |
| `$C0A3` | `wPlayerY` | 1 | player Y (8..128) |
| `$C0A4` | `wPlayerDir` | 1 | facing: 0 down 1 up 2 left 3 right |
| `$C0A5` | `wRNG` | 2 | 16-bit LFSR state (seed `$ACE1`) |
| `$C0A7` | `wHealth` | 1 | player health (starts 100) |
| `$C0A8` | `wScore` | 1 | enemies defeated |
| `$C0A9` | `wLevel` | 1 | current level (1..3) |
| `$C0AA` | `wEnemyX` | 2 | enemy X, one byte per enemy |
| `$C0AC` | `wEnemyY` | 2 | enemy Y |
| `$C0AE` | `wEnemyAlive` | 2 | 1 alive, 0 dead |
| `$C0B0` | `wBulletX` | 1 | bullet X |
| `$C0B1` | `wBulletY` | 1 | bullet Y |
| `$C0B2` | `wBulletDir` | 1 | bullet direction |
| `$C0B3` | `wBulletActive` | 1 | 1 in flight |
| `$C0B4` | `wResult` | 1 | demo self-check digest |
| `$C0B5` | `wMode` | 1 | 0 playing, 1 won, 2 lost |
| `$C0B6` | `wPassword` | 4 | P0 P1 P2 P3 |
| `$C0BA` | `wSelfTest` | 1 | password round-trip result (1 pass) |

## HRAM -- the fast corner

High RAM is 127 bytes directly under `rIE`. It is special because the CPU can read and write it even while the OAM DMA has the main bus busy, so kGB copies its DMA routine into HRAM at `$FF80` (`hOAMDMA`) and calls it there every frame. The stack pointer is set to `$FFFE`, the top of HRAM, so the stack grows downward through this region: `ld sp, $FFFE`.

## Try it

Read one byte from each major region and watch them differ. Save as `/tmp/map.py`, run with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
print("ROM  $0100 =", hex(pb.memory[0x0100]))   # 0x00: the entry nop
print("VRAM $9800 =", pb.memory[0x9800])         # 26: the HUD 'L' tile
print("WRAM $C0A9 =", pb.memory[0xC0A9])         # 1:  wLevel
print("WRAM $C0A7 =", pb.memory[0xC0A7])         # 100: wHealth
pb.stop(save=False)
```

`$0100` reads `0x00` (the required `nop`), `$9800` reads 26 (the 'L' tile), `wLevel` reads 1 and `wHealth` reads 100 -- one byte from ROM, VRAM and WRAM, each exactly where the map says it is.

---
[<- Previous](appendix-3-the-rgbds-toolchain-reference.md) | [Home](README.md) | [Next ->](appendix-5-testing-with-pyboy.md)
