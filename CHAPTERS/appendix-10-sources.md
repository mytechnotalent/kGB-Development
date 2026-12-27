# Appendix 10 - Sources

This appendix lists the references this book is built on, so you can check any claim at its source.

kGB is built from first principles, but it stands on a well-documented platform. The references below are the ones the book drew on and the ones you should reach for when you push past what is covered here. Every address, constant and golden value in the book was verified against the built ROM running headless in PyBoy, and collected in the project's authoritative facts file.

## Hardware

- **Pan Docs** -- the community's authoritative Game Boy hardware reference: the CPU, PPU, memory map, registers and timing. <https://gbdev.io/pandocs/>
- **gbdev community** -- the broader hub of Game Boy development documentation and tooling. <https://gbdev.io/>
- **Sharp SM83** -- the Game Boy CPU; its instruction set, flags and timing are documented in Pan Docs and summarized for kGB's subset in Appendix 1.

## Toolchain

- **RGBDS** -- the assembler suite (`rgbasm`, `rgblink`, `rgbfix`) and its reference manuals. kGB was built with v1.0.4 or newer. <https://rgbds.gbdev.io>

## Emulators and testing

- **PyBoy** -- the Python Game Boy emulator used as kGB's headless check harness (`window="null"`). <https://github.com/Baekalfen/PyBoy>
- **mGBA** -- the accurate emulator with a debugger, memory viewer and GDB stub used for interactive debugging (v0.10.5). <https://mgba.io>

## The project itself

- **kGB source** -- the `src/` directory is the final authority on how the game works; every routine quoted in the book is quoted verbatim from it.
- **Verified golden values** -- the addresses, constants and digests used throughout (for example `wResult = $6A`, the new-game password `3A 5D 7A 8D`, `wSelfTest = 1`) were all confirmed against the built ROM in PyBoy, and the test harness in `test/check.py` re-checks them on every build.
- **Companion course** -- the reverse-engineering course that takes the finished ROM apart. <https://github.com/mytechnotalent/kGB-Hacking>

---
[<- Previous](appendix-9-glossary.md) | [Home](README.md)
