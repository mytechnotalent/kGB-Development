# Appendix 9 - Glossary

This appendix defines the terms used throughout the book, each tied to where it shows up in kGB.

**2bpp** -- two bits per pixel, the Game Boy tile format. Each pixel is one of four shades; a tile is 8x8 pixels stored as 16 bytes. kGB's tiles live at VRAM `$8000`.

**active-high / active-low** -- whether a pressed/true signal reads as 1 or as 0. The joypad lines are active-low (a pressed key reads 0); `Read_Input` inverts them with `cpl` so `wInput` is active-high.

**AABB (box overlap)** -- axis-aligned bounding-box collision. `Boxes_Overlap` tests two boxes on each axis with no multiply, using `HIT_RANGE` (8) as the half-size.

**bank** -- a switchable 16 KiB slice of ROM. kGB is ROM-only (MBC0), so there is only bank 0 and nothing to switch.

**checksum** -- a byte that validates a block of data. kGB's password checksum is `P3 = (P0 + P1 + P2 + $7C) AND $FF`; `Check_Password` recomputes it to reject tampering.

**clamp** -- to limit a value to a range. Player and enemy positions are clamped to `8..152` in X and `8..128` in Y.

**digest** -- a single value that summarizes a larger state. `wResult` is kGB's one-byte additive digest of the demo's end-state; a clean ROM reads `$6A`.

**DMG** -- Dot Matrix Game, the original 1989 Game Boy. kGB targets the DMG.

**edge detection** -- noticing the frame a button goes from up to down. kGB keeps `wPrevInput` alongside `wInput` so the bullet fires once per press, not every frame it is held.

**half-carry (H)** -- the flag set by a carry out of bit 3, used for BCD arithmetic. kGB sets it as a side effect of arithmetic but never reads it directly.

**HRAM** -- high RAM, `$FF80`-`$FFFE`. Accessible during OAM DMA, so the DMA routine (`hOAMDMA`) runs from here; the stack top is `$FFFE`.

**LFSR (Galois)** -- a linear-feedback shift register, the engine of kGB's RNG. `Next_RNG` runs a 16-bit Galois LFSR with tap polynomial `0xB400`, period 65535, seeded at `$ACE1`.

**little-endian** -- low byte stored first. The SM83 is little-endian; `wRNG` holds its low byte at `$C0A5` and high byte at `$C0A6`.

**m-cycle (machine cycle)** -- the SM83 timing unit, four clock cycles. See Appendix 1 for per-instruction counts.

**MBC0** -- no memory bank controller: a plain 32 KiB ROM-only cartridge, which is what kGB is.

**nibble** -- four bits, half a byte. `Read_Input` keeps the d-pad in the high nibble and the buttons in the low nibble of `wInput`.

**OAM** -- object attribute memory, `$FE00`-`$FE9F`, the 160 bytes that describe sprites. kGB builds sprites in a shadow copy and DMAs it over each frame.

**OAM DMA** -- a hardware burst that copies 160 bytes into OAM. Started by writing the source page to `rDMA`; kGB writes `$C0` (`HIGH(wShadowOAM)`).

**palette** -- the map from color index to shade. `rBGP` and `rOBP0` both hold `$E4` (`%11100100`), the identity mapping.

**PPU** -- the picture processing unit, the hardware that draws the screen from VRAM and OAM.

**RGBDS** -- the assembler suite (`rgbasm`, `rgblink`, `rgbfix`) kGB is built with. See Appendix 3.

**ROM0** -- the fixed first ROM region, `$0000`-`$3FFF`. All of kGB's code and data link here.

**sentinel** -- a marker value that ends a data run. The demo input table ends on a sentinel that `Run_Demo` tests with `and a, a`.

**shadow OAM** -- a RAM copy of OAM (`wShadowOAM` at `$C000`) that code edits freely, then DMAs to real OAM during VBlank.

**SM83** -- the Sharp CPU in the Game Boy: 8-bit, Z80-flavored, with its own instruction subset. See Appendix 1.

**sprite** -- a movable object drawn from OAM. kGB has four: player (0), enemy 0 (1), enemy 1 (2), bullet (3).

**strobe** -- to select and read a multiplexed input. `Read_Input` strobes `rP1` once for the d-pad group and once for the buttons.

**tile** -- an 8x8 graphic, the unit the background and sprites are built from. Game tiles are 0-3; the font is 16-29.

**trampoline** -- a small routine copied somewhere special to run from there. The OAM DMA trampoline is copied into HRAM so it can run while the bus is busy.

**two's complement** -- the signed-number encoding where negating is invert-and-add-one. `Boxes_Overlap` negates a distance with `cpl` (invert) to get an absolute value cheaply.

**VBlank** -- the vertical blanking period (scanlines 144-153) when VRAM and OAM are safe to touch. kGB does all its drawing in the VBlank interrupt.

**VRAM** -- video RAM, `$8000`-`$9FFF`: tile data at `$8000`, the background map at `$9800`.

**WRAM** -- work RAM, `$C000`-`$DFFF`. All of kGB's game state sits in `$C000`-`$C0BA`.

**xorshift / LFSR** -- see LFSR. kGB's generator shifts the state and conditionally applies a tap, giving a deterministic pseudo-random sequence.

---
[<- Previous](appendix-8-troubleshooting.md) | [Home](README.md) | [Next ->](appendix-10-sources.md)
