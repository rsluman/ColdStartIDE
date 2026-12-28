# Cold Start IDE

6502 development for the Mac.

Cold Start IDE is a planned open source development environment for the Commodore 64: code, sprites, tile maps, debugging and an AI agent in one app.

**Status: design stage.** There is no working app yet. The screen below is a mockup of the long-term goal.

The first release, 0.1, will do three things: edit Kick Assembler code, build it, and run it in VICE or on a C64 Ultimate. See the [requirements for 0.1](docs/PRD-0.1.md).

![Mockup of the code screen: Kick Assembler source next to the running game, with raster time and memory use](docs/mockups/2-code.png)

## What we want to build

- A code editor for Kick Assembler that shows the cycle count of every line
- One key to build and run in the VICE emulator
- A sprite editor and a tile and map editor whose output is rebuilt with your code
- Raster time, memory use and live variables next to the source
- A debugger that links VICE to your source code
- Sending a build straight to a C64 Ultimate
- A terminal panel for an AI agent, using a local model or Claude Code, that can build, run and check its own work

Atari 8-bit support may follow later.

More mockups are in [docs/mockups](docs/mockups). The background research and open questions are in [docs/OVERDRACHT.md](docs/OVERDRACHT.md) (in Dutch).

## Software you will need

Cold Start IDE will not include these. You install them yourself:

- [Kick Assembler](http://theweb.dk/KickAssembler/), which needs Java
- [VICE](https://vice-emu.sourceforge.io/), which also provides the ROM files

## Contributing

Cold Start IDE is a native Mac app in Swift and SwiftUI, without web views. Please open an issue before you start on code. Only add code, graphics or music that you made yourself or that has a compatible license, and list it in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Never commit `KickAss.jar`, ROM files or API keys.

## License

Copyright 2026 Roelf Sluman and contributors.

Licensed under the [Apache License 2.0](LICENSE).

Commodore 64, C64 and other product names belong to their respective owners. This project is not affiliated with or endorsed by them.
