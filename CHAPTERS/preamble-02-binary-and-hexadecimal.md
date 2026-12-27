# Preamble 2 - Binary and Hexadecimal

By the end of this preamble you will read and write bits, bytes, nibbles, hexadecimal and twos complement fluently -- the number systems every byte in this book uses.

The Game Boy has no notion of a "number" the way you usually think of one. It has bytes: eight on/off switches in a row. Everything -- a player's health, a tile index, a password byte, a CPU instruction -- is just a byte or a few bytes, interpreted by whatever code touches them. To write a game at this level you have to be comfortable reading the same eight switches three different ways. The good news is there are only three ways, and they are all the same thing dressed differently.

## Bits, nibbles and bytes

A **bit** is one switch: 0 or 1. A **byte** is eight bits. Because each bit doubles the count, one byte represents 256 distinct values, 0 through 255. We write a byte in binary with a leading `%` in assembly, most significant bit on the left. The rightmost bit is worth 1, then 2, 4, 8, 16, 32, 64, and the leftmost is worth 128.

kGB's background palette is a good first example. At boot the game sets the palette register to the value `$E4`, which in binary is:

```asm
%11100100
```

Read it as four pairs from the right: `00`, `01`, `10`, `11`. Each pair picks one of four grays for one of four palette entries, lightest to darkest. The byte is not "two hundred twenty-eight" to the hardware; it is four 2-bit choices packed together. kGB uses the same trick for buttons: `PADF_UP` is `%01000000`, a single bit set, because the joypad state is eight independent switches in one byte.

A **nibble** is half a byte, four bits. Nibbles matter because they are exactly one hexadecimal digit, which is why hex is the natural way to write Game Boy values.

## Hexadecimal

Counting in binary is error-prone past a few digits, so we group four bits into one **hex** digit, written with a leading `$`. Four bits give sixteen values, so a hex digit runs 0-9 then A-F for ten through fifteen. Two hex digits is exactly one byte. Translating is purely mechanical: split the byte into its two nibbles and convert each.

Take kGB's password key for the level field, `PW_KEY0 = $3B`. The high nibble `3` is `%0011`; the low nibble `B` is eleven, `%1011`. Glue them: `%00111011`, which is 59 in decimal. The same value, three notations, zero ambiguity. This is why FACTS and the source quote addresses like `Make_Password` at `00:0043` and seeds like `RNG_SEED = $ACE1` in hex: a 16-bit address or seed is just four hex digits, and `$ACE1` is far easier to hold in your head than its decimal form.

## Twos complement

So far every byte has been a value from 0 to 255. But sometimes we need negatives -- a bullet that moves left, a relative jump that goes backward. The SM83 has no separate "negative" flag per byte; instead it uses **twos complement**, a convention for reading the same eight bits as a signed number from -128 to 127.

The rule: to negate a value, flip every bit and add one. Start with `4` (kGB's `BULLET_SPEED`), which is `%00000100`. Flip the bits to get `%11111011`, add one to get `%11111100`, which is `$FC`. So `$FC` is how the CPU represents -4. Nothing about the byte changed from the hardware's view; what changed is the interpretation. Unsigned, `$FC` is 252. Signed, it is -4. The top bit, worth 128 unsigned, becomes the sign: when it is set, the signed value is negative. This is exactly how a backward relative jump is encoded, and why a signed offset only reaches 127 bytes forward or 128 back.

## Try it

The clearest demonstration is the new-game password, which is built entirely from XOR and addition on bytes. kGB encodes level 1, score 0, health 100 by XOR-ing each field with a key and appending a checksum. Compute it by hand with Python:

```python
k0, k1, k2, k3 = 0x3B, 0x5D, 0x1E, 0x7C
p0 = 1   ^ k0          # level  1
p1 = 0   ^ k1          # score  0
p2 = 100 ^ k2          # health 100
p3 = (p0 + p1 + p2 + k3) & 0xFF
print("%02X %02X %02X %02X" % (p0, p1, p2, p3))
```

You should see exactly:

```bash
3A 5D 7A 8D
```

That is kGB's real boot/new-game password, the same four bytes the ROM stores in `wPassword` after reset. Follow one field through: health 100 is `$64`, or `%01100100`; the key `$1E` is `%00011110`; XOR-ing them bit by bit (1 where the bits differ, 0 where they match) gives `%01111010`, which is `$7A` -- the `7A` you just printed. You have now done, in your head, the same byte arithmetic the SM83 does in `Make_Password`.

---
[&lt;- Previous](preamble-01-what-is-the-game-boy.md) | [Home](README.md) | [Next -&gt;](preamble-03-the-sharp-sm83-cpu.md)
