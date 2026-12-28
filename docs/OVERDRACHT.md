# Cold Start IDE: overdracht

Stand van 28 december 2026. Dit document vat het vooronderzoek en de ontwerpkeuzes samen voor een nieuwe Claude-sessie. Er is nog geen code geschreven.

## Wat het moet worden

Een complete ontwikkelomgeving voor de C64 op de Mac: editor, assembler, sprite-, tile- en mapeditor, geluid en muziek, emulator, debugger en een LLM-agent in één app. Ondertitel: *6502 development for the Mac*. Atari 8-bit is een mogelijke uitbreiding.

Cold Start IDE wordt een open source-project. De licentie is Apache 2.0.

## Wat vaststaat en wat een voorstel is

**Besloten**

- Het project wordt open source, onder Apache 2.0.
- Openbare documenten, zoals de README, zijn in het Engels. Dit overdrachtsdocument blijft Nederlands.
- De naam: Cold Start IDE. Schrijf hem altijd voluit, niet als "ColdStart": zo heet ook bekende malware.
- Volledig native: Swift en SwiftUI, geen webviews, Electron of vergelijkbare oplossingen.
- AppKit (`NSTextView`) voor de code-editor, met SwiftUI eromheen.
- Minimaal macOS 15, op Apple Silicon.
- Versie 0.1: code schrijven, assembleren en uitvoeren in VICE en op de C64 Ultimate. Zie `PRD-0.1.md`; bij verschillen gaat dat document voor.
- 0.1 komt als ondertekende en genotariseerde download op GitHub.
- Een eigen assembler is een eis voor 0.2: een los terminalprogramma met vlaggen, onderdeel van het project, dat de syntax van Kick Assembler (het veelgebruikte deel), ACME en 64tass begrijpt. Zelf gebouwd in Swift. Zie `PRD-0.2.md` (concept).
- Geluid en muziek horen bij het product, maar niet bij 0.1. Hoe en in welke versie is nog open; zie "After 0.1" in `PRD-0.1.md`.
- LLM-ondersteuning met zowel Qwen als Claude Code, vanaf 0.3.
- Een terminalpaneel voor de agent klinkt goed. Voorkeur om met Qwen 4 te beginnen, geserveerd door LM Studio.
- De mockups zijn "prima voor nu".
- De projecteigenaar schrijft zijn C64-code in Kick Assembler en zijn Atari-code in MADS.

**Voorstellen van Claude, nog niet bevestigd**

- De bouwvolgorde hieronder.
- R65 als assembler die je mag meeleveren.
- De kleuren en indeling in detail.

Leg deze voorstellen aan de projecteigenaar voor voordat je erop bouwt.

## Bouwstenen

Licenties zijn op 28 december 2026 in de repositories bekeken. Alleen Kick Assembler 5.25 is getest, op Linux.

