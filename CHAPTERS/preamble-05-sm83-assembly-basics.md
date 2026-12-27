# Preamble 5 - SM83 Assembly Basics

By the end of this preamble you will know loads, arithmetic, the stack, jumps and calls well enough to read every routine in kGB.

The Game Boy's processor is a Sharp SM83, a close relative of the Z80 and the Intel 8080. It is an 8-bit machine: it moves and does arithmetic on one byte at a time. There is no C compiler in this book, no macros hiding the machine. Every line we write turns into one instruction the CPU runs. That sounds intimidating and turns out to be freeing, because the whole instruction set you need for a complete game fits comfortably in your head. This preamble teaches it from the ground up, using real lines from kGB as the examples.

## Registers

The CPU keeps its working values in a handful of named 8-bit registers: `a`, `b`, `c`, `d`, `e`, `h` and `l`. The accumulator `a` is special: almost all arithmetic goes through it. The others are general scratch. Pairs of them join to form 16-bit registers for holding addresses: `bc`, `de` and especially `hl`, the "pointer" pair. Two more 16-bit registers never hold data: `sp` is the stack pointer and `pc` is the program counter, the address of the next instruction.

There is also the flags register, which you never name directly. It carries single-bit results of the last operation. Two flags matter constantly: the zero flag `Z` (was the result zero?) and the carry flag `C` (did an add overflow, or a subtract borrow?). kGB uses the carry flag as a yes/no return value all over the engine.

## Loads: moving bytes around

The `ld` instruction copies a byte. `ld a, 5` puts the literal 5 into `a`. Square brackets mean "the byte at this address": `ld a, [wLevel]` reads memory, and `ld [wLevel], a` writes it. Here is the opening of `Make_Password`:

```asm
  ld   a, [wLevel]                                    ; load the level
  xor  a, PW_KEY0                                     ; obfuscate with the level key
  ld   [wPassword + 0], a                             ; store password byte 0
  ld   c, a                                           ; start the running sum
```

The first line reads the level out of work RAM (`wLevel` is `$C0A9`) into `a`. The last line copies `a` into `c` without touching memory at all. Register-to-register loads like that are the cheapest thing the CPU does.

Two load forms deserve special mention. `ld a, [hl+]` reads the byte `hl` points at and then increments `hl`, perfect for walking through data. And `ldh`, the "high" load, is a shorter, faster load restricted to the `$FF00`-`$FFFF` page where the hardware registers live: `ldh [rIE], a` writes the interrupt-enable register.

## Arithmetic and logic

Arithmetic targets `a`. `add a, c` adds `c` into `a`; `sub a, d` subtracts; `inc a` and `dec a` bump a register up or down by one. The logical operations `and`, `or` and `xor` combine bit by bit. kGB leans on `xor` for its password obfuscation (`xor a, PW_KEY0` above) because exclusive-or is its own inverse: xor the same key twice and you are back where you started.

`cp` is subtract that throws away the result and keeps only the flags, so it is how you compare. After `cp a, HIT_RANGE` the zero flag says "equal" and the carry flag says "a was smaller". `Boxes_Overlap` shows the whole vocabulary at once, computing an absolute distance:

```asm
  ld   a, b                                           ; load the first box X
  sub  a, d                                           ; subtract the second box X
  jr   nc, .Boxes_Overlap_X_Test                      ; skip negation when already positive
  cpl                                                 ; complement for two's-complement negate
  inc  a                                              ; finish the negate to get the absolute value
.Boxes_Overlap_X_Test:
  cp   a, HIT_RANGE                                   ; compare the X distance with the range
```

It subtracts the two X coordinates. If that borrowed (the result went negative, carry set), it negates: `cpl` flips every bit and `inc a` adds one, which is exactly two's-complement negation, turning the difference into its absolute value. Then `cp a, HIT_RANGE` checks the distance against `HIT_RANGE`, which is 8. Two idioms hide in plain sight across the codebase: `xor a, a` is the fastest way to set `a` to zero, and `or a, a` leaves `a` unchanged but clears the carry flag, used to report "no" (`scf` sets the carry to report "yes").

## Bits and shifts

You can test and move individual bits. `bit 4, b` sets the zero flag from bit 4 of `b` without changing anything, which is how the player reads the d-pad: `bit 4, b` tests `PADF_RIGHT`. The shift and rotate instructions move bits sideways through the carry flag. The random-number generator is built from them:

```asm
  srl  h                                              ; shift the high byte right, bit 0 into carry
  rr   l                                              ; rotate the low byte right through carry
  jr   nc, .Next_RNG_No_Tap                           ; the shifted-out bit was zero, skip the tap
```

`srl h` shifts `h` right, dropping its low bit into the carry; `rr l` then rotates `l` right and pulls that carried bit into `l`'s top. Together they shift the 16-bit value `hl` right by one, and the bit that fell off the end is in carry, ready for the next decision.

## Jumps, calls and the stack

Straight-line code runs top to bottom. To branch, you jump. `jp label` jumps anywhere; `jr label` is a shorter relative jump used for nearby targets. Both take an optional condition: `jr nc, target` jumps only when the carry flag is clear, `jr z, target` only when the last result was zero. That is the whole of control flow: compare, then conditionally jump.

A `call` is a jump that remembers where it came from. It pushes the return address onto the stack, a region of memory that grows downward from the top of RAM, and `ret` pops that address back and resumes. `Start` sets up the stack with `ld sp, $FFFE` before anything else, because every `call` depends on it. You can push and pop your own values too; the VBlank handler does exactly that to protect the accumulator:

```asm
  push af                                             ; save the accumulator and flags
  call hOAMDMA                                        ; refresh OAM from the shadow page
  pop  af                                             ; restore the accumulator and flags
  reti                                                ; return from interrupt and enable interrupts
```

`push af` saves `a` and the flags onto the stack; `pop af` restores them. Each push must be matched by a pop, or `ret` will return to the wrong place. `reti` is `ret` for interrupt handlers, which we meet in Preamble 8.

That is the entire toolkit: load bytes, do arithmetic through `a`, test and shift bits, compare and jump, and call subroutines over a stack. Everything in kGB is built from these pieces.

## Try it

Build the ROM and look at the real bytes the assembler produced for `Make_Password`:

```bash
./build.sh
xxd -s 0x43 -l 9 kgb.gb
```

`Make_Password` lives at address `00:0043`, and on bank 0 the file offset equals the address. You should see:

```bash
00000043: faa9 c0ee 3bea b6c0 4f                   ....;...O
```

Decode those nine bytes against what you just learned. `fa a9 c0` is `ld a, [$C0A9]`, a load from `wLevel`. `ee 3b` is `xor a, $3B`, the `PW_KEY0` obfuscation. `ea b6 c0` is `ld [$C0B6], a`, storing the result into `wPassword`. And `4f` is `ld c, a`. Those are the exact four source lines we read above, now in machine code: proof that each assembly line became one instruction, no more and no less.

---
[<- Previous](preamble-04-the-memory-map.md) | [Home](README.md) | [Next ->](preamble-06-the-rgbds-toolchain.md)
