# Chapter 5 - OAM DMA

By the end of this chapter you will have written oam_dma.asm: a routine that copies a tiny DMA-starting stub into high RAM so sprites can be pushed to the hardware every frame.

The Game Boy draws its sprites from a 160-byte table called OAM (Object Attribute Memory). Writing those 160 bytes one at a time every frame would be far too slow, so the hardware offers a bulk copy: write the high byte of a source page to the register `rDMA` and the hardware shovels 160 bytes into OAM for you. There is a catch, and it is the whole reason this file exists. While the DMA is running, the CPU cannot touch most of memory; only high RAM (`$FF80` upward) stays readable. So the few instructions that start the transfer and wait for it to finish must themselves be executing from high RAM.

We cannot assemble code directly into RAM, because RAM is empty at power-on. The trick is to keep a copy of the routine in ROM as a template, and at boot copy it byte for byte into high RAM at `hOAMDMA`. From then on we call it there. That is what `oam_dma.asm` provides: an installer and the template it installs.

## Setting up the file

Like every module from here on, the file opens by pulling in the two includes and declaring a code section:

```asm
INCLUDE "hardware.inc"
INCLUDE "constants.inc"

SECTION "OAM DMA", ROM0                                ; code section
```

We need `hardware.inc` for `rDMA` and `constants.inc` for `hOAMDMA` and `wShadowOAM`. This section has no fixed address; the linker places it wherever it fits in bank 0.

## The installer

The first routine copies the template into high RAM:

```asm
Install_OAMDMA::
.Install_OAMDMA_Init:
  ld   hl, OAMDMA_Template                            ; load the template source address
  ld   c, LOW(hOAMDMA)                                ; load the HRAM destination low byte
  ld   b, OAMDMA_LEN                                  ; load the number of bytes to copy
.Install_OAMDMA_Loop:
  ld   a, [hl+]                                       ; load a template byte, advance source
  ldh  [c], a                                         ; store the byte into HRAM
  inc  c                                              ; advance the HRAM destination
  dec  b                                              ; decrement the byte counter
  jr   nz, .Install_OAMDMA_Loop                       ; loop until the routine is copied
.Install_OAMDMA_Return:
  ret                                                 ; return to caller
```

The double colon on `Install_OAMDMA::` exports the label so other modules can `call` it; `Start` calls it once at boot. The dotted names like `.Install_OAMDMA_Loop` are local labels scoped to this routine.

The setup loads three registers. `HL` points at the template in ROM. `C` gets `LOW(hOAMDMA)`, the low byte of the destination `$FF80`, which is `$80`; we only need the low byte because the `ldh [c], a` instruction always writes to the high page `$FFxx`. `B` gets `OAMDMA_LEN`, the length of the template, which we compute at the end of the file.

The loop is a classic byte copy. `ld a, [hl+]` reads a template byte and bumps `HL` to the next one in a single instruction. `ldh [c], a` stores that byte to `$FF00 + C`, that is into high RAM. `inc c` advances the destination, `dec b` counts down, and `jr nz` loops until `B` reaches zero. When it finishes, an exact copy of the template is sitting at `hOAMDMA` and we `ret`.

## The template

Here is the code that actually gets copied and later runs from high RAM:

```asm
OAMDMA_Template:
  ld   a, HIGH(wShadowOAM)                            ; load the shadow OAM page number
  ldh  [rDMA], a                                      ; start the OAM DMA transfer
  ld   a, 40                                          ; load the wait counter
.OAMDMA_Template_Wait:
  dec  a                                              ; decrement the wait counter
  jr   nz, .OAMDMA_Template_Wait                      ; loop until the transfer completes
  ret                                                 ; return to caller
OAMDMA_Template_End:
DEF OAMDMA_LEN EQU OAMDMA_Template_End - OAMDMA_Template
```

`HIGH(wShadowOAM)` is the page number of our shadow OAM. Because `wShadowOAM` is `$C000`, its high byte is `$C0`, and writing `$C0` to `rDMA` tells the hardware to copy the 160 bytes starting at `$C000` into OAM. This is why the shadow OAM had to be placed on a page boundary back in Chapter 3.

The transfer takes roughly 160 machine cycles, so we burn time deliberately. `ld a, 40` loads a counter and the two-instruction loop decrements it to zero before returning; 40 iterations of `dec`/`jr` is enough to outlast the DMA. Only when it is safely done do we `ret`.

The last two lines are not instructions, they are measurement. `OAMDMA_Template_End:` marks the byte just past the template, and `DEF OAMDMA_LEN EQU OAMDMA_Template_End - OAMDMA_Template` computes the template's size at assembly time. The installer loop above used `OAMDMA_LEN` as its byte count, so the length can never drift out of sync with the code: edit the template and the installer copies exactly the right number of bytes automatically.

From now on, the VBlank handler simply does a `call hOAMDMA` each frame. The sprites you build in Chapter 19 reach the screen through this one small routine running from high RAM.

## Try it

Build the ROM and find where the template landed in bank 0:

```bash
./build.sh
grep OAMDMA_Template kgb.sym
```

The symbol map reports the template's address, for example:

```bash
00:06b1 OAMDMA_Template
00:06bb OAMDMA_Template_End
```

On bank 0 the file offset equals the address, so dump the template straight from the ROM using the offset `grep` showed (here `0x6b1`):

```bash
xxd -s 0x6b1 -l 10 kgb.gb
```

You should see the ten bytes of the template:

```bash
000006b1: 3ec0 e046 3e28 3d20 fdc9                 >..F>(= ..
```

Decode them and the routine reads back exactly as we wrote it: `3e c0` is `ld a, $C0` (the shadow OAM page `$C0`), `e0 46` is `ldh [rDMA], a` which starts the transfer, `3e 28` is `ld a, 40`, then `3d 20 fd` is the `dec a`/`jr nz` wait loop, and `c9` is `ret`. Ten bytes total: that is `OAMDMA_Template_End - OAMDMA_Template`, the value `OAMDMA_LEN` feeds to the installer, so the copy length can never drift from the code.

---
[<- Previous](chapter-04-the-cartridge-header.md) | [Home](README.md) | [Next ->](chapter-06-reading-the-joypad.md)
