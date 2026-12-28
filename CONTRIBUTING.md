# Contributing to Cold Start IDE

Thanks for taking a look. The project is at the design stage, so ideas, questions and experience with C64 development are as useful as code right now.

## Good ways to help

- Read the [requirements for 0.1](docs/PRD-0.1.md) and tell us what is missing or wrong.
- Share how you build and test C64 programs on a Mac today.
- Tell us about quirks of Kick Assembler, VICE or the C64 Ultimate that the IDE should handle.

Use [Discussions](https://github.com/rsluman/ColdStartIDE/discussions) for questions and ideas, and [Issues](https://github.com/rsluman/ColdStartIDE/issues) for concrete problems and proposals.

## Before you write code

Open an issue first and wait for a reply, so that nobody does work that does not fit. Features outside the scope of 0.1 will have to wait.

- The app is native: Swift, SwiftUI, and AppKit for the code editor. No web views.
- It targets macOS 15 or later on Apple silicon.
- Branch from `develop` and open your pull request against `develop`. The `main` branch holds released work.
- Add tests for code that talks to Kick Assembler, VICE or the C64 Ultimate. Tests must run without those programs.

## What you may add

- Only code, graphics and music that you made yourself, or that has a license compatible with Apache 2.0. GPL code is not compatible.
- List everything from others in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), in the same pull request.
- This also applies to code written with an AI tool. You are responsible for checking it.
- Never commit `KickAss.jar`, ROM files, passwords, API keys or network addresses.

Unless you say otherwise, your contribution is licensed under the [Apache License 2.0](LICENSE), as described in section 5 of that license.
