# Appendix 1 - SM83 Instruction Reference

This appendix lists every SM83 instruction kGB actually uses, with the flags it touches and how long it takes.

The Game Boy's CPU is a Sharp SM83: an 8-bit core with a Z80-flavored instruction set but its own quirks. kGB never reaches for an exotic opcode; the whole 32 KiB game is built from the small, well-worn subset below. If you learn these, you can read every routine in the source.

## The registers it works on

The SM83 has seven 8-bit registers -- `A`, `B`, `C`, `D`, `E`, `H`, `L` -- plus a flags register `F`. They pair up into 16-bit registers for addresses and counters: `BC`, `DE`, `HL`, and the stack pointer `SP`. `A` is the accumulator: nearly all arithmetic flows through it. `HL` is the main address register; kGB walks tables with `ld a, [hl+]` and indexes rows with `add hl, bc`.

## The flags

`F` holds four flags in its high nibble. Every conditional branch in kGB reads one of them.

| Flag | Bit | Name | Meaning |
|------|-----|------|---------|
| `Z` | 7 | Zero | set when the last result was zero |
| `N` | 6 | Subtract | set when the last op was a subtraction (for `daa`) |
| `H` | 5 | Half-carry | carry out of bit 3 (for BCD) |
| `C` | 4 | Carry | carry/borrow out of bit 7, or the bit shifted out |

In the tables below the flag columns use: `-` unchanged, `0` always cleared, `1` always set, `+` set according to the result.

## Timing

Timing is given in machine cycles (m-cycles). One m-cycle is four clock cycles. The DMG clock runs at 4.194304 MHz, so one m-cycle is about 0.954 microseconds. A branch that can be taken or not shows both costs as `taken/not-taken`.

## 8-bit loads

Loads never touch the flags. `ldh` is the one-byte form that reaches the `$FFxx` page (the I/O and HRAM range); kGB uses it for every hardware register and for the HRAM DMA routine.

| Instruction | Flags Z N H C | m-cycles | kGB example |
|-------------|---------------|----------|-------------|
| `ld r, r'` | `- - - -` | 1 | `ld h, a` (rng.asm) |
| `ld r, n` | `- - - -` | 2 | `ld b, 8` (rng.asm) |
| `ld r, [hl]` | `- - - -` | 2 | `ld a, [hl]` |
| `ld [hl], r` | `- - - -` | 2 | `ld [hl], a` |
| `ld a, [hl+]` | `- - - -` | 2 | `ld a, [hl+]` (oam_dma.asm) |
| `ld [hl+], a` | `- - - -` | 2 | `ld [hl+], a` (video.asm) |
| `ld a, [de]` / `ld [de], a` | `- - - -` | 2 | `ld [de], a` (tiles.asm) |
| `ld [nn], a` / `ld a, [nn]` | `- - - -` | 4 | `ld [wRNG + 0], a` (rng.asm) |
| `ldh [c], a` | `- - - -` | 2 | `ldh [c], a` (oam_dma.asm) |
| `ldh [n], a` / `ldh a, [n]` | `- - - -` | 3 | `ldh [rLCDC], a` (video.asm) |

## 16-bit loads and the stack

| Instruction | Flags Z N H C | m-cycles | kGB example |
|-------------|---------------|----------|-------------|
| `ld rr, nn` | `- - - -` | 3 | `ld bc, 1024` (video.asm) |
| `ld sp, nn` | `- - - -` | 3 | `ld sp, $FFFE` (main.asm) |
| `push rr` | `- - - -` | 4 | `push de` (demo.asm) |
| `pop rr` | `- - - -` | 3 | `pop de` (demo.asm) |

`push af` and `pop af` save and restore the flags with `A`; the VBlank handler uses exactly that pair (`push af` ... `pop af`) so it never corrupts the interrupted code. `pop af` is the one pop that reloads the flag register from the stack.

## 8-bit arithmetic and logic

These run through `A`. `add`, `sub` and `cp` set all four flags; the logic ops force `H` and `C` to fixed values. `cp` is a subtract that throws the result away and keeps only the flags, which is why kGB compares with `cp a, n` and then branches on `C` or `Z`.

| Instruction | Flags Z N H C | m-cycles | kGB example |
|-------------|---------------|----------|-------------|
| `add a, r` | `+ 0 + +` | 1 | `add a, c` (demo.asm) |
| `add a, n` | `+ 0 + +` | 2 | `add a, BULLET_SPEED` (bullet.asm) |
| `sub a, r` | `+ 1 + +` | 1 | `sub a, d` (math.asm) |
| `sub a, n` | `+ 1 + +` | 2 | `sub a, 100` (hud.asm) |
| `and a, r` / `and n` | `+ 0 1 0` | 1 / 2 | `and $0F` (input.asm) |
| `or a, r` / `or n` | `+ 0 0 0` | 1 / 2 | `or a, c` (video.asm) |
| `xor a, r` / `xor n` | `+ 0 0 0` | 1 / 2 | `xor a, a` and `xor a, $B4` (rng.asm) |
| `cp a, r` / `cp a, n` | `+ 1 + +` | 1 / 2 | `cp a, 144` (video.asm) |
| `inc r` | `+ 0 + -` | 1 | `inc a` (bullet.asm) |
| `dec r` | `+ 1 + -` | 1 | `dec b` (oam_dma.asm) |
| `cpl` | `- 1 1 -` | 1 | `cpl` (input.asm, math.asm) |
| `scf` | `- 0 0 1` | 1 | `scf` (math.asm, password.asm) |

