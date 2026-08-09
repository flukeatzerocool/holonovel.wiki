# Holonovel

**One spec. Any game. Zero code.**

You have the books. You know the rules. Holonovel makes your AI know them too —
a single specification reads every mechanic, extracts every table, and builds you
a complete MCP game server. [D&D 5e](https://dnd.wizards.com) today.
[Mothership](https://www.tuesdayknightgames.com/pages/mothership-rpg) tomorrow.
[Call of Cthulhu](https://www.chaosium.com/call-of-cthulhu-rpg/) next.
[Pathfinder](https://paizo.com/pathfinder) whenever. And no ruleset at all? The
[Inform server](#what-ships-today) gives you a ruleset-free world model and parser
for interactive fiction. Your books. Your server. Your table.

## What's here

| You are a... | Start here |
|-------------|-----------|
| **Player** — you want to play D&D with an AI Game Master | [Getting Started](Getting-Started) |
| **Game Master** — you want to run worlds, not track spreadsheets | [Game Mastering](Game-Mastering) |
| **Builder** — you have rulebooks and want a server for your system | [Building a Server](Building-a-Server) |
| **Server maintainer** — your spec changed and you need to update | [Updating a Server](Updating-a-Server) |
| **Spec contributor** — you want to improve the specification itself | [Spec Contributing](Spec-Contributing) |

## What ships today

The **D&D 5e** SRD v5.1 server is built and verified: 63 tools, 1,817 indexed
entries, 4 resources, 5 prompts. All blocking Gauntlet sub-workflows pass.

The **Inform** server (`@holonovel/inform`) ships ruleset-free: ~44 tools, ~22
resources, 5 prompts. World model, parser commands, hat gating, and the full
narrative scaffold — no rulebook needed. All 13 Inform Gauntlet sub-workflows
pass.

## What's what

**Holonovel the specification** (`holonovel.md`) — one file, 10,934 lines,
272 requirements, 7 verification workflows (G0a, G0b, G2–G6). It tells an AI how
to read any tabletop RPG rulebook and build an MCP server from it. The spec is
the permanent artifact; servers are disposable and rebuilt on demand. (See spec
§1, §6.)

**The D&D 5e server** (`dnd5e/`) — a pre-built reference implementation.
Install it and play. It also proves the spec works — every line of server code
was generated from the D&D 5e SRD v5.1 by following the spec's Build workflow.

**MCP (Model Context Protocol)** — the protocol Holonovel servers speak.
Your AI client (Claude, DeepSeek, etc.) connects to the server, and the server
exposes tools for dice, combat, character sheets, rules lookup, and everything
else. No cloud. No sync. The server runs on your machine. (See spec Appendix D.)

## Where everything lives

| What | Where |
|------|-------|
| Specification | [`holonovel.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/holonovel.md) |
| README (project overview) | [`README.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/README.md) |
| Changelog | [`CHANGELOG.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/CHANGELOG.md) |
| D&D 5e server | [`dnd5e/`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/dnd5e) |
| Issues & bugs | [Issues](https://git.gay/flukeatzerocool/Holonovel/issues) |
| Source code | [Repository](https://git.gay/flukeatzerocool/Holonovel) |

## See also

- [Style Guide](Style-Guide) — how these pages are written
- [FAQ](FAQ) — common problems, fast answers

Last updated: 2026-08-08.
