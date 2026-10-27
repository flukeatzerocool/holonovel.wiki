# Holonovel

Holonovel is an MCP game server that reads tabletop RPG rulebooks and builds a
running server — dice, combat, character management, rules lookup, narrative
tools, the Holodeck, and campaign persistence. The engine enforces every rule.
The AI narrates. Build a server for any rulebook — D&D 5e, Starfinder, or your own.

## What ships in this repo

| Server | What it is | Tools | Resources | Prompts |
|--------|-----------|-------|-----------|---------|
| **holonovel** | Ruleset-free Holodeck base — rooms, things, exits, parser commands, narrative tools | [<!-- @spec:tool_count -->36](Tools) | <!-- @spec:resource_count -->40 | <!-- @spec:prompt_count -->6 |

The server runs from the specification (`holonovel.md`) — <!-- @spec:req_count -->565 requirements,
<!-- @spec:verification_workflow_count -->11 verification workflows (<!-- @spec:gate_list -->G0, G0a, G0b, G1, G2, G3, G4, G5, G6, G7, G8). The spec is the permanent artifact;
servers are rebuilt on demand.

A fresh install also seeds the ruleset-free tutorial Novel
Torre Nosferatu — a seven-floor gothic-horror descent that needs no rulebook. Set
`TTRPG_STARTER_NOVEL=off` to skip it.

## Follow the pipeline

The wiki follows the same end-to-end pipeline the server does. Start at step 1 and
follow the order, or jump to the step you need.

| Step | What you do | Start here |
|---|---|---|
| 1 | Install Holonovel and connect your client | [Getting Started](Getting-Started) |
| 2 | Play a complete game with no rulebook | [Playing Torre Nosferatu](Playing-Torre-Nosferatu) |
| 3 | Convert your rulebooks to Markdown | [Converting Rulebooks](Converting-Rulebooks) |
| 4 | Build a server from the converted books | [Building a Server](Building-a-Server) |
| 5 | Enrich the server with GM advice | [Synthesis](Synthesis) |
| 6 | Create a campaign | [Novels](Novels) |
| 7 | Load an adventure | [Adventure Modules](Adventure-Modules) |
| 8 | Build the party | [Character Creation](Character-Creation) |
| 9 | Prepare GM notes in your editor | [Using Zed with Holonovel](Using-Zed-with-Holonovel) |
| 10 | Play and run the table | [Playing the Game](Playing-the-Game) · [Game Mastering](Game-Mastering) |
| 11 | Keep the server current | [Updating a Server](Updating-a-Server) |

## What you can do

- **Build a server from any rulebook.** Convert a PDF to Markdown, build a
  ruleset, and run the convergence loop. See
  [Building a Server](Building-a-Server).
- **Keep a campaign in one file.** A Novel holds the party, NPCs, scenes, lore,
  combat state, and journal. Export it, clone it, or checkpoint it. See
  [Novels](Novels).
- **Build characters that persist.** Create a character step by step or in one
  call. The roster survives every campaign and rebuild. See
  [Character Creation](Character-Creation).
- **Build a world that remembers.** Rooms, exits, containers, and doors form a
  real containment graph, coupled to scenes, NPCs, and lore. See
  [World and Narrative Model](World-and-Narrative-Model).
- **Run combat the engine tracks.** Initiative, conditions, and turn order
  survive restarts. See [Combat](Combat).
- **Play by talking.** Say what you want to do; the engine resolves it and the AI
  narrates. Dice, modifiers, and outcomes stay transparent. See
  [Playing the Game](Playing-the-Game).

## How this wiki works

The sidebar groups pages by the major things you can do with the server: convert,
build, synthesize, update, manage a Novel, prepare GM notes, play, and look things
up. Every content page also declares its type at the top — Tutorial, How-to,
Reference, or Explanation. This is the Diátaxis framework: tutorials teach,
how-tos solve problems, references list facts, and explanations answer "why."
Each page belongs to exactly one type. Look for the bold label at the top of every
page to know what you are reading and whether it is for you.

## Where everything lives

| What | Where |
|------|-------|
| Specification | [`holonovel.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/holonovel.md) |
| README (project overview) | [`README.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/README.md) |
| Changelog | [`CHANGELOG.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/CHANGELOG.md) |
| Holodeck base server | [`holonovel/`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/holonovel) |
| Issues | [Issues](https://git.gay/flukeatzerocool/Holonovel/issues) |

## See also

- [What Holonovel Is](What-Holonovel-Is) — the architecture, the failure modes it solves
- [Glossary](Glossary) — every Holonovel term defined
- [Style Guide](Style-Guide) — how these pages are written
- [FAQ](FAQ) — common problems, fast answers

_Last updated:_ <!-- @spec:date -->2026-10-26.
