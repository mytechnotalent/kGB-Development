# Appendix 6 - Debugging with mGBA

This appendix covers using mGBA for interactive debugging: breakpoints through its GDB stub, and reading state through its memory viewer.

PyBoy answers "did it end up right?". mGBA answers "what is it doing right now?". mGBA 0.10.5 (`brew install mgba`) is an accurate Game Boy emulator with a graphical debugger: a memory viewer, an I/O viewer, and a GDB stub you can drive from a command-line debugger to set breakpoints and single-step the SM83. Because kGB is ROM-only, a symbol's file offset equals its address (Appendix 4), so the addresses in `kgb.sym` are the addresses you type into mGBA.

## Running the ROM

The simplest start is to open the ROM in the mGBA window and watch it play:

```bash
mgba kgb.gb
```

You should see the HUD row `L1 S000 H100`, the player sprite in the center, and two enemies wandering. That alone confirms the LCD turned on and the demo self-check did not stall the boot.

## The GDB stub

mGBA exposes a GDB remote stub so you can attach a debugger and set breakpoints by address. Start mGBA with the stub enabled using the `-g` flag:

```bash
mgba -g kgb.gb
```

The stub listens on TCP port 2345 (you can also toggle it from the Tools menu, "Start GDB server"). From a GDB that understands the target, attach to it:

```bash
target remote localhost:2345
```

Now set a breakpoint at any routine from `kgb.sym`. For example, to catch the password encoder (`Make_Password` at `00:0043`):

```bash
break *0x0043
continue
```

When execution stops there you can single-step with `stepi`, inspect registers, and read memory. Because the address is also the file offset, you always know exactly which source byte you are sitting on.

## The memory viewer

Tools -> Memory lets you scroll to any address and watch it live as the game runs. The addresses worth watching are the WRAM state block:

| Address | What to watch |
|---------|---------------|
| `$C0A2` | `wPlayerX` changes as you move |
| `$C0A7` | `wHealth` drops on enemy contact |
| `$C0A8` | `wScore` rises when a bullet kills an enemy |
| `$C0B4` | `wResult`, the demo digest (`$6A` after boot) |
| `$C0B6` | `wPassword`, four bytes (`3A 5D 7A 8D` at new game) |
| `$C0BA` | `wSelfTest`, the password round-trip result (`1`) |

Point the viewer at `$C0A2`, run the ROM, press Right in the window, and you will see the byte count up one per frame until it clamps at 152 -- the live counterpart to the PyBoy probe in Appendix 5.

## Watching the demo digest form

The deterministic demo runs before interactive play. To see it land, set a breakpoint at `Compute_Result` (`00:0466`), which folds the end-state into `wResult`:

```bash
break *0x0466
continue
```

Step through it and watch `$C0B4` settle to `$6A`. If you have patched the ROM and the digest is anything else, mGBA lets you step the exact routine where the end-state diverged. Remember: after any byte patch you must re-run `rgbfix -v kgb.gb`, or mGBA (like PyBoy) will reject the header.

## Try it

Launch mGBA with the GDB stub and break on the collision test:

```bash
mgba -g kgb.gb
```

From GDB: `target remote localhost:2345`, then `break *0x0685` (that is `Boxes_Overlap`), then `continue`. Move the player into an enemy in the mGBA window; execution halts inside the overlap test. Read `$C0A7` before and after you let it run on, and you will see `wHealth` tick down -- the collision path caught in the act.

---
[<- Previous](appendix-5-testing-with-pyboy.md) | [Home](README.md) | [Next ->](appendix-7-the-code-style.md)
