<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
  <img src="docs/readme/banner-light.svg" alt="MTV Music Generator 2. Demo, Europe. Its developers still speak in it. With the share of its functions and code matched so far." width="100%">
</picture>

<div align="center">

*A byte-matching decompilation of the demo of MTV Music Generator 2 (Europe)*<br>
*(PlayStation 2): C that the original compiler turns back*<br>
*into the game's own instructions, function by function.*

</div>

<div align="center">

<sub>[status](docs/status.svg) &nbsp;·&nbsp; [what the code revealed](NOTES.md) &nbsp;·&nbsp; [which C gives which code](docs/idioms.md) &nbsp;·&nbsp; [the source rules](AGENTS.md)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-how-it-works-dark.svg">
  <img src="docs/readme/heading-how-it-works-light.svg" alt="How it works" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/how-it-works-dark.svg">
  <img src="docs/readme/how-it-works-light.svg" alt="The source in src/ is compiled again with the original compiler and options, and compared with the original, function by function." width="100%">
</picture>

A byte-matching decompilation of the **demo of MTV Music Generator 2 (Europe)**, PlayStation 2. It is on the disc of the Official PlayStation 2 Magazine Demo 22 (SCED-50744), as `SLES_501.82`. Its source started as that of the finished
full version (https://github.com/Byrgenwerth-Labs/mtv-music-generator-2-europe-decomp), whose executable has the same name. There is an American one, too (https://github.com/Byrgenwerth-Labs/mtv-music-generator-2-decomp).
46 of the demo's 49 source files were built unoptimised, and all with debug info, so types, names, source files and lines are the originals.

**Progress: done.** All 1,236 functions of the program's own code (843,760 bytes, 49 files) compile to the original's bytes.

NOTES.md says what differs from the full version, how the compiler settings were tested, which odd forms the source has and why, and what isn't known.

<a id="setup"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-setup-dark.svg">
  <img src="docs/readme/heading-setup-light.svg" alt="Setup" width="100%">
</picture>

1. Put the disc's `SLES_501.82` (5,997,341 bytes) in `orig/`. SHA-1: `acf22b7b9d6ac838bf6cf7c915b67f8b2b85b1de`. The full version's file of the same name is another one:
   `108ce236432d7a5c9552f727686eb6280ad934f8`. With that one in `orig/full/`, `near` can compare the two; nothing else needs it.
2. Get `ee-gcc2.9-991111` and `ee-gcc2.9-990721` from [decompme/compilers](https://github.com/decompme/compilers), each in a folder of its name under `~/ps2-compilers`. For another place, change "compilers" in
   `config/toolchain.json`, or set `HH_COMPILERS` in both Windows and WSL. They are Linux programs. The scripts are written for Windows and run them in WSL; plain Linux isn't tested.
3. `python tools/extract.py`, then `python tools/build.py --types`: all 2,271 layout checks must pass.
4. Build the C tools with the host `gcc` in WSL: `wsl.exe -e make -C tools`. They go to `build/bin/`.
5. `python tools/compare.py` must say `1236 of 1236 functions match`, and `wsl.exe -e build/bin/rules` must report 0 [match] findings.

You need Python 3.9 or later. `pip install capstone` adds instruction text to the listings.

<a id="working-on-a-function"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-working-dark.svg">
  <img src="docs/readme/heading-working-light.svg" alt="Working on a function" width="100%">
</picture>

```
python tools/show.py check_dongle                       # prototype, locals, original source lines and instructions with names
python tools/show.py autogen.c                          # a file's variables and functions, in order
python tools/compare.py                                 # the gate: build what changed and compare everything
```

The C tools run in WSL. From PowerShell, put `wsl.exe -e` in front:

```
build/bin/match check_dongle                            # compile, compare, and show what differs by statement (-a: every instruction)
build/bin/match autogen.c                               # one line for each function in the file
build/bin/near check_dongle                             # near-twins in this program, and in the releases of tools/near.conf
build/bin/rules                                         # check src/ against the source rules (exit code 1: a [match] rule is broken)
build/bin/draft check_dongle                            # a first draft in C; also FILE.c, or all -o DIR
```

- Below a MATCH, `structure:` means that the bytes are right but the original may have been written in another form.
- `CONSTANTS` lines, only from `compare.py`, are about the constants of a file as a whole.
- In a draft, `??` marks something it doesn't express. `bash tools/draft_measure.sh`, from Git Bash, drafts everything and prints the score.
- To use another source folder: `match -s DIR`; `HH_SRC` for `near` and `rules`; `HH_SRC` and `HH_BUILD` for `compare.py`. `HH_JOBS` is the number of files that are compiled at once.

A function counts as matched when its length and every instruction are identical, every address points at the same function, variable or constant as in the original, and it declares
the same static variables. It must also pass the [match] rules (`rules`); until then it is MATCH-PENDING.

<table>
<tr>
<td>
<details>
<summary><b>The progress map</b></summary>

<img src="docs/status.svg" alt="Progress map" width="780">

<sub>Left: every function in address order; green is matched, yellow-green is open. Right: every source file, sized by its functions, filled from the bottom with its matched share. `python tools/status_chart.py` redraws it from `config/functions.csv` and `notes/open/`. `python tools/progress_report.py FILE` writes an objdiff report for [ByteMatch](https://bytematch.dev); it counts every function, the libraries included.</sub>

<!-- status:figures -->1,236 of 1,236 functions matched (100%), 843,760 of 843,760 bytes (100%).

<!-- whole:figures -->With the libraries that the program contains: 1,922 of 2,102 functions (91.44%), 958,076 of 1,000,924 bytes (95.72%). [ByteMatch](https://bytematch.dev/Byrgenwerth-Labs/mtv-music-generator-2-demo-decomp) shows these.

<!-- linked:figures -->Linked: 26 of 49 files, 196,484 of 843,760 bytes (23.29%), come out of the linker as they are in the original, with their constants and variables. [`config/linked.csv`](config/linked.csv) says why the others don't yet: a function is open, or variables stand in another order. `python tools/link.py --write` repeats it, after `tools/compare.py`. What this project doesn't have is known to the linker only by its address.

</details>
<details>
<summary><b>What is missing</b></summary>

The map and the first line of figures count the code of `src/`: 843,760 of the 1,006,036 bytes of code in the executable (84%). The rest isn't here:

| What | Functions | Bytes | |
|---|---|---|---|
| Libraries that come with the tools: Sony's, the C library, GCC's | 130 | 24,220 | part of every PS2 game |
| Without a name: the space between functions, and small pieces of the libraries |  | 3,856 |  |

More of the program's code is in [`named/`](named), compared by the functions' names alone, because it has no debug info or isn't the studio's: those parts of Sony's libraries, of the C library (newlib) and of GCC's own functions that are solved in one of these projects and have exactly the same instructions here (`named/shared/`). Of its 736 functions 686 match (114,316 bytes), with everything they refer to; 50 still differ. `python tools/named.py` compiles and compares them, and [`config/named.csv`](config/named.csv) lists each with its state. These are first versions; the names of types, members, parameters and of some files are ours. The map doesn't count them; the figures with the libraries do. newlib and GCC's library are other people's work under their own licences: `named/shared/newlib/COPYING.NEWLIB`, `named/shared/newlib/COPYING.GCC` and the heads of the files.

[`config/left_out.csv`](config/left_out.csv) names every function of it.

**Before any code is left out of this project, for whatever reason, the project's owner has to be asked.** That goes for people and for AI agents alike.

</details>
<details>
<summary><b>Compiler</b></summary>

| | |
|---|---|
| Compiler, assembler | Sony `ee-gcc 2.9-991111`, C |
| Flags | `-O0 -g -G8 -fno-common`; assembler `-g -G8` |
| `render.c`, `rendfunc.c`, `file.c` | `ee-gcc 2.9-990721` ("optcc" in `config/toolchain.json`), and `-O2` in place of `-O0` ("optimised") |
| these three and `main.c` | `-G0` in place of `-G8`, for the assembler, too ("nosmall") |

2.9-991111 is the closest release that is available for the other 46 files, not the exact one: one setting stands in for a difference, `"ints": "call"`. The older compiler is used as it is. NOTES.md, "The compiler", has the
evidence from this program.

</details>
<details>
<summary><b>Layout</b></summary>

| Path | |
|---|---|
| `src/` | the decompiled C, in one folder like the original's `C:\demodisc` |
| `include/types.h`, `functions.h`, `globals.h` | generated from the debug info; don't edit |
| `include/library.h` | the library functions that the program calls, and our macros. Written by hand |
| `config/` | the compiler settings, and generated lists of functions, variables and symbols |
| `tools/` | extraction, build, comparison, drafts and the rule checker. `tools/game.h` and the top of `tools/stabs.py` have what is particular to this program |
| `docs/idioms.md` | which C gives which instructions |
| `NOTES.md`, `AGENTS.md` | what is known and what isn't; the source rules |

</details>
<details>
<summary><b>Is the comparison to be trusted?</b></summary>

`build/bin/mutate` plants a mistake in the matching functions and compares again. Two rounds on the finished source (2026-12-25) planted 2,132 mistakes, and 1,836 of them compiled. 1,828 were noticed. The other 8 were read, and none is
a hole: five compile to the same code, and three make a local buffer one byte longer, on the same stack.

The self-tests of the tools are in [Hard Hitter Tennis](https://github.com/Byrgenwerth-Labs/hard-hitter-tennis-decomp), where the tools come from.

</details>
<details>
<summary><b>Not done yet</b></summary>

- The program was never run for this project. What the comments say about it comes from reading the code.
- There is no link step: functions are compared one by one, and no complete executable is built.
- Many offsets and counts are still plain numbers: the debug info has no names for constants.
- A few locals of the three optimised files have names of ours, because the debug info doesn't list them. They are marked `our name`.

</details>
<details>
<summary><b>Licence</b></summary>

The project's own work is dedicated to the public domain under [CC0 1.0](LICENSE). That isn't every file: [LICENSE](LICENSE) names what it doesn't cover, among it code and libraries by others, which keep their own licences (some the GNU General Public License), the pictures of this page, and the game itself.

</details>
<details>
<summary><b>Disclaimer</b></summary>

No executable, picture, sound or other file of the demo is in this repository, and neither is a compiler. You need your own copy of the disc. The texts that stand in the program's code are here, because the
source doesn't match without them: the developers' messages and some of the screens. They belong to their owners. This is an unofficial project, not connected with the game's developer or publishers, nor with the magazine.

Rights holders who have a concern about this repository can write to the e-mail address on
[the organization's GitHub profile](https://github.com/Byrgenwerth-Labs).

</details>
</td>
</tr>
</table>
