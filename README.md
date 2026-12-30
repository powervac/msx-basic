# MSX BASIC interpreter, open source (MIT)

A free BASIC ROM for MSX computers that runs programs written for **MSX BASIC 1.0**, on an MSX2 for **MSX BASIC 2.0**, on an MSX2+ for **3.0** and on an MSX turbo R for **4.0**. Together with the free [C-BIOS](https://cbios.sourceforge.net) it starts
BASIC programs, cassettes and disks in an emulator **without the original copyrighted ROM**. Written in Z80 assembler, built with the assembler and the linker of SDCC.

- **Author:** [powervac](https://github.com/powervac)
- **Web site:** <https://altcom.cc/msx-basic.html>
- **Licence:** [MIT](LICENSE). Use it in your emulator, firmware, game or distribution, also a commercial one; keep the copyright notice.
- **Ready to use:** [`basic.rom`](basic.rom), 48 KB

| [`examples/demo.bas`](examples/demo.bas) | [`examples/numbers.bas`](examples/numbers.bas) |
|---|---|
| ![SCREEN 2 graphics, sprites and PLAY](docs/msx-basic-demo.png) | ![Decimal numbers with 14 digits](docs/msx-basic-numbers.png) |

[`examples/bench.bas`](examples/bench.bas) measures 28 things (arithmetic, texts, graphics, sprites, SCREEN 5 and 8) and compares time and result with those of an original MSX2 (Philips
NMS 8250, in openMSX). In December 2026 all 28 results were the same, and this BASIC was 1.58 times as fast on average.

## Works like the original firmware, only better

**Everything works as with the original firmware, and it is even better than the original.**

- **It behaves like the original ROM.** Some 600 random programs, 1600 typed lines and 300 pictures were compared with an original MSX2; apart from the last digits of some divisions and functions they were the same. Then came 500 whole programs: see [Tests](#tests).
- **It is faster:** 1.58 times on average in the benchmark, with the same results in all 28 tests, and none of them slower than on the original.
- **It starts more by itself:** programs of MSX-DOS that AUTOEXEC.BAT names run without MSX-DOS.
- **It is free:** open source under the MIT licence, also for commercial products.

The few remaining differences are listed in [What differs from the original](#what-differs-from-the-original).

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
| Command line | screen editor (arrows, INS, DEL, BS, HOME), LIST, NEW, RUN, CONT, DELETE, AUTO, RENUM, LOAD, SAVE, CLOAD, CSAVE, MERGE, FILES, KEY LIST |
| Program | TRON, TROFF, FOR NEXT, IF THEN ELSE, GOTO, GOSUB, RETURN, ON GOTO / GOSUB, ON ERROR, RESUME, ERROR, STOP, END, RUN, CLEAR, DIM, ERASE, SWAP, LET, DATA, READ, RESTORE, DEF FN, DEF USR, DEFINT / SNG / DBL / STR |
| Text and keys | PRINT, PRINT USING, INPUT, LINE INPUT, INPUT$, INKEY$, LOCATE, CLS, WIDTH, TAB, SPC, KEY |
| Graphics | SCREEN 0 to 3, COLOR, PSET, PRESET, LINE, CIRCLE, PAINT, DRAW, POINT, VPOKE, VPEEK, VDP, BASE |
| MSX2 | SCREEN 4 to 8, WIDTH 80, SET PAGE, COLOR=(...), COLOR SPRITE, COPY between screen, arrays and files, logical operations, VDP and BASE with the new numbers, SET ADJUST, SET PROMPT, SET BEEP, SET / GET DATE and TIME |
| MSX2+ | SCREEN 10 to 12, SET SCROLL, VDP(26) to VDP(28), BASE(50) to BASE(64) |
| MSX turbo R | CALL PAUSE, CALL PCMPLAY, CALL PCMREC |
| Sprites | SPRITE$, PUT SPRITE, ON SPRITE |
| Sound | PLAY (three voices, in the background), SOUND, BEEP |
| Events | ON KEY, ON STRIG, ON SPRITE, ON INTERVAL, ON STOP |
| Files | LOAD, SAVE, MERGE, RUN, BLOAD, BSAVE, OPEN FOR INPUT / OUTPUT / APPEND, PRINT #, INPUT #, LINE INPUT #, records with FIELD, LSET, RSET, GET, PUT; EOF, LOC, LOF, CLOSE, KILL, NAME, COPY; DSKI$, DSKO$, CALL FORMAT; on disks and, without records, on cassettes; OPEN "GRP:" for text on graphics |
| Machine | PEEK, POKE, INP, OUT, WAIT, USR, VARPTR, TIME, STICK, STRIG, PAD, PDL |
| Numbers | decimal with 14 or 6 digits, integers; SIN, COS, TAN, ATN, EXP, LOG, SQR, `^`, RND with the sequence of the original |
| Strings | LEFT$, RIGHT$, MID$ (also on the left side), INSTR, STRING$, SPACE$, CHR$, ASC, VAL, STR$, HEX$, OCT$, BIN$, CVI / CVS / CVD, MKI$ / MKS$ / MKD$ |

LPRINT and LLIST print when the machine has a printer. CALL and `_` ask the cartridges.

## How it was written

From published descriptions of the language and of the system variables, and from what programs print on an original MSX. No code of the
original ROM was used, disassembled or copied, and the original ROM is not part of this repository.

## Build

`node src/build.js` with [SDCC](https://sdcc.sourceforge.net) (in PATH, or `SDCC=<folder>`) writes `basic.rom` and `src/symbols.json` (addresses for the
tests). `MAP=<file>` keeps the map of the linker, `V=1` lists the calls between the banks. The list at the end shows how much room is left in every area.

The sources are in `src/`.

| File | Contents |
|---|---|
| `rom.s` | start, search for the slots, calls to the BIOS and between the banks, interrupt, USR |
| `m.inc` | short calls for what is needed everywhere: a character that must or may follow, a byte, a whole number, the BIOS |
| `lib.s` | video memory, registers, small arithmetic for all modules |
| `fast.s` | what runs all the time: names, variables, expressions with whole numbers, LET, NEXT, IF, GOTO, GOSUB, RETURN; unusual cases go on in `expr.s` and `stmt.s` |
| `expr.s` | expressions, variables, arrays, strings and their clean-up |
| `stmt.s` | the statements, errors, events (ON KEY, STRIG, INTERVAL, SPRITE, STOP) |
| `strings.s` | MID$ on the left side, INSTR, INPUT$, LOCATE, VARPTR |
| `bcd.s`, `math.s` | decimal arithmetic: 14 digits, exponent excess 64, in DAC and ARG as on the MSX; SIN, COS, TAN, ATN, EXP, LOG, SQR, `^`, RND |
| `num.s`, `using.s` | numbers to text and back, PRINT USING |
| `edit.s` | the command line: screen editor, storing of lines, LIST, NEW, DELETE, AUTO, RENUM, CONT |
| `tok.s`, `words.h` | a typed line to the short form and back |
| `gfx.s` | PSET, LINE, CIRCLE, PAINT, COPY of pictures, text on graphics, for all screens; the commands of the V9938 |
| `msx2.s` | SCREEN, COLOR, palette, pages, sprites, VPOKE, DRAW, the entries for machine code |
| `sys.s` | VDP(n) and BASE(n), BEEP; MSX2: SET, GET DATE and TIME; MSX2+: SET SCROLL; turbo R: PAUSE, PCMPLAY, PCMREC |
| `more.s` | texts of the errors, function keys, WIDTH, CALL and `_`, CALL FORMAT |
| `play.s`, `music.s` | PLAY and SOUND, numbers and names in the texts of PLAY and DRAW; the part in the interrupt, three voices |
| `file.s` | cassettes, disks (FAT12) and the printer: programs, data files, records, FILES, KILL, NAME, COPY |
| `dos.s`, `boot.s` | the disk functions for machine code, disks that start with their first sector, programs of MSX-DOS |
| `web/font_jp.bin` | Japanese letters of C-BIOS for `japaneseBios` in `web/basic.js`; BSD licence, `web/font_jp-LICENSE.txt` |
| `web/basic.js`, `web/tape.js` | text programs to the short form (also from UTF-8), tapes and disks prepared for this BASIC, and what was written given back |

`basic.rom` has 48 KB: 32 KB for pages 0 and 1 of one slot (page 0 is what everything uses, page 1 is bank A), and 16 KB for page 1 of any other slot (bank B, it begins with the letters
PB). No mapper is needed. A function that the other bank uses, too, has a name with `_` at its end and is called without it: `build.js` makes the jump between the banks. Bank A has calls at the five
addresses that machine code may use, and the code for a jump to 4601h lies there, so its code lies in seven parts; the list `AREAS` in `build.js` has them.

### Slots and memory

Nothing is fixed: at the start the ROM looks where the BIOS, its own banks and the memory lie, also in expanded slots (FFFFh). It needs

- a BIOS that starts cartridges and calls H.STKE after the last of them (C-BIOS does),
- 32 KB of memory in pages 2 and 3; if the slot of page 3 has memory in page 2, too, that is taken, because programs with their own loader expect it,
- 16 KB more in page 2 of any other slot or subslot: the queues of PLAY, the FAT and the buffers of the open files. So programs find the memory of the MSX as
  they expect it. The system variables that programs read with PEEK are at their places (TXTTAB, VARTAB, HIMEM, DAC, JIFFY, ...).

### Disks

When a disk ROM has set the hook H.PHYD, sectors go through PHYDIO (0144h) of the BIOS, and its memory above HIMEM is left alone. Without one the bytes ED FE C9 at
4010h are used, where blueMSX reads and writes the sectors itself. Byte 4020h of the ROM says how to begin: 0 = the first program of the cassette, 1 = AUTOEXEC.BAS of the disk, 2 = the
command line, 3 = the command line on a machine with a disk.

## Use it in an emulator or firmware

1. The BIOS: C-BIOS for the MSX1 (main ROM and logo ROM) or for the MSX2, MSX2+ or turbo R (main ROM, logo ROM and sub ROM), in any slot.
2. The first 32 KB of `basic.rom` at 0000h-7FFFh of another slot.
3. The last 16 KB at 4000h-7FFFh of any other slot or subslot, as a plain ROM.
4. RAM: 32 KB in pages 2 and 3 (or 64 KB), and 16 KB more in page 2 of any other slot. The ROM finds all of it by itself, also in expanded slots.
5. Byte 4020h of the ROM: 0 = start the first program of the cassette, 1 = start AUTOEXEC.BAS of the disk, 2 = no program, only the command line, 3 = the command line on a machine with a disk.
6. C-BIOS 0.23 reports some keys (`; : ' "` and others) as function keys: `cbiosForOurs` in `web/basic.js` repairs that in a copy of its ROM.
7. Programs saved as text need the short form first: `basicTape`, `tapeForOurs` and `diskForOurs` in `web/` do that in JavaScript.

`OUR_MACHINE` (MSX) and `OUR_MACHINE2` (MSX2) in `web/basic.js` are these machines as configurations of blueMSX (it was tested in openMSX, too). To know before you port it:

- Disk sectors go through PHYDIO (0144h) when a disk ROM is there. Without one the bytes `ED FE C9` at 4010h are used, which blueMSX catches. B is the number of sectors, since version 1.8.1 often more than one.
- Cassettes use the BIOS calls TAPION, TAPIN, TAPIOF, TAPOON, TAPOUT and TAPOOF, which blueMSX answers with the `.cas` file.
- The number of interrupts per second is read from the BIOS (bit 7 of 002Bh): 50 and 60 both give PLAY the right tempo.

It is part of the MSX plugin of [Alternate Commander](https://altcom.cc); version 0.1.953 and newer start `.cas` and `.dsk` files with Enter.

## What differs from the original

- Files may be open on two drives at the same time, but not on a third one, and not beside a disk whose FAT has more than 6 sectors. On an MSX, which has no clock, files get the date 1984-01-01. No folders of MSX-DOS 2.
- A file for output is on the disk after CLOSE, END or a new program, as on the original.
- CALL and `_` ask the cartridges as the original does, but only extensions that get along with the BIOS alone work. CALL SYSTEM gives an error without MSX-DOS, as on the original; with it the machine starts anew. CALL FORMAT writes an empty file system on a disk image (360 or 720 KB), it does not magnetize a new disk.
- CMD belongs to programs that set the hook H.CMD, as on the original. A cassette cannot be wound back by a program.
- Machine code that calls the original ROM's own routines for numbers or for BASIC does not work, except the five that new statements need: 4666h CHRGTR, 4C64h FRMEVL, 521Ch GETBYT,
  542Fh (a number up to 65535) and 67D0h FRESTR. A jump to 4601h works, too: BASIC goes on with the text at HL. Calls to the BIOS work.
- Machine code finds the disk functions at F37Dh when the ROM reads the sectors itself: reading and writing in sequence, at random and by blocks, search, delete, rename,
  free room, whole sectors, the console (00h-1Bh, 21h-24h, 26h-28h, 2Fh, 30h). An unknown one answers 0. F341h-F344h hold the slot of the memory.
- A disk may start with its first sector (`boot.s`). The loader finds what the ROM of a disk drive gives: the first 512 bytes of the disk at C000h, C01Eh called twice (the second time with
  the carry flag, HL = F323h, DE = F368h and memory in page 0), F365h-F37Fh, the functions above, sectors at 4010h and PHYDIO, 000Ch, 0014h, 001Ch, 0024h, 0030h, 0038h in memory;
  4022h or RET starts BASIC. Below F380h it has memory up to EB00h. The usual first sector, which only looks for MSXDOS.SYS, is not started: such a disk goes straight to BASIC, or to its programs:
- Programs of MSX-DOS run without MSX-DOS (`dos.s`): on a disk with AUTOEXEC.BAT (and MSXDOS.SYS, or without AUTOEXEC.BAS) its lines are read one by one, NAME.COM is loaded to 0100h
  and finds memory in all four pages (top in 0006h), the functions at 0005h and F37Dh, the calls to other slots, its parameters at 0080h, 005Ch and 006Ch. When it ends, the next line
  follows, then BASIC. Of the commands of DOS only MODE is known. There is no prompt and there are no functions of MSX-DOS 2. MSXDOS.SYS and COMMAND.COM are never read.
- SQR, EXP, SIN, COS, TAN, LOG and `^` are calculated so that they come out as on the original, also where that is less exact: SIN and COS gave the same 14 digits in about 98 of 100
  tries, SQR and 2^x in about 3 of 4, the others in about half. What is left is a difference in the last digits: EXP(1) is 2.7182818284589 here and 2.7182818284588 there.
- The free memory (FRE, and how much a program may take before "Out of memory") differs by some hundred bytes.
- Some lines that the original refuses are taken: a blank behind STRIG or MID$, for example.
- The machine in `web/basic.js` is a European one with 50 interrupts per second. The BASIC itself takes the number from the BIOS (bit 7 of 002Bh), so PLAY has the right tempo
  with 60, too. TIME and ON INTERVAL count interrupts, as on the original.
- CIRCLE with a radius above 8191 draws nothing.
- Speed: 52 small loops (arithmetic, functions, strings, arrays, jumps, text, graphics, sprites, sound) were timed with TIME in December 2026, this ROM in blueMSX and the original MSX BASIC 1.0 in WebMSX, both machines with 50 interrupts per second. 51 of them were faster here, PRINT of numbers took the same time (before version 1.6.5 made it faster). Against an original MSX2 in one and the same emulator (`examples/bench.bas`, 28 tests in openMSX, Philips NMS 8250) all are faster, PRINT 1.64 times; sorting (1.03 times as fast), SPRITE$ and PAINT in SCREEN 5 (1.1) gain little. Shares of the time of the
  original: FOR 0.25 (with a whole-number variable 0.8), whole-number arithmetic 0.6, multiplication and division 0.5 to 0.7, TAN and LOG 0.3, SIN 0.7, GOSUB 0.45, strings 0.7,
  arrays 0.65 to 0.9, LINE 0.9, CIRCLE 0.4, arcs 0.6, PAINT 0.5, PUT SPRITE 0.6. The two emulators are different programs, so take differences of a few percent for nothing.

## Tests

In December 2026 this BASIC was compared with the original of an MSX2 in openMSX: some 600 random programs, 1600 typed lines and 300 pictures of lines, arcs, boxes and PAINT, point by point.
What is left there: the last digits of some divisions and functions.

Then 500 whole programs (games, listings from books, tests) were typed in and run on the original (Philips NMS 8250) and on version 1.8.3, and the program in memory, the errors, the screen,
the printer, the picture and the sprites were compared. 431 were the same. 52 more depend on the clock or on chance: there the original differs from itself, too, when it runs at another
speed. 17 differed: 10 show how much memory is free or what lies in the memory of the system, 2 depend on time, 2 on a last digit, 2 on the queue of PLAY or a record that nobody wrote, and
one has a line with a mistake that is taken here. 444 of them (those without a disk) also ran on an MSX2+ and an MSX turbo R with C-BIOS. `test/msx-original.json` has 424 small programs with what the original printed; the test runs them all.

2000 more programs, most of them from Dutch and Brazilian magazines and disks, were loaded from a disk and run in the same way: with version 1.8.3 1525 were the same, 356 differed where the original
differs from itself, too, and 119 differed (1.8.2: 1525, 356 and 119; 1.8.1: 1529, 353 and 118; 1.8.0: 1521, 356 and 123; 1.7.2, before the change from C to assembler: 1527, 357 and 116). Each of the 119 was looked at. 27 need machine code or data that
are not there and run into memory that nobody has filled; 25 show the machine or its BIOS (slots, mapper, Kanji ROM); 16 show some 230 bytes less of free memory; 10 use routines inside the
original ROM or an error of it; 5 differ in the last digit of a division; 1 is a screen that the test could not read. 35 depend on time, chance
or the moment of a key: for 26 of them that is certain, as the original itself changes with its speed, gives the same at another one, takes TIME for RND or has a cursor that blinks, for 9 it is the most probable reason.
`zerobas` (the BASIC of C-BIOS 0.38) had 1533 the same in the same test, and 423 of the 500.

`node --test test/basic.test.js` checks the converter, runs the arithmetic of the finished ROM on a Z80 against exact results, and types
commands and programs into the whole ROM on a small simulated MSX (`test/msxmachine.js`). Ten programs from public
repositories were compared by eye with an original MSX BASIC 1.0 in WebMSX.

## MSX2

The same ROM works on an MSX (BASIC 1.0), an MSX2 (BASIC 2.0) and newer ones: it looks at the byte 002Dh of the BIOS. On an MSX the words of BASIC 2.0 give an
"Illegal function call". The page of `web/basic.js` takes an MSX2 for the command line without a program and when a program has SCREEN 4 to 8, SET, COLOR= or COLOR SPRITE, COPY (,
WIDTH above 40 or VDP(9) and more (`wantsMsx2` in `web/basic.js`); also for a disk that starts from its first sector or with AUTOEXEC.BAT, and for one with a BASIC program that has "MSX2"
in its text (`startsItself`, `diskWantsMsx2`). All other programs run on an MSX as before. Machine code itself is not looked at: a program in BASIC that only loads such code for the MSX2 and
does not say so gets an MSX.

What there is: SCREEN 0 to 8 with WIDTH up to 80, SET PAGE, COLOR=(...), COLOR=NEW, COLOR=RESTORE, COLOR SPRITE and COLOR SPRITE$, the logical operations (AND, OR, XOR, PSET,
PRESET and the same with T) behind PSET, PRESET, LINE and COPY and for PRINT #, COPY between the screen, its pages, arrays and files in all forms, VDP(n) and BASE(n) with the new
numbers, VPEEK and VPOKE in the page that is drawn to, SET ADJUST, SET and GET DATE and TIME.

What differs:

- SET PROMPT and SET BEEP are kept in the memory of the clock as on an original. SET SCREEN, TITLE, PASSWORD and VIDEO are read and checked, but do nothing. There is no memory disk (CALL MEMINI) and no text of a second character set (Kanji).
- Checked against an original MSX2 in WebMSX, in December 2026: twelve pictures point by point (the tests have their numbers), 84 statements for their errors in SCREEN 2 to 8, the files and
  arrays of COPY byte by byte.
- Speed: 14 small loops in SCREEN 5, both BASICs in the same emulator (WebMSX, 50 interrupts per second), December 2026. None is slower than the original. Shares of its time: PSET, LINE and
  POINT 0.5, boxes 0.7, filled boxes 0.25, CIRCLE 0.65, PAINT 0.9, PRINT # 0.85, PUT SPRITE 0.7, COPY from the screen into an array 0.4, from an array 0.9, from screen to screen 1.0.

## MSX2+ and MSX turbo R

On an MSX2+ (002Dh = 2) and an MSX turbo R (002Dh = 3) the same ROM knows the new words of BASIC 3.0 and 4.0. They were written from what a Panasonic FS-A1WSX (MSX2+), FS-A1ST and
FS-A1GT (turbo R) do in openMSX; the ROMs of these machines were only run.

- SCREEN 10, 11 and 12, with the change between them that keeps the picture. In SCREEN 10 a point has a colour of 0 to 15 and leaves the bits of its neighbours alone; SCREEN 11 and 12 take
  whole bytes, as SCREEN 8.
- SET SCROLL x, y, mask, pages. Registers 25 to 27 as VDP(26) to VDP(28), BASE(50) to BASE(64).
- CALL PAUSE(milliseconds), CALL PCMPLAY and CALL PCMREC with arrays, addresses and the video memory. The BIOS of the turbo R makes the sound. As there, CLOAD, CSAVE and MOTOR are a
  syntax error on the turbo R: it has no recorder.

What is missing: CALL KANJI and the other Kanji statements, CALL MUSIC and the FM sound (MSX-MUSIC): both are a syntax error, because their ROMs go on in the BASIC of the
machine and not in this one. Also missing are the disk functions of MSX-DOS 2, and CALL SYSTEM. CHGCPU and GETCPU are not words
of the original either. BASIC does not switch the processor: it runs with the one that the BIOS has started. Tested in openMSX only, with C-BIOS 0.38 as the BIOS, not on a real machine.
The page of `web/basic.js` has no MSX2+ and no turbo R.

## Licence and author

MIT, Copyright (c) 2026 [powervac](https://github.com/powervac). Site: <https://altcom.cc>. To cite it, see `CITATION.cff`.
`web/font_jp.bin` alone comes from C-BIOS and has its BSD licence: `web/font_jp-LICENSE.txt`.

MSX is a trademark of its owner. This project is independent of the owners of MSX and of the original MSX BASIC.