| Onderdeel | Tool | Licentie | Aanpak |
|---|---|---|---|
| Code-editor | `NSTextView` met [SwiftTreeSitter](https://github.com/tree-sitter/swift-tree-sitter) en [Neon](https://github.com/ChimeHQ/Neon) | BSD 3-Clause | Inbouwen |
| Kick-grammatica | [tree-sitter-kickass](https://github.com/froogle/tree-sitter-kickass) | MIT | Inbouwen |
| Terminal, vanaf 0.3 | [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) | MIT | Inbouwen |
| Taalondersteuning Kick | [kickass_ls](https://github.com/cybersorcerer/kickass_ls) | Apache 2.0 | Los proces via LSP |
| Assembler | Kick Assembler 5.25 | Geen licentie gevonden | Gebruiker installeert zelf |
| Assembler, meeleverbaar | [R65](https://github.com/zstarczali/R65) | MIT | Zegt Kick 5.25-compatibel te zijn; jong, dus eerst testen |
| Atari-assembler | [MADS](https://github.com/tebe6502/Mad-Assembler) | MIT | Later |
| Emulator | [VICE](https://vice-emu.sourceforge.io/) | GPL-2 | Los proces, binaire monitor |
| Debuglogica | [VS64](https://github.com/rolandshacks/vs64) | Apache 2.0 | JavaScript, dus alleen als voorbeeld |
| Sprite-editor | [Spritemate](https://github.com/Esshahn/spritemate) | MIT | TypeScript, dus alleen als voorbeeld |
| PETSCII-editor | [Petmate](https://github.com/nurpax/petmate) | MIT | React, dus alleen als voorbeeld |
| Teken- en mapeditor | [VChar64](https://github.com/ricardoquesada/vchar64) | Apache 2.0 | Voorbeeld; C++/Qt, dus niet in te bouwen |
| Disassembler | [Regenerator 2000](https://github.com/ricardoquesada/regenerator2000) | MIT of Apache 2.0 | Los proces |
| C64 Ultimate | [c64u](https://github.com/cybersorcerer/c64u) | Apache 2.0 | Los proces |

Bestaande projecten om eerst te bekijken:

- [C64Wizard](https://github.com/matiaslanzi/C64Wizard-Mac): MIT, C++/Qt, alleen Mac.
- [KickStudio](https://github.com/GodotGheezer/kickstudio): GPL-3, C#, ook voor Mac.

### Licentie: Apache 2.0

- Code onder MIT of Apache 2.0 mag worden ingebouwd, met de vereiste vermeldingen. Dat geldt voor alle onderdelen die we willen inbouwen.
- Code onder GPL mag niet worden overgenomen, ook niet uit KickStudio.
- VICE en andere GPL-programma's draaien als los proces.

### Regels voor de repository

- Zet overgenomen code, met bron, licentie en copyrightvermelding, in `THIRD_PARTY_NOTICES.md`. Neem bij Apache 2.0-code ook een eventuele `NOTICE` over en vermeld wat je hebt gewijzigd.
- Controleer de licentie vóór je code overneemt, ook als een AI-agent die code aandraagt.
- Zet `KickAss.jar` niet in git en lever hem niet mee. Er is geen licentie gevonden die dat toestaat. Hij staat in de `.gitignore`.
- Lever GPL-programma's alleen mee als je aan de GPL voldoet, waaronder het beschikbaar stellen van de broncode. Eenvoudiger: laat de gebruiker ze zelf installeren.
- Zet geen Commodore-ROM's in git en lever ze niet mee. Lees ze uit de VICE-installatie van de gebruiker.
- Gebruik voor voorbeelden en tests alleen eigen graphics en muziek, of werk met een passende licentie.
- Zet geen API-sleutels, IP-adressen of wachtwoorden in git, ook niet in voorbeeldconfiguratie.
- Neem geen "Commodore" of "C64" op in de productnaam.

Dit is geen juridisch advies.

## Zelf te bouwen

1. Projectbeheer en build: één projectbestand, één toets voor bouwen en starten.
2. Asset-pipeline: sprites, tekens en maps worden bij elke build Kick-data met labels.
3. Teken-, tile- en mapeditor.
4. Debuggerkoppeling tussen VICE en de broncode.
5. Live weergave van rastertijd, geheugenindeling en variabelen.
6. Knop om naar de C64 Ultimate te sturen.
7. MCP-server waarmee een agent de IDE kan bedienen.

## LLM en agent

Drie lagen, elk met eigen eisen:

1. **Aanvullen tijdens het typen.** Kleine lokale Qwen-Coder met fill-in-the-middle. Labels, opcodes en registers komen van de language server en gaan altijd voor.
2. **Gerichte actie op een selectie.** Gewone modelaanroep, resultaat als diff.
3. **Agent.** Draait in het terminalpaneel, later eventueel via het Agent Client Protocol (ACP).

Drie profielen in het terminalpaneel:

| Profiel | Agent | Model |
|---|---|---|
| Qwen 4 | OpenCode | Qwen4-35B-A3B via LM Studio |
| Claude Code | Claude Code | Claude, eigen login |
| Claude Code, lokaal | Claude Code | Qwen4-35B-A3B via LM Studio |

Het derde profiel start zo, volgens de [documentatie van LM Studio](https://lmstudio.ai/docs/integrations/claude-code):

```bash
ANTHROPIC_BASE_URL=http://localhost:1234 \
ANTHROPIC_AUTH_TOKEN=lmstudio \
CLAUDE_CODE_ATTRIBUTION_HEADER=0 \
claude --model <modelnaam-uit-LM-Studio>
```

Uitgangspunten:

- Alle agents gebruiken dezelfde MCP-server: bouwen, starten in VICE, geheugen lezen, screenshot maken, rastertijd meten. [C64 Bridge](https://github.com/chrisgleissner/c64bridge) is een bestaand voorbeeld.
- De agent toont bewijs (build, screenshot, meting) voordat de gebruiker een wijziging accepteert.
- Maak een git-snapshot vóór elke agentactie.
- Een agent vraagt toestemming voor de shell en voor bestanden buiten het project.
- Dit geldt ook voor open source: een uitgebrachte app mag zonder toestemming van Anthropic geen claude.ai-login aanbieden. Gebruik voor een ingebouwde Claude-agent API-sleutels. Zie de [Agent SDK-documentatie](https://code.claude.com/docs/en/agent-sdk/overview).

## Bouwvolgorde

1. **0.1:** schrijven, bouwen, uitvoeren. De mijlpalen staan in `PRD-0.1.md`.
2. **0.2:** eigen assembler. De eisen staan in `PRD-0.2.md`.
3. **0.3, voorstel:** terminalpaneel en MCP-server. Laat Qwen 4 en Claude vooraf, los van de IDE, dezelfde drie opdrachten maken: rasterbalk, sprite met joystick en scrollende tekst.
4. **Daarna, voorstel:** sprite-editor, teken-, tile- en mapeditor, geluid en muziek, debugger, en als laatste ACP en aanvullen tijdens het typen.

## De mockups

| Bestand | Scherm |
|---|---|
| `mockups/1-start.png` | Startscherm |
| `mockups/2-code.png` | Code, met lopend spel, rastertijd en geheugen |
| `mockups/3-sprites.png` | Sprite-editor |
| `mockups/4-map.png` | Tile- en mapeditor |
| `mockups/5-debug.png` | Debugger |
| `mockups/6-agent.png` | Agent en beoordeling van wijzigingen |
| `mockups/7-menu.png` | Code, met het menu Build open |

In `mockups/bron/` staan de bronbestanden (`.dc.html`), met de exacte maten, kleuren en teksten. Ze werken alleen op het ontwerpcanvas, niet los in een browser. `Main.dc.html` is het scherm Code. Gebruik ze als naslag, niet als productiecode.

Deze map is een momentopname. Het ontwerp wordt bijgehouden op een privécanvas van de projecteigenaar.

### Ontwerpprincipes

- Het is een echte Mac-app: menubalk, werkbalk in het venster, navigatiekolom links, inspector rechts. Gebruik de standaardonderdelen van macOS en teken ze niet na. Elke actie staat ook in een menu.
- Schakelen tussen Code, Sprites, Map, Debug en Agent gaat via de werkbalk of Cmd+1 tot en met Cmd+5.
- Het lopende spel blijft in beeld bij Code, Sprites en Debug.
- Rastertijd en geheugen staan naast de code.
- De interface is Engelstalig.

### Kleuren en letters

| Rol | Waarde |
|---|---|
| Vensters, panelen, lijnen, tekst | Systeemkleuren van macOS; de mockups tonen de donkere weergave |
| Accentkleur van de app | `#6C5EB5` |
| Code: opcode, label, getal | `#A9A0F5`, `#E8DC7A`, `#F0A27A` |
| Code: directive, tekst, commentaar | `#8FD0C4`, `#A5D38A`, `#9A9AA1` |

Letters: het systeemlettertype (SF Pro) voor de interface, SF Mono of Menlo voor code, Press Start 2P voor C64-tekst.

### Wat in de mockups niet echt is

- Er draait geen emulator, assembler of agent.
- *Night Courier* en de andere projecten zijn verzonnen. Meetwaarden zoals "95 of 312 lines" zijn voorbeelden.
- Terugspoelen in de debugger en stappen op de C64 Ultimate zijn wensen. De haalbaarheid is niet onderzocht.

## Open vragen

- Is Qwen 4 goed genoeg in Kick Assembler? Er is geen test gevonden.
- Kan VICE terugspoelen of moet de IDE daarvoor snapshots bewaren?
