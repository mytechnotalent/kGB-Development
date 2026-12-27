# Chapter 14 - Win and Lose

By the end of this chapter you will have written game.asm: the per-frame logic that ends the game when the player dies, advances the level when a room is cleared, and declares victory after the final level.

Everything so far moves things around the screen. Nothing yet decides whether the player is winning or losing. That decision is small enough to live in one routine, `Update_Game`, which the main loop calls once per frame after the player, bullets and enemies have all moved. It reads the state those systems left behind and sets a single byte, `wMode`, to one of three values: `0` playing, `1` won, `2` lost. The rest of the engine watches `wMode`: once it is non-zero, the main loop freezes all updates.

## Setting up the file

We open the module the same way as every other, with the shared constants and a code section:

```asm
INCLUDE "constants.inc"

SECTION "Game", ROM0                                  ; code section
```

We need `constants.inc` for the state variables (`wHealth`, `wEnemyAlive`, `wLevel`, `wMode`) and for `LEVEL_COUNT`, which is `3`.

## The routine

The whole of game progression is one exported routine. We write it top to bottom, each label handling one question:

```asm
Update_Game::
.Update_Game_Check_Lost:
  ld   a, [wHealth]                                   ; load the player health
  and  a, a                                           ; test whether health is zero
  jr   nz, .Update_Game_Check_Clear                   ; still alive, check the level
  ld   a, 2                                           ; load the lost mode
  ld   [wMode], a                                     ; set the lost mode
  ret                                                 ; return to caller
.Update_Game_Check_Clear:
  ld   a, [wEnemyAlive + 0]                           ; load the enemy 0 alive flag
  ld   b, a                                           ; keep it in b
  ld   a, [wEnemyAlive + 1]                           ; load the enemy 1 alive flag
  or   a, b                                           ; combine the two flags
  ret  nz                                             ; return while any enemy lives
.Update_Game_Check_Final:
  ld   a, [wLevel]                                    ; load the current level
  cp   a, LEVEL_COUNT                                 ; compare with the last level
  jr   c, .Update_Game_Advance                        ; advance when more levels remain
  ld   a, 1                                           ; load the won mode
  ld   [wMode], a                                     ; set the won mode
  ret                                                 ; return to caller
.Update_Game_Advance:
  ld   a, [wLevel]                                    ; load the current level
  inc  a                                              ; move to the next level
  ld   [wLevel], a                                    ; store the new level
  call Load_Level                                     ; spawn the next level's enemies
  ret                                                 ; return to caller
```

Read it as three questions asked in order.

First, are we dead? `Update_Game_Check_Lost` loads `wHealth` and does `and a, a`, which leaves `A` unchanged but sets the zero flag when health is `0`. If health is non-zero we jump straight on to the next question. If it is zero we load `2` into `wMode` and return. That `2` is the lost mode, and from this frame on the main loop stops moving anything.

Second, is the room clear? `Update_Game_Check_Clear` folds the two enemy alive flags together. It loads `wEnemyAlive + 0` into `B`, loads `wEnemyAlive + 1` into `A`, and `or a, b` combines them. If either enemy is still alive the result is non-zero and `ret nz` returns immediately, leaving `wMode` at `0` so play continues. Only when both flags are zero do we fall through, having earned the right to advance.

Third, was that the last level? `Update_Game_Check_Final` loads `wLevel` and compares it against `LEVEL_COUNT`. The `cp` sets carry when `wLevel` is below `LEVEL_COUNT`, so `jr c` sends us to `Update_Game_Advance` while levels remain. If there is no carry, `wLevel` has reached `LEVEL_COUNT` (which is `3`) and the player has cleared the final room: we load `1`, the won mode, into `wMode` and return.

Otherwise `Update_Game_Advance` bumps `wLevel` by one with `inc a`, stores it, and calls `Load_Level` to spawn the new room's enemies from the level table we built in Chapter 9. Because `Load_Level` reads the freshly incremented `wLevel`, the next room appears instantly on the same frame.

Notice what this routine does not do: it never clears `wMode` back to `0`. Winning and losing are terminal. That is deliberate, and it is why the main loop can trust a single non-zero test to freeze the game.

## Try it

Build the ROM and look at exactly the bytes the assembler produced for this routine:

```bash
./build.sh
grep " Update_Game$" kgb.sym
```

The symbol map reports the address; on bank 0 the file offset equals the address:

```bash
00:05e0 Update_Game
```

Dump the routine straight from the ROM at offset `0x5e0`:

```bash
xxd -s 0x5e0 -l 45 kgb.gb
```

You should see the three decisions encoded byte for byte:

```bash
000005e0: faa7 c0a7 2006 3e02 eab5 c0c9 faae c047  .... .>........G
000005f0: faaf c0b0 c0fa a9c0 fe03 3806 3e01 eab5  ..........8.>...
00000600: c0c9 faa9 c03c eaa9 c0cd 0000 c9         .....<.......
```

Pick out the landmarks. `fa a7 c0` is `ld a, [wHealth]` ($C0A7); the `3e 02` two bytes later is `ld a, 2`, the lost mode. `fa ae c0` and `fa af c0` read the two enemy alive flags. `fe 03` is `cp a, LEVEL_COUNT` with `LEVEL_COUNT` resolved to `3`, the "was that the last level?" test, and the `3e 01` just after it is `ld a, 1`, the won mode. Finally `3c` is the `inc a` that advances the level and `cd 00 00` is `call Load_Level`, which the linker placed at `$0000`. Every branch we wrote is present, in order, and nothing was invented.

---
[<- Previous](chapter-13-bullets.md) | [Home](README.md) | [Next ->](chapter-15-the-password-system.md)
