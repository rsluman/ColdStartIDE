# Cold Start IDE 0.2: product requirements

Status: draft, not yet approved. Date: 28 December 2026. Owner: Roelf Sluman.

## Summary

Version 0.2 adds our own assembler: a command-line program that understands the syntax of Kick Assembler, ACME and 64tass. It works on its own in a terminal, and Cold Start IDE calls it to build a project. With it, you no longer need Java or Kick Assembler for most projects.

**The release is a success if** the same source gives exactly the same bytes in our assembler and in the original, for every program in the test set.

In the app it is called Cold Start Assembler. The working name of the command is `coldasm`. Both can still change.

## Scope

| In 0.2 | Not in 0.2 |
|---|---|
| Our own assembler, usable without the IDE | AI features and the terminal panel (moved to 0.3) |
| Kick Assembler syntax: the commonly used part | The rest of Kick Assembler, see the table below |
| ACME and 64tass syntax: the part used for C64 programs | ca65 (needs a linker), MADS and other Atari assemblers |
| 6510 instructions, including the undocumented ones | 65816 and other processors |
| `.prg` and raw binary output | Disk images, cartridges, object files |
| Choosing the assembler per project in the IDE | Mixing syntaxes in one build, converting between syntaxes |

Kick Assembler stays available in the IDE for projects that need all of it.

## Decisions

