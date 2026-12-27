# Chapter 3 - constants.inc

By the end of this chapter you will have written constants.inc, the one file that fixes where every piece of game state lives and what every tuning number is.

A Game Boy cartridge of the kind we are building has no save RAM, but it does have work RAM: a kilobyte-and-more of read/write memory at `$C000` upward where the running game keeps its state. We need to decide, once and for all, which byte holds the player's X position, which holds the score, which holds the RNG state, and so on. That decision is `constants.inc`. Like `hardware.inc` it is pure `DEF ... EQU`: names for addresses and names for numbers, resolved at assembly time.

Writing the memory map down in one place is what lets eighteen separate modules cooperate. When `player.asm` writes `wPlayerX` and `oam.asm` reads `wPlayerX`, they agree only because both include this file.

## The work-RAM map

We lay out all of the mutable state as a contiguous block starting at `$C000`:

```asm
DEF wShadowOAM    EQU $C000                            ; shadow OAM, 160 bytes ($C000-$C09F)
DEF wInput        EQU $C0A0                            ; current pressed-button bitmask
DEF wPrevInput    EQU $C0A1                            ; previous frame button bitmask
DEF wPlayerX      EQU $C0A2                            ; player X position in pixels
DEF wPlayerY      EQU $C0A3                            ; player Y position in pixels
DEF wPlayerDir    EQU $C0A4                            ; player facing (0 down 1 up 2 left 3 right)
DEF wRNG          EQU $C0A5                            ; 16-bit RNG state ($C0A5-$C0A6)
DEF wHealth       EQU $C0A7                            ; player health
DEF wScore        EQU $C0A8                            ; enemies defeated this run
DEF wLevel        EQU $C0A9                            ; current level number (1-based)
DEF wEnemyX       EQU $C0AA                            ; enemy X positions (2 bytes)
DEF wEnemyY       EQU $C0AC                            ; enemy Y positions (2 bytes)
DEF wEnemyAlive   EQU $C0AE                            ; enemy alive flags (2 bytes)
DEF wBulletX      EQU $C0B0                            ; bullet X position
DEF wBulletY      EQU $C0B1                            ; bullet Y position
DEF wBulletDir    EQU $C0B2                            ; bullet travel direction
DEF wBulletActive EQU $C0B3                            ; bullet active flag
DEF wResult       EQU $C0B4                            ; self-check result byte
DEF wMode         EQU $C0B5                            ; game mode (0 playing 1 won 2 lost)
DEF wPassword     EQU $C0B6                            ; 4-byte level password ($C0B6-$C0B9)
DEF wSelfTest     EQU $C0BA                            ; password round-trip self-test result
```

The `w` prefix means "work RAM". The layout is deliberate. `wShadowOAM` takes the first 160 bytes, `$C000` through `$C09F`: this is the off-screen copy of the sprite table that Chapter 5 will DMA into the real OAM each frame, and it must start on a 256-byte page boundary for the DMA, which `$C000` satisfies. Everything else packs in immediately after it from `$C0A0`.

Read down the list and you are reading the whole game. Input is two bytes, this frame and last frame, so we can detect the exact moment a button is pressed. The player is X, Y and a facing direction. `wRNG` is two bytes because the generator is 16-bit. Then health, score and level, the three numbers the password system will later encode. The two enemies get two bytes each for X, Y and an alive flag, because `ENEMY_COUNT` is 2. The bullet has a position, a direction and an active flag. `wResult` holds the demo self-check digest, `wMode` says whether we are playing, won or lost, `wPassword` is the four password bytes, and `wSelfTest` records whether the password round-trip proved itself at boot. We will not assert a specific numeric facing here; the exact direction encoding is explained in Chapter 11, where the player movement code uses it.

One more address belongs with the hardware but is used as a destination, so it lives here with the RAM:

```asm
DEF hOAMDMA       EQU $FF80                            ; OAM DMA routine copied into HRAM
```

`$FF80` is the base of high RAM, the small block that stays usable while an OAM DMA is in progress. Chapter 5 copies a short routine to `hOAMDMA` and calls it there.

## The button bits

Next we name the bits of the active-high button byte the input reader builds:

