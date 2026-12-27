# Appendix 7 - The Code Style

This appendix is the full style guide every kGB source file follows, so your code reads like the rest of the engine.

kGB holds to one strict style from the first file to the last. The point is not ceremony: a uniform layout means any routine can be read the same way, every symbol's kind is obvious from its name, and the Doxygen-style headers document the contract of each routine right where it lives. Match this style and your additions will be indistinguishable from the book's.

## The file header

Every `.asm` and `.inc` file opens with the same comment block: the file name, a description, the author, and creation and update dates. Here is `hardware.inc`'s header verbatim:

```asm
;
; FILE: hardware.inc
;
; DESCRIPTION:
; Game Boy hardware register addresses and bit values used by kGB. Only the
; registers the game touches are defined here.
;
; AUTHOR: Kevin Thomas
; CREATION DATE: December 27, 2026
; UPDATE DATE: December 27, 2026
;
```

The fields are fixed and in this order: `FILE:`, `DESCRIPTION:`, `AUTHOR:`, `CREATION DATE:`, `UPDATE DATE:`. The description is one or two plain sentences saying what the file is for.

## Includes and sections

After the header come the includes, then one `SECTION`. Code files include the two headers they need and open a ROM0 section named for the module:

```asm
INCLUDE "hardware.inc"
INCLUDE "constants.inc"

SECTION "RNG", ROM0                                   ; code section
```

The section name matches the module (`"RNG"`, `"Input"`, `"Video"`). Most sections are plain `ROM0` and let the linker place them; only the header and interrupt vectors pin a fixed address with `ROM0[$0100]` and `ROM0[$0040]`.

## The routine header

Every routine is preceded by a Doxygen-style block with `@brief`, `@details`, `@param` and `@retval`. Here is `Next_RNG` from `rng.asm`, verbatim:

```asm
;
; @brief   Advances the RNG and returns the next 8-bit value.
;
; @details Advances a 16-bit Galois LFSR (maximal-length tap polynomial
;          0xB400) by eight bits and returns the new low byte in a. The state
;          has period 65535, so the enemies wander without repeating.
;
; @param   None
; @retval  a   the next pseudo-random byte
;
Next_RNG::
```

`@brief` is one line. `@details` explains the how and the why, wrapped and aligned under the tag. `@param` lists inputs (or `None`), and `@retval` lists outputs, naming the register and what it carries. A routine that returns a condition documents it, as `Check_Password` does: `@retval  cf  set when the password is valid`.

## Labels

Exported routines end in a double colon; everything inside is a dotted local label named after the routine and the step it performs:

```asm
Next_RNG::
.Next_RNG_Load_State:
.Next_RNG_Advance:
.Next_RNG_Step:
.Next_RNG_No_Tap:
.Next_RNG_Store_State:
.Next_RNG_Return:
```

The pattern is `.RoutineName_Phase`. It makes a jump target self-documenting -- `jr nz, .Next_RNG_Step` reads as plain English -- and keeps local labels from colliding across files. The final label of a routine is almost always `.RoutineName_Return`, sitting on the `ret`.

## Naming prefixes

Names carry their kind in a one-letter prefix:

| Prefix | Kind | Example |
|--------|------|---------|
| `w` | WRAM variable | `wPlayerX`, `wRNG`, `wResult` |
| `h` | HRAM symbol | `hOAMDMA` |
| `r` | hardware register | `rLCDC`, `rP1`, `rBGP` |
| (UPPER) | constant via `DEF ... EQU` | `RNG_SEED`, `PADF_RIGHT`, `HIT_RANGE` |
| (Mixed_Case) | routine or label | `Make_Password`, `Update_Player` |

Constants are always uppercase with underscores. Routines and labels are mixed case with underscores. Variables, registers and HRAM use their lowercase prefix.

## Formatting

Instructions are lowercase. Each instruction is indented two spaces, the mnemonic is padded so operands line up in a column, and a trailing comment is aligned far to the right:

```asm
  ld   a, [wRNG + 0]                                  ; load the RNG state low byte
  ld   l, a                                           ; place the low byte into l
  ld   a, [wRNG + 1]                                  ; load the RNG state high byte
  ld   h, a                                           ; place the high byte into h
```

Every line gets a comment that says what it does in plain words, not a restatement of the opcode. Magic numbers are avoided: positions, keys, ranges and counts come from named constants in `constants.inc` (`PLAYER_XMAX`, `PW_KEY0`, `ENEMY_COUNT`), so a value has exactly one authoritative definition. The one place raw numbers appear is where they are inherently the hardware's, such as `cp a, 144` for the first VBlank line.

## Try it

Check that the style is uniform across the tree. From the repo root:

```bash
grep -L "FILE:" src/*.asm src/*.inc    # should list nothing: every file has the header
grep -c "@brief" src/rng.asm           # counts the documented routines in rng.asm
```

The first command prints no filenames, proving every source file carries the header block. The second confirms each routine in a module has its own `@brief`.

---
[<- Previous](appendix-6-debugging-with-mgba.md) | [Home](README.md) | [Next ->](appendix-8-troubleshooting.md)
