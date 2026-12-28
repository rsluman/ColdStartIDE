# Cold Start IDE

![Status: design stage](https://img.shields.io/badge/status-design_stage-6C5EB5) ![macOS 15 or later](https://img.shields.io/badge/macOS-15_or_later-352879) [![License: Apache 2.0](https://img.shields.io/badge/license-Apache_2.0-588D43)](LICENSE)

6502 development for the Mac.

Cold Start IDE is a planned open source development environment for the Commodore 64: code, sprites, tile maps, sound, music, debugging and an AI agent in one app.

**Status: design stage.** There is no working app yet. The screen below is a mockup of the long-term goal.

The first release, 0.1, will do three things: edit 6502 assembly code, build it, and run it in VICE or on a C64 Ultimate. See the [requirements for 0.1](docs/PRD-0.1.md).

![Mockup of the code screen: assembly source next to the running game, with raster time and memory use](docs/mockups/2-code.png)

## What we want to build

- A code editor for 6502 assembly that shows the cycle count of every line
- Our own command-line assembler that understands Kick Assembler, ACME and 64tass syntax
- One key to build and run in the VICE emulator
- A sprite editor and a tile and map editor whose output is rebuilt with your code
- Sound effects and music for the SID chip as part of your project
- Raster time, memory use and live variables next to the source
- A debugger that links VICE to your source code
- Sending a build straight to a C64 Ultimate
- A terminal panel for an AI agent, using a local model or Claude Code, that can build, run and check its own work

Atari 8-bit support may follow later.

## Roadmap

| Version | Goal | Status |
|---|---|---|
| 0.1 | Write, build and run in VICE and on a C64 Ultimate | Next: testing the risky parts |
| 0.2 | [Our own assembler](docs/PRD-0.2.md) for Kick Assembler, ACME and 64tass syntax | Draft requirements |
| 0.3 | Terminal panel for an AI agent | Planned |
| Later | Sprites, characters, maps, sound and music, debugger | Ideas |

There are no release dates yet. To hear about the first release, choose **Watch > Custom > Releases** on GitHub.

More mockups are in [docs/mockups](docs/mockups). The background research and open questions are in [docs/OVERDRACHT.md](docs/OVERDRACHT.md) (in Dutch).

## Software you will need

These are the plans for 0.1, which still builds with Kick Assembler. Our own assembler follows in 0.2, and then most projects no longer need Kick Assembler or Java.

Cold Start IDE will not include these programs. You install them yourself:

- A Mac with Apple silicon and macOS 15 or later
- [Kick Assembler](http://theweb.dk/KickAssembler/), which needs Java (for 0.1)
- [VICE](https://vice-emu.sourceforge.io/), which also provides the ROM files

## Contributing

Ideas and experience are very welcome, also if you do not write code. See [CONTRIBUTING.md](CONTRIBUTING.md). Please open an issue before you start on code.

## License

Copyright 2026 Roelf Sluman and contributors.

Licensed under the [Apache License 2.0](LICENSE).

Commodore 64, C64 and other product names belong to their respective owners. This project is not affiliated with or endorsed by them.