```asm
DEF PADF_RIGHT    EQU %00010000                        ; d-pad right pressed
DEF PADF_LEFT     EQU %00100000                        ; d-pad left pressed
DEF PADF_UP       EQU %01000000                        ; d-pad up pressed
DEF PADF_DOWN     EQU %10000000                        ; d-pad down pressed
DEF PADF_A        EQU %00000001                        ; A button pressed
DEF PADF_B        EQU %00000010                        ; B button pressed
DEF PADF_SELECT   EQU %00000100                        ; select button pressed
DEF PADF_START    EQU %00001000                        ; start button pressed
```

These are the bit positions inside `wInput`, and crucially they are active-high: a set bit means the key is down. The four direction bits sit in the high nibble and the four buttons in the low nibble, which matches how the reader in Chapter 6 assembles them, the d-pad swapped into the top four bits and the buttons ORed into the bottom four.

## The game constants

Finally the tuning numbers. These are the values you would reach for first if you wanted to change how the game feels:

```asm
DEF PLAYER_X0     EQU 80                                ; player start X
DEF PLAYER_Y0     EQU 72                                ; player start Y
DEF PLAYER_XMIN   EQU 8                                 ; minimum player X
DEF PLAYER_XMAX   EQU 152                               ; maximum player X
DEF PLAYER_YMIN   EQU 8                                 ; minimum player Y
DEF PLAYER_YMAX   EQU 128                               ; maximum player Y

DEF ENEMY_COUNT   EQU 2                                 ; number of enemies per level
DEF LEVEL_COUNT   EQU 3                                 ; number of levels
DEF HEALTH_START  EQU 100                               ; starting health
DEF HIT_RANGE     EQU 8                                 ; collision box half-size in pixels
DEF BULLET_SPEED  EQU 4                                 ; bullet pixels per frame

DEF RNG_SEED      EQU $ACE1                             ; fixed RNG seed for determinism
DEF PW_KEY0       EQU $3B                               ; password obfuscation key for level
DEF PW_KEY1       EQU $5D                               ; password obfuscation key for score
DEF PW_KEY2       EQU $1E                               ; password obfuscation key for health
DEF PW_KEY3       EQU $7C                               ; password checksum key
DEF TILE_PLAYER   EQU 1                                 ; player tile index
DEF TILE_ENEMY    EQU 2                                 ; enemy tile index
DEF TILE_BULLET   EQU 3                                 ; bullet tile index
```

The player starts at (80, 72), near the middle of the 160-by-144 screen, and is clamped to the box from 8 to 152 horizontally and 8 to 128 vertically so a sprite never slides off the edge. There are `ENEMY_COUNT` = 2 enemies, `LEVEL_COUNT` = 3 levels, and the player begins with `HEALTH_START` = 100. `HIT_RANGE` = 8 is the half-size of the collision box the math in Chapter 8 uses, and `BULLET_SPEED` = 4 is how many pixels a shot travels each frame.

The last group is the engine's fixed personality. `RNG_SEED` = `$ACE1` is the seed that makes every run identical, which is what the demo self-check in Chapter 16 depends on. The four `PW_KEY` values, `$3B`, `$5D`, `$1E` and `$7C`, are the XOR and checksum keys of the password system in Chapter 15. And `TILE_PLAYER`, `TILE_ENEMY` and `TILE_BULLET` (1, 2 and 3) are the VRAM tile numbers for the three actor sprites.

## Try it

You can prove the map is laid out exactly as intended by asking the assembler to compute the span. Create a probe:

```bash
cat > /tmp/map.asm <<'EOF'
INCLUDE "constants.inc"
SECTION "Map", ROM0[0]
  db wSelfTest - wShadowOAM   ; bytes from the start of state to the last byte
  db RNG_SEED >> 8            ; high byte of the seed
EOF
rgbasm -i src/ -o /tmp/map.o /tmp/map.asm && echo "assembled OK"
```

The file assembles only if every symbol resolves. The first byte evaluates to `$BA` (that is `$C0BA - $C000`), confirming the state block runs from `wShadowOAM` up to `wSelfTest`, and the second byte is `$AC`, the high half of the `$ACE1` seed. Delete `/tmp/map.asm` afterward.

---
[<- Previous](chapter-02-hardware-inc.md) | [Home](README.md) | [Next ->](chapter-04-the-cartridge-header.md)
