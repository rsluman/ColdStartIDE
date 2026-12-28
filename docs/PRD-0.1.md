# Cold Start IDE 0.1: product requirements

Status: approved. Date: 28 December 2026. Owner: Roelf Sluman.

## Summary

Version 0.1 lets you write Kick Assembler code on a Mac, build it with one key, and run the result in VICE or on a real C64 Ultimate. Nothing else. It is a native Swift app, open source under Apache 2.0, and available as a signed download.

**The release is a success if** you can write, build and run a small C64 program from start to finish without opening a terminal or another editor.

## Who it is for

Mac users who write C64 programs in Kick Assembler, or want to start. They have VICE, a C64 Ultimate, or both.

## Scope

| In 0.1 | Not in 0.1 |
|---|---|
| Edit Kick Assembler source files | Sprite, character and map editors |
| Build, with errors shown in the code | Debugger, breakpoints, stepping |
| Run in VICE | Live game view inside the IDE |
| Run on the C64 Ultimate | AI features and the terminal panel (planned for 0.3) |
| Memory map of the last build | Autocomplete, cycle counts, raster time |
| Guided setup of the required tools | Atari, MADS and other assemblers |
| | Sound effects and music (see [After 0.1](#after-01)) |
| | Disk images, cartridges, automatic updates |

The mockups in `docs/mockups` show the long-term product. For 0.1 only the general look, the start screen and the layout of the code screen apply.

## After 0.1

**Our own assembler** is a requirement for 0.2. It is a command-line program with flags that also works without the IDE. Cold Start IDE calls it, and it is part of the project. It understands the syntax of Kick Assembler, ACME and 64tass. See the [draft requirements for 0.2](PRD-0.2.md). For 0.1 nothing changes: it uses Kick Assembler, behind one interface, so that another assembler can be added.

**Sound and music** are part of the long-term product, but not of 0.1. The goal is that you can make sound effects and music for the C64's SID chip part of your project, just like sprites and maps.

Still to decide, in a separate requirements document:

- Whether the IDE gets its own editors, imports files from existing music tools, or both.
- How you listen to a sound or tune while you work: in the IDE, in VICE or on the C64 Ultimate.
- Which version it belongs to.

The rule against GPL code in the app also applies to SID players and emulators.

## Fixed decisions

- **Native only.** Swift, with SwiftUI for the interface. No web views, Electron or other embedded browser technology.
- **It looks and works like a Mac app.** Standard menu bar, window toolbar, sidebar and inspector, with the system font, system controls and system colours. No custom title bar, no column of icons along the side. See `mockups/7-menu.png` for the menus.
- **AppKit for the code editor.** It uses `NSTextView` inside the SwiftUI interface, because SwiftUI's own text editor has no line numbers or error markers. AppKit is native macOS technology.
- **macOS 15 or later, on Apple silicon.**
- **Signed and notarized** with Roelf Sluman's Apple Developer account. His name is visible to users as the developer.
- **The user installs Kick Assembler, Java and VICE.** We do not ship or download them.
- **No GPL code in the app.** VICE runs as a separate program.
- **Interface language:** English.

## User flow

1. On first launch, setup looks for Java, Kick Assembler and VICE, and says how to get what is missing.
2. You create a project from a template, or open a folder that has `.asm` files.
3. You edit. Press **Cmd+B** to build. Errors appear in the code and in a list.
4. Press **Cmd+R** to build and run in VICE, or **Shift+Cmd+R** to build and run on the C64 Ultimate.

## Requirements

**Must** items block the release. **Should** items may move to 0.2 if they hold it up.

### Setup and settings

| ID | Priority | Requirement |
|---|---|---|
| S1 | Must | Find Java, `KickAss.jar` and `x64sc` in common locations, including Homebrew and `/Applications`. Let the user choose each path by hand. |
| S2 | Must | Check each tool by running it: Java reports a version, Kick Assembler builds a small test program, and VICE answers over its monitor connection. |
| S3 | Must | Show per tool whether it works. If not, say what is wrong and link to the official download page. |
| S4 | Must | A missing tool disables only what needs it. Without VICE you can still build and use the C64 Ultimate. |
| S5 | Must | Store the C64 Ultimate address in the app settings and its password in the macOS Keychain. Never store either in the project folder. |

### Projects and files

| ID | Priority | Requirement |
|---|---|---|
| P1 | Must | Create a project from a template that builds and runs unchanged: a colour-changing border. |
| P2 | Must | Open an existing folder without changing the source files in it. |
| P3 | Must | Keep project settings in one readable file, `coldstart.json`: main source file and build folder. Write it only when the user sets something that differs from the defaults. |
| P4 | Must | Show the project's files. Create, rename and move to Trash. |
| P5 | Must | Notice changes made by other programs. Reload the file if there are no unsaved edits, otherwise ask. |
| P6 | Should | List recent projects on the start screen. |

### Editor

| ID | Priority | Requirement |
|---|---|---|
| E1 | Must | Open several files in tabs, with line numbers, undo, redo, find and replace. |
| E2 | Must | Colour opcodes, labels, numbers, directives, strings and comments in Kick Assembler syntax. |
| E3 | Must | Mark lines that have errors or warnings and show the message there. |
| E4 | Must | Never lose work: ask before closing with unsaved changes. |
| E5 | Must | Typing stays smooth in a file of 5,000 lines. |
| E6 | Should | Find in all project files. |
| E7 | Should | Indent and comment out the selected lines. |

### Building

| ID | Priority | Requirement |
|---|---|---|
| B1 | Must | Save all changed files, then build the project's main source file. |
| B2 | Must | List every error and warning with file, line and message. Clicking one opens the right place, also in imported files. |
| B3 | Must | Show the full Kick Assembler output. |
| B4 | Must | Never run an old program after a failed build. |
| B5 | Must | Keep the app usable during a build, and let the user cancel it. |
| B6 | Should | Show a memory map of the last successful build: each block with its start and end address. |

### Running in VICE

| ID | Priority | Requirement |
|---|---|---|
| V1 | Must | Build, then start the program in VICE. |
| V2 | Must | If VICE was started by the IDE and is still open, load the new program into it instead of opening a second window. |
| V3 | Must | Explain in plain words when VICE does not start or does not answer. |
| V4 | Must | Accept monitor connections from this Mac only. |

### Running on the C64 Ultimate

| ID | Priority | Requirement |
|---|---|---|
| U1 | Must | Build, send the program over the network and start it. |
| U2 | Must | Offer a connection test that shows the product name and firmware version. |
| U3 | Must | Tell these cases apart: no address set, device not reachable, wrong password, request rejected, and network access blocked by macOS. |
| U4 | Must | Give up after 5 seconds without a connection, without freezing the app. |
| U5 | Must | Say clearly in settings that the connection is not encrypted, so the password should not be one used elsewhere. |
| U6 | Should | Reset the C64 Ultimate from the IDE. |

### Quality

| ID | Priority | Requirement |
|---|---|---|
| Q1 | Must | Every action is available from the menu bar and by keyboard. |
| Q2 | Must | Controls and error messages work with VoiceOver. |
| Q3 | Must | No analytics and no data collection. The app only contacts the C64 Ultimate the user has set. |
| Q4 | Must | The download is signed and notarized by Apple. |

## Technical basis

**Checked** means tried or found in official documentation on 28 December 2026. Everything else is a proposal.

### Platform (proposal)

- No App Sandbox, because the app has to start programs that the user installed elsewhere. It uses the hardened runtime, which notarization requires. This rules out the Mac App Store for now.

### Editor components (proposal)

| Purpose | Component | License |
|---|---|---|
| Text view | `NSTextView`, part of macOS | Apple SDK |
| Parsing | [SwiftTreeSitter](https://github.com/tree-sitter/swift-tree-sitter) | BSD 3-Clause |
| Applying colours | [Neon](https://github.com/ChimeHQ/Neon) | BSD 3-Clause |
| Kick Assembler grammar | [tree-sitter-kickass](https://github.com/froogle/tree-sitter-kickass) | MIT |

Do not use [STTextView](https://github.com/krzyzanowskim/STTextView): it is GPL-3 or commercial. [CodeEditSourceEditor](https://github.com/CodeEditApp/CodeEditSourceEditor) is MIT, but its makers say it is not ready for production.

### Kick Assembler (checked with version 5.25 on Linux)

```bash
java -jar KickAss.jar <main.asm> -odir <absolute build folder> \
  -showmem -debugdump -vicesymbols \
  -asminfo "errors|files|version" -asminfofile <temporary file>
```

- Exit code 0 means success and 1 means failure.
- A failed build leaves the previous `.prg` in place. B4 must therefore rely on the exit code, not on the file being there.
- The info file lists errors in a fixed format: type, start line, start column, end line, end column, file number, then the message. A separate section links file numbers to paths.
- Pass an absolute build folder. A relative one is taken from the source file's folder.
- Paths with spaces work when each argument is passed separately. Do not build a shell command string.
- `-debugdump` and `-vicesymbols` are not used in 0.1. They prepare for the debugger.

A Mac app does not get the user's shell `PATH`, so Java must be found by full path.

### VICE (from the [VICE manual](https://vice-emu.sourceforge.io/vice_13.html))

- Start `x64sc` with `-binarymonitor` and `-binarymonitoraddress ip4://127.0.0.1:<free port>`, plus `-autostart <program>`.
- To reuse a running VICE, send Ping (`0x81`), Autostart (`0xdd`, run flag 1), then Exit (`0xaa`) so that emulation continues.
- These commands need VICE 3.5 or later. The current version is 3.11.

### C64 Ultimate (from the [Ultimate documentation](https://1541u-documentation.readthedocs.io/en/latest/api/api_calls.html))

- `GET /v1/info` for the connection test, `POST /v1/runners:run_prg` with the program as the body, and `PUT /v1/machine:reset`.
- Send the password in the `X-Password` header. Status 403 means it is missing or wrong.
- The device's web remote control service must be on.
- We test 0.1 with the firmware on the owner's C64 Ultimate, expected to be 1.2.1. Record the exact version that the connection test reports, and list it in the README as the tested version.
- The app needs `NSLocalNetworkUsageDescription` in its `Info.plist`, or macOS may block the connection. Plain HTTP to a local address may also need an App Transport Security setting. Test both in milestone 0.

## Milestones

Each milestone ends with something you can try.

| # | Result | Requirements |
|---|---|---|
| 0 | **Proof of the risky parts.** A bare app that builds a fixed file, reuses a running VICE, and sends a program to a real C64 Ultimate. Plus an editor test with a 5,000-line file. | Parts of E2, E5, V1, V2, U1 |
| 1 | **Write and build.** | P1 to P5, E1 to E5, B1 to B5 |
| 2 | **Run.** | V1 to V4, U1 to U5 |
| 3 | **Setup and polish.** Including the Should items that fit. | S1 to S5, Q1 to Q3 |
| 4 | **Release.** Signed download, README with real screenshots, contribution guide. | Q4 |

If milestone 0 shows that a part does not work as planned, update this document before going on.

## Release test

Run this on a Mac that has never had the IDE installed:

1. Download, open and complete setup. macOS shows no warning about an unknown developer.
2. Create a project from the template. It builds without changes.
3. Run it in VICE. The border changes colour.
4. Change the code and run again. The same VICE window shows the change.
5. Run it on the C64 Ultimate. The border changes colour.
6. Add an error to an imported file. The build fails, the click goes to the right line, and the old program does not start.
7. Enter a wrong password, then switch the C64 Ultimate off. Each gives its own clear message.
8. Repeat steps 2 to 4 in a folder with spaces in its name.

Automated tests cover the parsing of Kick Assembler output, the VICE messages and the C64 Ultimate requests, using fake servers. They must not need `KickAss.jar` or ROM files in the repository.

## Risks

| Risk | What we do |
|---|---|
| Building a good native editor takes longer than planned | Test it in milestone 0. Keep 0.1 to the listed features. |
| The Kick Assembler grammar misses parts of the language | Only colouring depends on it. Errors always come from Kick Assembler itself. |
| macOS blocks access to the C64 Ultimate without a clear reason | Test with a signed build, not only from Xcode. Show steps to allow it. |
| Kick Assembler has had no release since November 2022 | Keep the assembler behind one interface, so that [R65](https://github.com/zstarczali/R65) can be tried later. |
