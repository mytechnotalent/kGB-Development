# Preamble 3 - The Sharp SM83 CPU

By the end of this preamble you will know the SM83's registers and flags and how this CPU differs from the Z80 and the Intel 8080 it descends from.

The SM83 is the whole brain of the Game Boy. It fetches one instruction at a time from the cartridge, acts on it, and moves to the next. It has no cache, no pipeline you can see, and no surprises: an instruction does exactly what it says, in a known number of cycles. All of its working storage is a short list of 8-bit registers, so most of programming it is deciding which byte goes in which register and when.

## The registers

There are seven general 8-bit registers plus an accumulator:

- `A` is the **accumulator**. Almost all arithmetic and logic flows through it: you add to `A`, XOR into `A`, compare against `A`. kGB's password code loads a field into `A` and XORs a key into it, exactly this pattern.
- `B`, `C`, `D`, `E`, `H`, `L` are general-purpose byte registers. You stage values in them, use them as loop counters, and pair them to hold addresses.
- `F` is the **flags** register. You never load it directly; the CPU updates it as a side effect of operations.

The registers pair up to make 16-bit values: `AF`, `BC`, `DE` and `HL`. `HL` is special -- it is the CPU's preferred pointer, and many instructions read or write "the byte that `HL` points at." kGB's random-number generator leans on this: it loads the 16-bit state into `HL`, shifts `H` and rotates `L` to advance a Galois LFSR, then writes `HL` back. Two more 16-bit registers complete the set: `SP`, the **stack pointer**, and `PC`, the **program counter** that holds the address of the next instruction.

The very first thing kGB does is take control of two of these. Its `Start` routine, which the header jumps to, begins:

```asm
  di                                                  ; disable interrupts during setup
  ld   sp, $FFFE                                      ; set the stack pointer to the top of HRAM
```

`di` silences interrupts so setup is not disturbed, and `ld sp, $FFFE` points the stack at the top of high RAM, giving `call` and `push` somewhere to grow downward from. Every well-behaved Game Boy program sets `SP` before it does anything else, because an unset stack pointer means the first `call` writes its return address into who-knows-where.

## The flags

The `F` register carries four flags in its top four bits. Each one records something about the last operation:

- **Z** (zero) is set when a result came out zero. kGB's main loop tests `wMode` with `and a, a` and branches on Z to decide whether the game is still playing.
- **N** (subtract) records whether the last math was a subtraction; it exists to help the decimal-adjust instruction.
- **H** (half-carry) records a carry out of the low nibble, also for decimal adjust.
- **C** (carry) is the workhorse. It catches the bit that falls off the end of an add, a subtract, a shift or a rotate, and conditional jumps test it constantly. kGB's `Check_Password` returns its yes/no answer in the carry flag: carry set means the password was valid.

Branches read these flags. `jr z`, `jr nz`, `jr c`, `jr nc` and their `jp`/`call`/`ret` cousins are how the CPU makes every decision in the game.

## How it differs from the Z80 and 8080

The SM83 sits between the Intel 8080 and the Zilog Z80, and knowing what it kept and dropped prevents a lot of confusion if you have seen those chips.

Compared with the **Z80**, the SM83 is slimmed down. It has no index registers (`IX`/`IY`), no alternate "shadow" register bank, and no block-move or block-search instructions like `LDIR`. Several of the Z80's conditional returns and jumps are gone, and the two spare flag bits (the Z80's P/V and the undocumented bits) do not exist.

In return the SM83 adds conveniences the others lack. It has `ldh`, a one-byte-cheaper load to or from the high page `$FF00+n`, which is how kGB reaches hardware registers like `rIE` and `rIF`. It has auto-incrementing pointer loads, `ld [hl+], a` and `ld [hl-], a`, that read or write through `HL` and step it in one instruction -- perfect for filling a buffer like shadow OAM. It has `swap`, which exchanges a byte's two nibbles, and a `stop` instruction.

Compared with the older **8080**, the biggest additions are the relative jumps (`jr`, using the signed one-byte offsets from the last preamble) and the entire bit-manipulation group -- `bit`, `set`, `res`, and the rotate and shift instructions -- which the 8080 simply does not have. kGB's RNG, which shifts and rotates through the carry, could not be written for a bare 8080 at all.

## Try it

You can read the CPU's first two instructions straight out of the ROM. `Start` lives at address `$0150`; dump the bytes there:

```bash
./build.sh
xxd -s 0x150 -l 4 kgb.gb
```

You should see:

```bash
00000150: f331 feff                                .1..
```

Decode them by hand. `f3` is `di`. `31` is `ld sp, nn`, and because the CPU is little-endian the next two bytes `fe ff` are the 16-bit value `$FFFE`, low byte first. So the four bytes are precisely `di` followed by `ld sp, $FFFE` -- the two instructions above, now confirmed as the real machine code the SM83 fetches the instant the boot ROM hands over control.

---
[&lt;- Previous](preamble-02-binary-and-hexadecimal.md) | [Home](README.md) | [Next -&gt;](preamble-04-the-memory-map.md)
