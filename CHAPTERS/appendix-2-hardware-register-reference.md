# Appendix 2 - Hardware Register Reference

This appendix documents every I/O register kGB touches, bit by bit, and the exact values the finished ROM writes.

The Game Boy exposes its hardware as memory-mapped registers in the `$FF00`-`$FF7F` page, plus the interrupt-enable register at `$FFFF`. Because those addresses all live in the `$FFxx` range, kGB reaches them with the one-byte `ldh` instruction. `hardware.inc` names every register and bit the engine uses, and nothing it does not.

## The registers kGB names

`hardware.inc` defines these addresses verbatim:

| Name | Address | Register |
|------|---------|----------|
| `rP1` | `$FF00` | joypad |
| `rDIV` | `$FF04` | divider |
| `rIF` | `$FF0F` | interrupt flag |
| `rLCDC` | `$FF40` | LCD control |
| `rSTAT` | `$FF41` | LCD status |
| `rSCY` | `$FF42` | background scroll Y |
| `rSCX` | `$FF43` | background scroll X |
| `rLY` | `$FF44` | LCD scanline |
| `rDMA` | `$FF46` | OAM DMA start |
| `rBGP` | `$FF47` | background palette |
| `rOBP0` | `$FF48` | object palette 0 |
| `rOBP1` | `$FF49` | object palette 1 |
| `rIE` | `$FFFF` | interrupt enable |

Of these, the engine actively reads or writes `rP1`, `rIF`, `rLCDC`, `rLY`, `rDMA`, `rBGP`, `rOBP0` and `rIE`. The rest -- `rDIV`, `rSTAT`, `rSCY`, `rSCX`, `rOBP1` -- are named for completeness but never referenced, because kGB seeds its RNG from a fixed constant (not the divider), never scrolls the background, uses only object palette 0, and never polls the STAT register. The sections below cover only the registers the game puts to work.

## rP1 -- joypad ($FF00)

The eight keys are multiplexed onto four lines and split into two groups. You pick a group by driving one select bit low, then read the four shared lines, which are active-low (a pressed key reads as 0).

| Bit | Meaning |
|-----|---------|
| 5 | P14: drive low to select the d-pad |
| 4 | P15: drive low to select the buttons |
| 3 | input: Down / Start |
| 2 | input: Up / Select |
| 1 | input: Left / B |
| 0 | input: Right / A |

`hardware.inc` names the selection patterns the reader writes to `rP1`:

| Constant | Value | Effect |
|----------|-------|--------|
| `P1F_DPAD` | `%00100000` | select the d-pad (P14 low) |
| `P1F_BUTTONS` | `%00010000` | select the buttons (P15 low) |
| `P1F_NONE` | `%00110000` | deselect both groups |

`Read_Input` writes `P1F_DPAD`, reads the lines, inverts them with `cpl` so a pressed key becomes a 1, masks the low nibble and `swap`s it high; then writes `P1F_BUTTONS` and does the same for the low nibble; then writes `P1F_NONE` to idle the lines. The result is the active-high byte kGB stores in `wInput`, matching the `PADF_` layout in Chapter 3.

## rLCDC -- LCD control ($FF40)

The display master switch. kGB uses four of its bits, named in `hardware.inc`:

| Bit | Constant | Value | Meaning when set |
|-----|----------|-------|------------------|
| 7 | `LCDCF_ON` | `%10000000` | LCD on |
| 4 | `LCDCF_BG8000` | `%00010000` | BG/Window tile data at `$8000` |
| 1 | `LCDCF_OBJON` | `%00000010` | objects (sprites) on |
| 0 | `LCDCF_BGON` | `%00000001` | background on |

`LCD_Off` writes `$00`, which blanks the screen and frees VRAM and OAM for setup. `LCD_On` writes `LCDCF_ON | LCDCF_BG8000 | LCDCF_OBJON | LCDCF_BGON`, which is `%10010011` = `$93`. That matches the verified boot value: after `Start` runs, `rLCDC` reads `$93` (LCD on, tile data at `$8000`, objects on, background on). Selecting the `$8000` block means tile indices are unsigned 0-255 counting up from `$8000`, which is why the player is tile 1, the enemy tile 2, the bullet tile 3 and the font starts at tile 16.

