# Preamble 8 - Interrupts and the Game Loop

By the end of this preamble you will understand VBlank, the halt instruction, OAM DMA and the shape of a single frame.

A game is a loop that runs sixty times a second, forever. But it cannot run at just any speed or at just any moment: the display hardware is drawing the screen continuously, and there are only brief windows when it is safe to change what will be drawn. The Game Boy coordinates this with an interrupt, and the whole structure of kGB's main loop is built around catching that interrupt and doing exactly one frame of work each time it fires. This preamble explains the frame, the interrupt that paces it, and how the finished sprites get to the hardware.

## The shape of a frame

The LCD draws 144 visible scanlines from top to bottom, one after another. After the last visible line it pauses for ten lines' worth of time before starting over at the top. That pause is the vertical blanking interval, VBlank, lines 144 through 153. During VBlank the hardware is not reading video memory, so VBlank is the one safe window each frame to change tiles, the background map and sprites. The register `rLY` reports the line currently being drawn, and the simplest way to find VBlank is to watch it. `Wait_VBlank` does precisely that, used once at boot before the LCD is touched:

```asm
Wait_VBlank::
.Wait_VBlank_Loop:
  ldh  a, [rLY]                                       ; load the current scanline
  cp   a, 144                                         ; compare with the first VBlank line
  jr   c, .Wait_VBlank_Loop                           ; loop until the scanline reaches VBlank
```

It reads `rLY` and loops as long as the line number is below 144. The moment `rLY` reaches 144, the carry clears, the branch falls through, and we are at the top of VBlank.

## Interrupts

Polling `rLY` in a loop wastes the whole frame doing nothing. An interrupt is the alternative: the hardware itself calls a routine of yours when an event happens, no matter what the main code was doing. The SM83 has a small fixed table of interrupt vectors near the start of the ROM; the VBlank interrupt vectors to address `$0040`. kGB puts a jump there in `header.asm`:

```asm
SECTION "VBlank Interrupt", ROM0[$0040]
  jp   VBlank_Handler                                 ; jump to the VBlank handler
```

Two gates control whether an interrupt actually fires. The global one is the `ei` / `di` pair, which enable and disable interrupts wholesale; the per-source one is the `rIE` register, where each bit enables one interrupt. kGB enables only VBlank, so `rIE` holds `$01`. `Start` sets this up last, after all the one-time setup is safely done:

```asm
  ld   a, IEF_VBLANK                                  ; load the VBlank interrupt enable bit
  ldh  [rIE], a                                       ; enable the VBlank interrupt
  xor  a, a                                           ; load zero
  ldh  [rIF], a                                       ; clear any pending interrupts
  ei                                                  ; enable interrupts
```

`IEF_VBLANK` is `%00000001`, so after this runs `rIE` reads `$01`: VBlank on, everything else off.

## halt: waiting without spinning

With the interrupt enabled, the main loop no longer needs to poll. The `halt` instruction stops the CPU until any enabled interrupt occurs, so the processor sleeps between frames instead of burning cycles. The main loop opens with it:

```asm
Main_Loop::
.Main_Loop_Wait:
  halt                                                ; wait for the next interrupt
  call Draw_HUD                                       ; refresh the HUD during VBlank
.Main_Loop_Frame:
  call Read_Input                                     ; read the joypad into wInput
```

When VBlank arrives, the CPU wakes, the VBlank vector runs (more on that below), and then execution resumes right after the `halt`. That is the heartbeat: `halt` sleeps, VBlank wakes us exactly once per frame, and we do one frame of game logic, reading input, moving the player, firing and advancing the bullet, moving enemies, resolving the game state, refreshing the password and rebuilding the sprites, before looping back to `halt`. Doing all the game logic in lockstep with VBlank is what keeps kGB running at a steady frame rate.

## The handler and OAM DMA

The VBlank handler itself is kept tiny, because it runs inside that precious blanking window. Its one real job is to push the sprites to the hardware. Recall from Preamble 7 that kGB builds sprites into a shadow copy of OAM in work RAM rather than writing hardware OAM directly. OAM DMA is the hardware's bulk-copy: write the source page to the `rDMA` register and the hardware shovels all 160 bytes into real OAM. That copy must be kicked off and waited out from a routine running in high RAM (installed there at boot as `hOAMDMA`), because the bus is busy during the transfer. The handler simply calls it:

```asm
VBlank_Handler::
.VBlank_Handler_Save:
  push af                                             ; save the accumulator and flags
.VBlank_Handler_DMA:
  call hOAMDMA                                        ; refresh OAM from the shadow page
.VBlank_Handler_Restore:
  pop  af                                             ; restore the accumulator and flags
  reti                                                ; return from interrupt and enable interrupts
```

Because an interrupt can fire in the middle of anything, the handler must not disturb the interrupted code. It `push af` on entry and `pop af` on exit, restoring the accumulator and flags exactly as they were. It ends with `reti`, which is `ret` plus re-enabling interrupts in one step, so the next VBlank can fire. The shadow OAM built this frame is now in hardware OAM, and the sprites appear.

That is the complete rhythm of a frame: the LCD draws 144 lines and enters VBlank; the VBlank interrupt wakes the halted CPU; the handler DMAs the shadow OAM into real OAM and returns; the main loop runs one frame of logic and halts again. Sixty times a second, forever.

## Try it

Build the ROM and look at the VBlank interrupt vector the assembler placed at `$0040`:

```bash
./build.sh
xxd -s 0x40 -l 3 kgb.gb
```

You should see three bytes:

```bash
00000040: c35e 06                                  .^.
```

`c3` is the opcode for `jp`, and `5e 06` is its destination address in little-endian order, which reads as `$065E`. That is the fixed `jp VBlank_Handler` from `header.asm`. Confirm the target with the symbol map:

```bash
grep 'VBlank_Handler$' kgb.sym
```

```bash
00:065e VBlank_Handler
```

The address in the vector, `$065E`, is exactly where the linker placed `VBlank_Handler`. You have traced the hardware interrupt path end to end: when the LCD enters VBlank, the CPU jumps to `$0040`, which jumps to `$065E`, which runs the handler you read above.

---
[<- Previous](preamble-07-tiles-sprites-and-palettes.md) | [Home](README.md) | [Next ->](preamble-09-the-code-style.md)
