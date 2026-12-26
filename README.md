# MSX BASIC interpreter, open source (MIT)

A free BASIC ROM for MSX computers that runs programs written for **MSX BASIC 1.0**. Together with the free [C-BIOS](https://cbios.sourceforge.net) it starts
BASIC programs, cassettes and disks in an emulator **without the original copyrighted ROM**. Written in C and Z80 assembler, built with SDCC.

- **Author:** [powervac](https://github.com/powervac)
- **Web site:** <https://altcom.cc/msx-basic.html>
- **Licence:** [MIT](LICENSE). Use it in your emulator, firmware, game or distribution, also a commercial one; keep the copyright notice.
- **Ready to use:** [`basic.rom`](basic.rom), 48 KB

| [`examples/demo.bas`](examples/demo.bas) | [`examples/numbers.bas`](examples/numbers.bas) |
|---|---|
| ![SCREEN 2 graphics, sprites and PLAY](docs/msx-basic-demo.png) | ![Decimal numbers with 14 digits](docs/msx-basic-numbers.png) |

## Why it was made

The original MSX BASIC was written by Microsoft and is protected by copyright. Its ROM may not be passed on without permission: a project that ships it with
an emulator, a device or a game collection risks a takedown notice or a legal claim. So emulators either leave the ROM out and ask the user to find it, or
take that risk. C-BIOS solved this for cartridges, but not for programs in BASIC.

This interpreter closes the gap. Its code is its own and its licence is open, so you may

- put it into an emulator, firmware, a hardware clone, a game or a Linux distribution;
- change it, and publish the changes or keep them to yourself;
- sell the product that contains it, with no fee and no permission to ask for.

The only condition of the MIT licence is to keep the copyright notice and the licence text.

## What it can do

| Group | Words |
|---|---|
| Command line | screen editor (arrows, INS, DEL, BS, HOME), LIST, NEW, RUN, CONT, DELETE, AUTO, RENUM, LOAD, CLOAD, FILES, KEY LIST |
| Program | FOR NEXT, IF THEN ELSE, GOTO, GOSUB, RETURN, ON GOTO / GOSUB, ON ERROR, RESUME, ERROR, STOP, END, RUN, CLEAR, DIM, ERASE, SWAP, LET, DATA, READ, RESTORE, DEF FN, DEF USR, DEFINT / SNG / DBL / STR |
| Text and keys | PRINT, PRINT USING, INPUT, LINE INPUT, INPUT$, INKEY$, LOCATE, CLS, WIDTH, TAB, SPC, KEY |
| Graphics | SCREEN 0 to 3, COLOR, PSET, PRESET, LINE, CIRCLE, PAINT, DRAW, POINT, VPOKE, VPEEK, VDP, BASE |
| Sprites | SPRITE$, PUT SPRITE, ON SPRITE |
| Sound | PLAY (three voices, in the background), SOUND, BEEP |
| Events | ON KEY, ON STRIG, ON SPRITE, ON INTERVAL, ON STOP |
| Files | LOAD, RUN, BLOAD, OPEN FOR INPUT, INPUT #, LINE INPUT #, EOF, CLOSE; OPEN "GRP:" for text on graphics |
| Machine | PEEK, POKE, INP, OUT, WAIT, USR, VARPTR, TIME, STICK, STRIG, PAD, PDL |
| Numbers | decimal with 14 or 6 digits, integers; SIN, COS, TAN, ATN, EXP, LOG, SQR, `^`, RND with the sequence of the original |
| Strings | LEFT$, RIGHT$, MID$ (also on the left side), INSTR, STRING$, SPACE$, CHR$, ASC, VAL, STR$, HEX$, OCT$, BIN$, CVI / CVS / CVD, MKI$ / MKS$ / MKD$ |

LLIST, MOTOR, TRON and TROFF are accepted and do nothing, LPRINT prints nowhere.

## How it was written

From published descriptions of the language and of the system variables, and from what programs print on an original MSX. No code of the
original ROM was used, disassembled or copied, and the original ROM is not part of this repository.

## Build

`node src/build.js` with [SDCC](https://sdcc.sourceforge.net) (in PATH, or `SDCC=<folder>`) writes `basic.rom` and `src/symbols.json` (addresses for the
tests). `FAST=1` optimises less, `MAP=<file>` keeps the map of the linker. The list at the end shows how much room is left in every area.

The sources are in `src/`.

| File | Contents |
|---|---|
| `rom.s` | start, calls to the BIOS and between the banks, interrupt |
| `bcd.s` | decimal arithmetic: 14 digits, exponent excess 64, in DAC and ARG as on the MSX |
| `math.c` | SIN, COS, TAN, ATN, EXP, LOG, SQR, `^`, RND |
| `num.c`, `using.c` | numbers to text and back, PRINT USING |
| `expr.c` | expressions, variables, arrays, strings and their clean-up |
| `stmt.c` | the statements, errors, events (ON KEY, STRIG, INTERVAL, SPRITE, STOP) |
| `edit.c` | the command line: screen editor, storing of lines, LIST, NEW, DELETE, AUTO, RENUM, CONT |
| `tok.c`, `words.h` | a typed line to the short form and back |
| `gfx.c`, `video.s` | LINE, CIRCLE, PAINT, DRAW, sprites |
| `music.c` | PLAY in the background, three voices |
| `file.c` | cassettes and disks (FAT12, reading) |
| `web/basic.js`, `web/tape.js` | text programs to the short form (also from UTF-8), tapes and disks prepared for this BASIC |

The ROM has 48 KB: 32 KB in slot 2 and a second bank in page 1 of slot 1. PLAY keeps its queues in 16 KB of memory of its own in slot 2, so that programs
find the memory of the MSX as they expect it. The system variables that programs read with PEEK are at their places (TXTTAB, VARTAB, HIMEM, DAC, JIFFY, ...).

## Use it in an emulator or firmware

1. Slot 0: C-BIOS for the MSX1 (main ROM and logo ROM).
2. Slot 2, 0000h-7FFFh: the first 32 KB of `basic.rom`. Slot 2, 8000h-BFFFh: 16 KB of RAM (the queues of PLAY).
3. Slot 1, 4000h-7FFFh: the last 16 KB of `basic.rom`.
4. Slot 3: 64 KB of RAM.
5. Byte 4020h of the ROM: 0 = start the first program of the cassette, 1 = start AUTOEXEC.BAS of the disk, 2 = no program, only the command line.
6. C-BIOS 0.23 reports some keys (`; : ' "` and others) as function keys: `cbiosForOurs` in `web/basic.js` repairs that in a copy of its ROM.
7. Programs saved as text need the short form first: `basicTape`, `tapeForOurs` and `diskForOurs` in `web/` do that in JavaScript.

`OUR_MACHINE` in `web/basic.js` is this machine as a configuration of blueMSX, the only emulator it was tested in. To know before you port it:

- The slot numbers are fixed (`rom.s` writes FAh and similar values to port A8h).
- Disk sectors are read through the bytes `ED FE C9` at 4010h, which blueMSX catches. Elsewhere this has to become a call to a disk ROM or your own hook.
- Cassettes are read through the BIOS calls TAPION, TAPIN and TAPIOF, which blueMSX answers from the `.cas` file.
- It has never run on a real MSX.

It is part of the MSX plugin of [Alternate Commander](https://altcom.cc); version 0.1.953 and newer start `.cas` and `.dsk` files with Enter.

## What differs from the original

- SAVE, CSAVE and MERGE are missing.
- Files can only be read, one at a time, and only from a disk. Missing: FIELD, GET, PUT for files, BSAVE, CALL, data files on cassettes.
- Machine code that calls the original ROM's own routines for numbers or for BASIC does not work. Calls to the BIOS do.
- EXP(1), TAN(1) and SQR(2) differ from the original in the 14th digit. A single-precision 999999.5 is printed as 1000000 (the original prints 100000, a known mistake).
- The machine is a European one with 50 pictures per second.
- Speed compared with an original (measured in December 2026): loops with whole numbers take about 1.6 times as long, arithmetic and GOSUB 1.4 to 1.5
  times, strings 1.3 times, PRINT and LINE about the same; loops with fractions, SIN, SQR, CIRCLE and PAINT are faster.

## Tests

`node --test test/basic.test.js` checks the converter, runs the arithmetic of the finished ROM on a Z80 against exact results, and types
commands and programs into the whole ROM on a small simulated MSX (`test/msxmachine.js`). Ten programs from public
repositories were compared by eye with an original MSX BASIC 1.0 in WebMSX.

## Later: BASIC 2.0 (MSX2)

Not started. It needs SCREEN 4 to 8, COPY for pictures, SET PAGE and SET SCROLL, COLOR=(...), VDP with the new registers, SET and GET DATE / TIME, SET BEEP,
PROMPT, SCREEN, TITLE and PASSWORD. BASIC 3.0 and 4.0 (MSX2+, turbo R: SCREEN 10 to 12, CHGCPU, GETCPU, PCMPLAY, PCMREC) are not planned.

## Licence and author

MIT, Copyright (c) 2026 [powervac](https://github.com/powervac). Site: <https://altcom.cc>. To cite it, see `CITATION.cff`.

MSX is a trademark of its owner. This project is independent of the owners of MSX and of the original MSX BASIC.
