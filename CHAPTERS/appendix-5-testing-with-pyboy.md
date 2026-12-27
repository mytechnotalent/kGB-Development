# Appendix 5 - Testing with PyBoy

This appendix shows how to drive the ROM headless in PyBoy and read its memory to verify the game behaves exactly as it should.

PyBoy is a Game Boy emulator written in Python. Its superpower for us is that it runs with no window at all and lets a script tick the machine frame by frame and read any byte of memory. That turns "does the game work?" into a set of assertions a computer can check. The whole kGB test suite is one Python file, `test/check.py`, and `make test` runs it.

## Booting headless

You create a `PyBoy` with `window="null"` and advance it with `tick()`. The DMG boot ROM scrolls its logo first; cartridge code at `$0100` does not run until frame 64. To be safe the harness ticks 300 frames before reading anything:

```python
from pyboy import PyBoy
ROM = "kgb.gb"
BOOT_FRAMES = 300  # DMG boot logo ends ~frame 64; 300 is safe

def boot(rom=ROM, frames=BOOT_FRAMES):
    pb = PyBoy(rom, window="null")
    for _ in range(frames):
        pb.tick()
    return pb
```

After 300 frames the game has booted, run its self-checks and settled into a stable state. Reading memory before that point gives you garbage from a half-initialized machine.

## Reading memory

Once booted, `pb.memory[addr]` returns the byte at any address. Older PyBoy versions used `pb.get_memory_value(addr)`; the harness tries the modern form first and falls back:

```python
def read(pb, addr):
    try:
        return pb.memory[addr]
    except Exception:
        return pb.get_memory_value(addr)
```

Every WRAM symbol from Appendix 4 is readable this way. `read(pb, 0xC0A9)` is `wLevel`; `read(pb, 0xC0B4)` is the demo digest `wResult`.

## Pressing buttons

For input-driven checks, `pb.button_press(name)` holds a key and `pb.button_release(name)` lets go; you tick a few frames between so `Read_Input` sees the change. The names are `"up"`, `"down"`, `"left"`, `"right"`, `"a"`, `"b"`, `"start"` and `"select"`. Holding Right for a few frames makes `wInput` read `0x10` (`PADF_RIGHT`).

## The golden values

`check.py` asserts every value the courses rely on. These are the verified golden numbers, read after 300 frames:

| Check | Address | Expected |
|-------|---------|----------|
| `rLCDC` | `$FF40` | `$93` |
| `rBGP` | `$FF47` | `$E4` |
| `rOBP0` | `$FF48` | `$E4` |
| `rIE` | `$FFFF` | `$01` |
| `wPlayerX` | `$C0A2` | 80 |
| `wPlayerY` | `$C0A3` | 72 |
| `wHealth` | `$C0A7` | 100 |
| `wScore` | `$C0A8` | 0 |
| `wLevel` | `$C0A9` | 1 |
| `wSelfTest` | `$C0BA` | 1 |
| `wResult` (demo digest) | `$C0B4` | `$6A` |
| `wPassword` | `$C0B6`..`$C0B9` | `3A 5D 7A 8D` |
| HUD 'L' tile | `$9800` | 26 |
| HUD level digit | `$9801` | 17 |
| HUD 'S' tile | `$9803` | 27 |
| HUD 'H' tile | `$9808` | 28 |

The password check does not hard-code `3A 5D 7A 8D`; it recomputes the encoder in Python and compares, which proves the ROM's encoder and the reference encoder agree:

```python
def make_password(level, score, health):
    k0, k1, k2, k3 = 0x3B, 0x5D, 0x1E, 0x7C
    p0 = level ^ k0
    p1 = score ^ k1
    p2 = health ^ k2
    p3 = (p0 + p1 + p2 + k3) & 0xFF
    return [p0, p1, p2, p3]
```

## Proving determinism

The demo digest `wResult` is the measurement backbone of both courses: a one-byte additive fold of the end-state after the scripted demo runs. It is fully deterministic, so two fresh boots must agree:

```python
a = read(boot(), 0xC0B4)
b = read(boot(), 0xC0B4)
expect("demo determinism", a, b)
```

Both read `$6A` on a clean ROM. The digest is sensitive to any change that touches the simulation: reseeding the RNG with `$1234` instead of `$ACE1` moves it to `$3E`, and editing level 1's spawn table moves it to `$E4`. That sensitivity is the point -- it catches a regression that a screenshot never would.

## Try it

Build and run the whole harness:

```bash
./build.sh && python3 test/check.py
```

Every line should read `PASS`, ending in `All checks passed.` and exit code 0. If `pyboy` is not installed, the harness prints `pyboy is not installed. Run: pip install pyboy` and exits 2.

---
[<- Previous](appendix-4-the-game-boy-memory-map.md) | [Home](README.md) | [Next ->](appendix-6-debugging-with-mgba.md)