Two idioms are worth naming. `xor a, a` clears `A` to zero in one byte and also sets `Z` -- kGB uses it everywhere a zero is needed. `and a, a` (also written against a register) does not change `A` at all; it is used purely to set `Z` and clear `C` so the next branch can test whether `A` is zero. `cpl` flips every bit, which the joypad reader uses to turn active-low lines into active-high bits and the collision math uses to negate a value in two's complement.

## 16-bit arithmetic

| Instruction | Flags Z N H C | m-cycles | kGB example |
|-------------|---------------|----------|-------------|
| `add hl, rr` | `- 0 + +` | 2 | `add hl, de` (levels.asm), `add hl, bc` (enemy.asm) |
| `inc rr` | `- - - -` | 2 | `inc de` (tiles.asm) |
| `dec rr` | `- - - -` | 2 | `dec bc` (video.asm) |

`add hl, rr` leaves `Z` alone, which is why kGB cannot test a 16-bit result for zero directly. `dec bc` likewise sets no flags, so the loop in `Clear_BG` reads the counter back with `ld a, b` / `or a, c` to decide when `BC` has reached zero.

## Rotates, shifts and bit tests

These are the `CB`-prefixed instructions (two bytes, two m-cycles on a register). kGB uses only four of them.

| Instruction | Flags Z N H C | m-cycles | kGB example |
|-------------|---------------|----------|-------------|
| `srl r` | `+ 0 0 +` | 2 | `srl h` (rng.asm) |
| `rr r` | `+ 0 0 +` | 2 | `rr l` (rng.asm) |
| `swap r` | `+ 0 0 0` | 2 | `swap a` (input.asm) |
| `bit n, r` | `+ 0 1 -` | 2 | `bit 4, b` (player.asm) |

`srl r` shifts right and drops bit 0 into `C` (a zero enters at the top). `rr r` rotates right through carry: the old `C` enters at bit 7 and bit 0 leaves into `C`. Chaining `srl h` then `rr l` shifts the whole 16-bit RNG state right one place, which is the heart of the Galois LFSR. `swap r` exchanges the two nibbles; the joypad reader uses it to lift the d-pad bits into the high nibble. `bit n, r` sets `Z` to the complement of the tested bit and never changes `C`, so you can test a button with `bit 4, b` and branch on `Z` without disturbing anything else.

## Control flow

None of these touch the flags; they read them. The conditions kGB branches on are `z`, `nz`, `c` and `nc`.

| Instruction | m-cycles | kGB example |
|-------------|----------|-------------|
| `jp nn` | 4 | `jp Start` (header.asm) |
| `jr e` | 3 | `jr .Loop` |
| `jr cc, e` | 3 / 2 | `jr nz, .Next_RNG_Step` (rng.asm) |
| `call nn` | 6 | `call Run_Demo` (main.asm) |
| `ret` | 4 | `ret` |
| `ret cc` | 5 / 2 | `ret z` (bullet.asm), `ret nz`, `ret nc` |
| `reti` | 4 | `reti` (video.asm) |

`jr` takes a signed one-byte displacement, so it is shorter and faster than `jp` but can only reach +127 / -128 bytes; kGB uses `jr` for every local loop and `jp` only for the two fixed vectors (`jp Start` from `$0100`, `jp VBlank_Handler` from `$0040`). `call` pushes the return address and jumps; `ret` pops it back. `ret cc` is the early-out kGB leans on constantly, as in `ret z` when there is no bullet to move. `reti` returns from the VBlank interrupt and re-enables interrupts in one step.

## CPU control

| Instruction | m-cycles | kGB example |
|-------------|----------|-------------|
| `nop` | 1 | `nop` (header.asm, before `jp Start`) |
| `di` | 1 | `di` (main.asm, at boot) |
| `ei` | 1 | `ei` (main.asm, before the main loop) |
| `halt` | 1 | `halt` (main.asm, waits for VBlank) |

`di` clears the interrupt master enable so setup code runs undisturbed; `ei` turns interrupts back on once the handler and `rIE` are ready. `halt` stops the CPU until an interrupt fires, which is how the main loop sleeps for exactly one frame: it `halt`s, the VBlank interrupt wakes it, and the loop runs once per frame. The lone `nop` at `$0100` is the required padding before the entry jump.

## Try it

Disassemble the built ROM and confirm the instruction set is exactly this small. From the repo root:

```bash
rgbasm -i src/ -o /tmp/rng.o src/rng.asm   # assembles cleanly, no errors
```

Then open `src/rng.asm` and trace `Next_RNG` by hand: `srl h`, `rr l`, a `jr nc` over the tap, `xor a, $B4`. Those four lines are the entire LFSR. Every other routine in kGB is built from the same handful of opcodes tabulated above.

---
[<- Previous](chapter-21-main-asm-and-the-complete-game.md) | [Home](README.md) | [Next ->](appendix-2-hardware-register-reference.md)
