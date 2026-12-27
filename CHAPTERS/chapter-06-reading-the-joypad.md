# Chapter 6 - Reading the Joypad

By the end of this chapter you will have written input.asm: a routine that strobes the P1 register and builds a single active-high byte of button state in wInput.

The player controls kGB with the d-pad and the buttons, and the game needs those eight keys as a clean byte it can test with simple bit operations. The hardware does not hand us that byte. Instead it multiplexes the eight keys onto four shared lines and makes us choose which half to read, and it reports keys active-low, where a pressed key reads as `0`. Our job in `input.asm` is to hide all of that behind one routine, `Read_Input`, that leaves a tidy active-high bitmask in `wInput`.

The byte we build matches the `PADF_` bit layout from Chapter 3: the four directions in the high nibble, the four buttons in the low nibble, and a set bit meaning "pressed".

## Setting up the file

As always we include the two headers and open a code section:

```asm
INCLUDE "hardware.inc"
INCLUDE "constants.inc"

SECTION "Input", ROM0                                 ; code section
```

We need `hardware.inc` for `rP1` and the `P1F_` selection bits, and `constants.inc` for `wInput`.

## Reading the d-pad

The routine is exported and works in two halves. First the directions:

```asm
Read_Input::
.Read_Input_Select_Dpad:
  ld   a, P1F_DPAD                                    ; select the d-pad group
  ldh  [rP1], a                                       ; write the selection to the joypad register
.Read_Input_Read_Dpad:
  ldh  a, [rP1]                                       ; dummy read to let the lines settle
  ldh  a, [rP1]                                       ; read the d-pad lines
  cpl                                                 ; invert so a pressed key reads as 1
  and  $0F                                            ; keep the four d-pad bits
  swap a                                              ; move the d-pad bits to the high nibble
  ld   b, a                                           ; save the d-pad bits
```

To read the directions we first select that group. Writing `P1F_DPAD` to `rP1` drives the P14 line low, which connects the d-pad switches to the four input lines. The switches take a moment to settle onto the lines, so we read `rP1` twice and only trust the second read; the first is a deliberate throwaway. This settling delay is a real electrical property of the hardware, not superstition.

Now the three transformations that turn the raw read into clean bits. `cpl` complements the accumulator, flipping every bit; because the hardware is active-low, this flip makes a pressed key read as `1`, which is the polarity we want. `and $0F` masks off the top nibble, keeping only the four direction bits in the low nibble, since the upper bits of `rP1` carry the select lines and not key state. `swap a` exchanges the nibbles, lifting the four direction bits up into the high nibble, which is exactly where `PADF_RIGHT`, `PADF_LEFT`, `PADF_UP` and `PADF_DOWN` live. We stash the result in `B` while we go after the buttons.

## Reading the buttons

The second half reads the A, B, Select and Start group and merges it in:

```asm
.Read_Input_Select_Buttons:
  ld   a, P1F_BUTTONS                                 ; select the button group
  ldh  [rP1], a                                       ; write the selection to the joypad register
.Read_Input_Read_Buttons:
  ldh  a, [rP1]                                       ; dummy read to let the lines settle
  ldh  a, [rP1]                                       ; dummy read to let the lines settle
  ldh  a, [rP1]                                       ; dummy read to let the lines settle
  ldh  a, [rP1]                                       ; read the button lines
  cpl                                                 ; invert so a pressed key reads as 1
  and  $0F                                            ; keep the four button bits
  or   b                                              ; combine with the d-pad bits
  ld   [wInput], a                                    ; store the combined bitmask
```

Writing `P1F_BUTTONS` selects the other group by driving P15 low. Switching groups disturbs the lines more than switching within one, so here we read `rP1` four times and keep only the last; the first three are throwaways that give the lines generous time to settle. This is why the button read discards three reads while the d-pad read discarded only one.

Then the same cleanup: `cpl` makes pressed keys read as `1`, and `and $0F` keeps the four button bits in the low nibble. This time we do not swap, because the buttons belong in the low nibble, matching `PADF_A`, `PADF_B`, `PADF_SELECT` and `PADF_START`. `or b` folds in the direction bits we saved earlier, and the result is the complete eight-key byte: directions up top, buttons down low, every pressed key a `1`. We write it to `wInput` with `ld [wInput], a`.

## Deselecting

One last tidy-up:

```asm
.Read_Input_Deselect:
  ld   a, P1F_NONE                                    ; deselect both groups
  ldh  [rP1], a                                       ; write the deselection to the joypad register
.Read_Input_Return:
  ret                                                 ; return to caller
```

Writing `P1F_NONE` deselects both groups, releasing the select lines. Leaving the joypad in a known idle state is good hygiene and avoids surprising the next read. Then we `ret`.

Call `Read_Input` once per frame and `wInput` always holds the current buttons. The player code pairs it with `wPrevInput` (the previous frame's byte) so it can tell a held key from a key pressed this very frame, which is how the bullet fires exactly once per press rather than continuously.

## Try it

Because the joypad needs real input, the cleanest check is to drive the ROM headless in PyBoy, press a direction, and read `wInput` back. Save this as `/tmp/input_probe.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):          # boot past the logo and into the game loop
    pb.tick()
pb.button_press("right")      # hold the d-pad right
for _ in range(3):
    pb.tick()
print("wInput = 0x%02X" % pb.memory[0xC0A0])   # wInput lives at $C0A0
pb.stop(save=False)
```

With Right held you should see:

```bash
wInput = 0x10
```

That `0x10` is `PADF_RIGHT` exactly, the single bit %00010000 in the high nibble, proving the strobe-invert-mask-swap pipeline works and that a pressed key really does read as a `1`. Release the button, tick a few frames, and `wInput` returns to `0x00`.

---
[<- Previous](chapter-05-oam-dma.md) | [Home](README.md) | [Next ->](chapter-07-random-numbers.md)
