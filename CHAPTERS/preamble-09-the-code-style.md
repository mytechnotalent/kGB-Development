# Preamble 9 - The Code Style

By the end of this preamble you will know the strict file-header, Doxygen and naming conventions every kGB source file follows, so your code reads like the rest of the engine.

Assembly is unforgiving to read. There are no types to lean on, no function signatures, no scoping to tell you where one idea ends and the next begins. A consistent house style is therefore not decoration in a project like this; it is the only thing that keeps a thousand lines of `ld` and `jr` legible. kGB holds to a strict style in all 18 of its `.asm` modules and both `.inc` files, and this preamble lays it out so that every file you write from Chapter 1 onward matches. The rules fall into three groups: the file header, the routine documentation, and the naming.

## The file header

Every source file opens with the same banner comment, giving the file its name, a short description of its job, and authorship with creation and update dates. Here is the top of `math.asm`, verbatim:

```asm
;
; FILE: math.asm
;
; DESCRIPTION:
; kGB collision helper. Tests whether two entity boxes overlap, used for
; bullet-enemy hits and enemy-player contact.
;
; AUTHOR: Kevin Thomas
; CREATION DATE: December 27, 2026
; UPDATE DATE: December 27, 2026
;
```

The fields are always in this order and always present. `FILE` repeats the filename so a printout or a snippet is self-identifying. `DESCRIPTION` is one or two sentences on what the whole module does, not how. `AUTHOR`, `CREATION DATE` and `UPDATE DATE` close the banner. Comment lines use a single `;` with one space, and blank-looking separator lines are a bare `;`. After the banner come the `INCLUDE` lines the module needs and then its `SECTION` declaration.

## Doxygen-style routine comments

Every routine is introduced by a documentation block in the Doxygen style, adapted to assembly. It uses `@brief`, `@details`, `@param` and `@retval` tags so that a reader knows a routine's contract, what it reads and what it leaves behind, before reading a single instruction. `Boxes_Overlap` carries a complete example:

```asm
;
; @brief   Tests whether two 8x8 boxes overlap.
;
; @details Computes the absolute distance on each axis between (b,c) and
;          (d,e). If both distances are below HIT_RANGE the boxes overlap and
;          carry is set, otherwise carry is cleared.
;
; @param   b   first box X
; @param   c   first box Y
; @param   d   second box X
; @param   e   second box Y
; @retval  cf  set when the boxes overlap
;
Boxes_Overlap::
```

`@brief` is the one-line summary. `@details` explains the method in prose. `@param` lists each input and the register or memory it arrives in; a routine that takes nothing writes `@param None`. `@retval` states what comes back, which in SM83 is usually a register or, as here, a flag: `cf` for the carry flag. This is how kGB documents calling conventions when the language itself cannot. The tags line up in a neat column so the block scans at a glance.

## Naming and labels

Routine names are capitalised words joined by underscores: `Boxes_Overlap`, `Make_Password`, `Update_Player`. A name that another module may call is exported by writing a double colon after it, `Boxes_Overlap::`; a plain single colon would keep it private to the file. Inside a routine, the steps are marked with local labels that begin with a dot and repeat the routine name as a prefix:

```asm
Boxes_Overlap::
.Boxes_Overlap_X:
  ...
.Boxes_Overlap_X_Test:
  ...
.Boxes_Overlap_Y:
```

The leading dot makes a label local, scoped to the routine it sits under, so `.Boxes_Overlap_Y` in one routine never clashes with a similarly named label in another. Prefixing each local label with its routine name is a kGB convention that makes jump targets self-describing even when read far from their definition. Every instruction carries one aligned trailing comment that says what the line accomplishes in plain words, never a mechanical restatement of the opcode.

Data names wear a prefix that tells you where they live. Work-RAM variables start with `w`, as in `wPlayerX` and `wScore`; high-RAM locations start with `h`, as in `hOAMDMA`; hardware registers start with `r`, as in `rLCDC` and `rDMA`. Bit-flag constants are grouped by a shared prefix and an `F`: the joypad bits are `PADF_RIGHT`, `PADF_A` and so on, and the LCD control bits are `LCDCF_ON`, `LCDCF_BG8000`. Plain numeric constants are ordinary capitalised names like `HIT_RANGE` or `PLAYER_X0`. All of them are introduced with `DEF name EQU value` in an `.inc` file, so each magic number is written down in exactly one place and referred to by name everywhere else.

Hold to these three groups, the banner header, the Doxygen routine block, and the prefix-based naming, and a new module drops into the engine looking like it was always there. The style is strict on purpose: it is what lets you read `password.asm` months later and still know, from the comments alone, exactly what each routine promises.

## Try it

Check that the house style is applied uniformly across the source tree. First confirm every file carries the banner header:

```bash
grep -l '; FILE:' src/*.asm src/*.inc | wc -l
```

There are 18 `.asm` modules and 2 `.inc` files, so you should see every one accounted for:

```bash
      20
```

Now count the documented routines in one module. `password.asm` defines three public routines, `Make_Password`, `Check_Password` and `Verify_Password`, each with its own `@brief`:

```bash
grep -c '@brief' src/password.asm
```

```bash
3
```

Three `@brief` tags for three routines: the documentation and the code are in lockstep. Open `src/math.asm` and read its first eleven lines and you will see the exact banner printed in this chapter. The style is not aspirational; it is already true of every byte of source in the project, and keeping it that way is your job as you build the engine up.

---
[<- Previous](preamble-08-interrupts-and-the-game-loop.md) | [Home](README.md) | [Next ->](chapter-01-the-project-skeleton.md)