- **Written from scratch in Swift.** No fork of an existing assembler.
- **One core, one reader per syntax.** The core handles instructions, symbols, passes, memory and output. A reader translates one syntax for the core.
- **Three syntaxes:** Kick Assembler, ACME and 64tass.
- **Unsupported means an error.** The assembler never skips something it does not know, and never guesses.
- **No GPL code.** ACME and 64tass are GPL. We work from their manuals and from the output of the programs, and do not copy or translate their source code. [R65](https://github.com/zstarczali/R65) (MIT) may be used as a reference for Kick Assembler. Anything copied from it goes in `THIRD_PARTY_NOTICES.md`.

## Why one parser is not enough

The instructions are almost the same everywhere. The rules around them are not:

| | Kick Assembler | ACME | 64tass |
|---|---|---|---|
| Comment | `//` and `/* */` | `;` | `;` |
| Several statements on a line | `;` | `:` | To check |
| Directive | `.byte` | `!byte` | `.byte` |
| Macro call | `name(1, 2)` | `+name 1, 2` | `#name 1, 2` or `.name 1, 2` |
| Local label | Scopes with `{ }` | `.name`, within a zone | `_name`, after a normal label |
| Anonymous label | `!:`, used as `!+` and `!-` | `+` and `-` | `+` and `-` |
| Upper and lower case in names | Differ | To check | The same, unless `-C` is given |
| Text without an encoding setting | Screen codes | Unchanged | Unchanged |
| Output without options | `.prg` | None, only checks for errors | `.prg` named `a.out` |

So `;` ends a statement in one syntax and starts a comment in another. The reader for each syntax must have its own rules for lines, names, expressions and text.

Sources: the manuals of [Kick Assembler](http://theweb.dk/KickAssembler/), [ACME](https://sourceforge.net/projects/acme-crossass/) and [64tass](https://tass64.sourceforge.net/). For Kick Assembler and ACME we used the R65 manual and an older copy of the ACME documentation. Check every rule against the current program before building it.

## Requirements

**Must** items block the release. **Should** items may move to a later version.

### Command line

| ID | Priority | Requirement |
|---|---|---|
| A1 | Must | Build with `coldasm --syntax kick main.asm`. The values are `kick`, `acme` and `64tass`. Without `--syntax`, stop and name the choices. |
| A2 | Must | Set the output file, output format (`prg` or `bin`), import folders and symbol values with flags. |
| A3 | Must | Exit code 0 on success, 1 on errors in the source and 2 on wrong use of the command. |
| A4 | Must | Report as `file:line:column: error: message`. With `--diagnostics json`, give the same information as JSON. |
| A5 | Must | After an error, leave no output file that looks like the result of this build. |
| A6 | Must | `--help` and `--version` work. The help lists per syntax what is not supported. |
| A7 | Should | Write VICE labels and a listing with address, bytes and source line. |
| A8 | Should | Write a memory map with the start and end address of each block. |

The flags are the same for all syntaxes. We do not imitate the flags of the original programs.

### Core

| ID | Priority | Requirement |
|---|---|---|
| C1 | Must | Support all documented 6510 instructions and the undocumented ones that the three originals support. |
| C2 | Must | Choose between zero page and absolute addressing the way the original does, also for labels that are defined later. |
| C3 | Must | Calculate the way the original does: order of operators, division, and the low and high byte operators. |
| C4 | Must | Repeat passes until all addresses are stable. Stop with a clear message if that never happens. |
| C5 | Must | Report overlapping code, branches that are too far and values that do not fit. |
| C6 | Must | Continue after an error where possible, so that one build shows several errors. |
| C7 | Must | The core has no dependency on the app, SwiftUI or AppKit. |
| C8 | Should | Build a program of 10,000 lines within one second on an M1 Mac. |

### Kick Assembler syntax

| ID | Priority | In 0.2 |
|---|---|---|
| K1 | Must | Labels, multi labels, scopes and namespaces |
| K2 | Must | `.const`, `.var`, `.label`, `.eval`, `.enum` and expressions |
| K3 | Must | `.byte`, `.word`, `.dword`, `.text`, `.fill`, `.encoding`, `.align`, `.pseudopc`, `.zp` and memory blocks |
| K4 | Must | `.if`, `.for`, `.while`, macros, functions and pseudocommands |
| K5 | Must | `#import`, `#importonce`, `#define`, `#if` and importing binary files |
| K6 | Must | `BasicUpstart2`, the colour constants, and the maths functions used for tables, such as `sin` and `round` |
| K7 | Should | Lists and `LoadSid`, because many music players in example code use them |

Not in 0.2: hashtables, vectors, matrices, structs, segments, picture import, disk images, `.modify` and Java plugins. Each of these gives an error that names the feature and suggests using Kick Assembler for this project.

### ACME and 64tass syntax

| ID | Priority | Requirement |
|---|---|---|
| X1 | Must | ACME: symbols, zones, anonymous labels, data, text conversion, `!if`, `!for`, macros, `!source`, `!binary`, `!pseudopc` and `!to`. |
| X2 | Must | 64tass: symbols, local and anonymous labels, `.proc` and `.block`, data, text encodings, `.if`, loops, macros, `.include`, `.binary` and `.logical`. |
| X3 | Must | List in the documentation, per directive, whether it is supported. |

### In the IDE

| ID | Priority | Requirement |
|---|---|---|
| I1 | Must | Choose the assembler per project: ours with one of the three syntaxes, or Kick Assembler. Store it in `coldstart.json`. |
| I2 | Must | Existing projects keep using Kick Assembler until the user changes that. |
| I3 | Must | Include the assembler in the app. It works without Java, Kick Assembler or any other download. |
| I4 | Must | Show its errors in the code and in the list, like those of Kick Assembler. |
| I5 | Must | Colour the source according to the chosen syntax. |
| I6 | Must | Build and run in VICE and on the C64 Ultimate as in 0.1. |
| I7 | Should | Install the command for use in a terminal from a menu item. |

## Technical basis (proposal)

- One Swift package in this repository with a library for the core and readers, and a small program for the command line.
- The IDE runs the program for a build, so that a crash in the assembler does not close the app. Later, the editor can use the library directly for completion and cycle counts.
- The app and the separate download use the same signed and notarized program.

## Tests

1. **Small programs per feature.** We write them ourselves, so they can be in the repository.
2. **Expected bytes from the originals.** A script runs Kick Assembler, ACME or 64tass on the developer's Mac and stores the output. The normal tests compare with that and do not need the originals.
3. **Every error message** has a test with source that causes it.
4. **Real programs.** For each syntax, build at least three existing open source programs that we did not write, and compare the bytes. We record where to find them, but do not copy them into the repository.
5. **Broken input.** Random and cut-off source files must give errors, never a crash or an endless loop.

## Milestones

| # | Result |
|---|---|
| 0 | **Proof of the design.** The 0.1 project template in Kick Assembler syntax, and the same program in ACME syntax, give the same bytes as the originals. |
| 1 | **Kick Assembler syntax** and all command-line requirements |
| 2 | **ACME syntax** |
| 3 | **64tass syntax** |
| 4 | **In the IDE,** documentation and release |

If milestone 0 shows that the two syntaxes do not fit one core, update this document before going on. After milestone 2, 0.2 could be released with 64tass moved to a later version.

## Risks

| Risk | What we do |
|---|---|
| "Commonly used" turns out to be more than we listed | Count the directives in real programs before milestone 1, and adjust the list. |
| Small differences give wrong bytes without an error | Compare bytes with the originals for every feature. |
| Three syntaxes take much longer than planned | Finish them one at a time. 64tass comes last and can move. |
| The originals change | Record the version we compare with, and show it in the help. |

## Open questions

- Is `coldasm` the final name?
- Is the Kick Assembler list above right for the code you write?
