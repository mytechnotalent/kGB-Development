# Chapter 21 - main.asm and the Complete Game

By the end of this chapter you will have written main.asm: the entry point that wires every module together into `Start` and the frame loop, and you will build and verify the finished 32 KiB ROM.

Every routine in the book so far has been a part waiting to be assembled. `main.asm` is where they become a game. It holds `Start`, the code the CPU jumps to after the boot ROM finishes, which initialises the hardware and state in the right order and then enables video and interrupts; and `Main_Loop`, the forever loop that runs one frame of input and movement per VBlank. This is also the module the linker places last, and once it is in place the ROM is complete.

## Setting up the file

```asm
INCLUDE "hardware.inc"
INCLUDE "constants.inc"

SECTION "Main", ROM0[$0150]                            ; code section after the header
```

The `[$0150]` fixes this section's address. The cartridge header occupies `$0100` to `$014F`, and execution enters the cartridge with a jump at `$0100` that lands here, so `Start` must begin at `$0150`. Every other module used a floating `ROM0` section; this is the one that must be pinned.

## Start

```asm
Start::
.Start_Setup_CPU:
  di                                                  ; disable interrupts during setup
  ld   sp, $FFFE                                      ; set the stack pointer to the top of HRAM
.Start_Blank_Screen:
  call Wait_VBlank                                    ; wait for VBlank before touching the LCD
  call LCD_Off                                        ; turn the LCD off
.Start_Load_Assets:
  call Load_Tiles                                     ; load the tile graphics into VRAM
  call Load_Font                                      ; load the HUD font into VRAM
  call Clear_BG                                       ; clear the background map
  call Init_Palettes                                  ; program the palettes
  call Install_OAMDMA                                 ; copy the OAM DMA routine into HRAM
.Start_Self_Check:
  call Verify_Password                                ; round-trip self-test the password
  call Init_State                                     ; set up state for the demo
  call Run_Demo                                       ; replay the demo and store the result
.Start_Init_State:
  call Clear_Shadow_OAM                               ; clear the shadow OAM
  call Init_State                                     ; reset health, score, level, player, enemies
  call Update_Sprites                                 ; write the entities into shadow OAM
.Start_Enable_Video:
  call LCD_On                                         ; turn the LCD on
  ld   a, IEF_VBLANK                                  ; load the VBlank interrupt enable bit
  ldh  [rIE], a                                       ; enable the VBlank interrupt
  xor  a, a                                           ; load zero
  ldh  [rIF], a                                       ; clear any pending interrupts
  ei                                                  ; enable interrupts
```

The order here is the whole architecture of the boot, read top to bottom.

`Start_Setup_CPU` does the two things every Game Boy program does first: `di` silences interrupts so nothing fires during setup, and `ld sp, $FFFE` points the stack at the top of usable RAM so `call` and `push` work.

`Start_Blank_Screen` waits for VBlank and turns the LCD off, because the asset loads that follow write VRAM directly and that is only safe with the display off.

`Start_Load_Assets` fills VRAM and HRAM: tiles (Chapter 20), the HUD font (Chapter 17), the cleared background (Chapter 18), the palettes (Chapter 18), and the OAM DMA routine copied into high RAM (Chapter 5). All five are one-time setup.

`Start_Self_Check` is the measurement backbone running before anything the player sees. `Verify_Password` round-trips the password system and records the result in `wSelfTest` (Chapter 15). Then `Init_State` sets a clean starting state and `Run_Demo` replays the scripted inputs with the LCD still off, leaving the digest in `wResult` (Chapter 16).

`Start_Init_State` then resets everything the demo touched for real play: it clears the shadow OAM, calls `Init_State` a second time to restore the new-game state, and builds the first frame's sprites with `Update_Sprites`.

`Start_Enable_Video` brings the picture up. `LCD_On` enables the display, then we enable only the VBlank interrupt by writing `IEF_VBLANK` to `rIE`, clear any pending flag in `rIF`, and `ei` turns interrupts back on. From here the VBlank handler fires once per frame. Execution falls straight through into the main loop.

## The main loop

```asm
Main_Loop::
.Main_Loop_Wait:
  halt                                                ; wait for the next interrupt
  call Draw_HUD                                       ; refresh the HUD during VBlank
.Main_Loop_Frame:
  call Read_Input                                     ; read the joypad into wInput
  ld   a, [wMode]                                     ; load the game mode
  and  a, a                                           ; test whether the game is still playing
  jr   nz, .Main_Loop_Idle                            ; freeze updates once won or lost
  call Update_Player                                  ; move the player from the input
  call Fire_Bullet                                    ; fire a bullet on a fresh A press
  call Update_Bullet                                  ; advance the bullet and resolve hits
  call Update_Enemies                                 ; move the enemies and apply contact
  call Update_Game                                    ; handle level progress and win or lose
  call Make_Password                                  ; refresh the password for current progress
  call Update_Sprites                                 ; write the entities into shadow OAM
  ld   a, [wInput]                                    ; load this frame's input
  ld   [wPrevInput], a                                ; remember it for edge detection
  jr   .Main_Loop_Wait                                ; loop forever
.Main_Loop_Idle:
  ld   a, [wInput]                                    ; load this frame's input
  ld   [wPrevInput], a                                ; remember it for edge detection
  jr   .Main_Loop_Wait                                ; loop while frozen
```

The loop opens with `halt`, which stops the CPU until an interrupt wakes it; that interrupt is VBlank, so the loop runs exactly once per frame and burns no power spinning. The first thing after waking is `call Draw_HUD`, done here while still in VBlank so the HUD's VRAM writes do not tear.

Then `Main_Loop_Frame` reads the joypad into `wInput` and checks `wMode`. If it is non-zero, the game has been won or lost, so `jr nz` skips every update and goes to `Main_Loop_Idle`: the screen freezes on the final state. While playing, it runs the full chain in order, the same chain the demo uses: move the player, fire, advance the bullet and resolve hits, move the enemies and apply contact, decide win or lose with `Update_Game`, refresh the password for the current progress, and rebuild the sprites. Last, both the playing and idle paths copy `wInput` into `wPrevInput`, which is what lets the next frame tell a held button from a fresh press, and `jr` back to wait for the next VBlank. That is the entire game, forever.

## Build and verify the finished ROM

With `main.asm` written, every module exists. The build script assembles them in the documented link order and fixes the header:

```bash
./build.sh
```

It should report the finished cartridge, exactly 32 KiB:

```bash
built kgb.gb: 32768 bytes
```

Now run the verification harness, which boots the ROM headless in PyBoy and asserts every golden value the book relies on, the hardware registers, the new-game state, the password self-test (`wSelfTest = 1`), the demo digest (`wResult = 0x6A`) and the HUD tiles:

```bash
python3 test/check.py
```

Every line should pass and the harness should end with:

```bash
All checks passed.
```

That is the whole of kGB: twenty-one modules, one 32 KiB ROM, a password system and a demo digest that prove themselves on every boot. You wrote a complete, verified Game Boy game in Sharp SM83 assembly.

---
[<- Previous](chapter-20-tiles.md) | [Home](README.md) | [Next ->](appendix-1-sm83-instruction-reference.md)