## rLY -- scanline ($FF44)

A read-only counter of the current scanline, 0-153. Lines 144-153 are the VBlank period, when VRAM and OAM are safe to touch. `Wait_VBlank` polls it:

```asm
  ldh  a, [rLY]                                       ; load the current scanline
  cp   a, 144                                         ; compare with the first VBlank line
  jr   c, .Wait_VBlank_Loop                           ; loop until the scanline reaches VBlank
```

While `rLY` is below 144 the compare leaves carry set and the loop spins; at 144 carry clears and the routine returns, having landed exactly at the start of VBlank.

## rDMA -- OAM DMA start ($FF46)

Writing the high byte of a page to `rDMA` copies 160 bytes from that page into OAM (`$FE00`) in one burst. kGB keeps a shadow copy of OAM at `wShadowOAM` (`$C000`), so the HRAM routine writes `HIGH(wShadowOAM)`, which is `$C0`:

```asm
  ld   a, HIGH(wShadowOAM)                            ; load the shadow OAM page number
  ldh  [rDMA], a                                      ; start the OAM DMA transfer
```

The CPU cannot touch the bus during the transfer, which is why this routine runs from HRAM and then spins a short wait loop before returning. The VBlank handler calls it once per frame.

## rBGP and rOBP0 -- palettes ($FF47, $FF48)

Each palette register packs four two-bit shades, two bits per color index, from index 0 in the low bits to index 3 in the high bits. The shade values are 0 (white), 1 (light gray), 2 (dark gray), 3 (black).

`Init_Palettes` writes `%11100100` to both `rBGP` and `rOBP0`:

| Index | Bits | Shade |
|-------|------|-------|
| 3 | `11` | 3 black |
| 2 | `10` | 2 dark gray |
| 1 | `01` | 1 light gray |
| 0 | `00` | 0 white |

That is the identity mapping -- color index N draws as shade N -- and `%11100100` is `$E4`. The verified boot state confirms `rBGP` = `$E4` and `rOBP0` = `$E4`. kGB leaves `rOBP1` untouched because every sprite uses palette 0.

## rIE and rIF -- interrupts ($FFFF, $FF0F)

`rIE` enables interrupt sources; `rIF` flags pending ones. kGB uses only VBlank, named by `IEF_VBLANK = %00000001` (bit 0). At boot `Start` enables it and clears any stale flag:

```asm
  ld   a, IEF_VBLANK                                  ; load the VBlank interrupt enable bit
  ldh  [rIE], a                                       ; enable the VBlank interrupt
  xor  a, a                                           ; load zero
  ldh  [rIF], a                                       ; clear any pending interrupts
```

The verified boot value is `rIE` = `$01`: VBlank only. Every frame the CPU `halt`s, VBlank sets bit 0 of `rIF`, the CPU wakes, runs `VBlank_Handler`, and `reti` resumes the loop.

## Try it

Boot the ROM headless and read the four golden hardware values straight out of the I/O page. Save this as `/tmp/regs.py` and run it with `python3 -I`:

```python
from pyboy import PyBoy
pb = PyBoy("kgb.gb", window="null")
for _ in range(300):
    pb.tick()
for name, addr, want in [("LCDC", 0xFF40, 0x93), ("BGP", 0xFF47, 0xE4),
                         ("OBP0", 0xFF48, 0xE4), ("IE", 0xFFFF, 0x01)]:
    print("%-4s = 0x%02X (want 0x%02X)" % (name, pb.memory[addr], want))
pb.stop(save=False)
```

You should see `LCDC = 0x93`, `BGP = 0xE4`, `OBP0 = 0xE4`, `IE = 0x01` -- the exact values `Start` programs into the hardware.

---
[<- Previous](appendix-1-sm83-instruction-reference.md) | [Home](README.md) | [Next ->](appendix-3-the-rgbds-toolchain-reference.md)
