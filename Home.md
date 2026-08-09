# Holonovel

**You talk. The engine handles the rest.**

You've played with AI storytellers. You know the arc — the AI invents a spell that
doesn't exist, forgets your companion's name three messages later, makes the villain
weirdly cooperative. The problem isn't the AI. It's that there's nothing behind the AI.

Holonovel puts an engine behind it. You speak in natural language — "Start a new game,"
"Attack the ogre," "Fireball the goblins." The engine enforces every rule, tracks every
condition, remembers every fact. The AI does the one thing AI is good at: narration.
Nothing drifts. Nothing is forgotten. Your books. Your server. Your table.

[D&D 5e](https://dnd.wizards.com) today. [Mothership](https://www.tuesdayknightgames.com/pages/mothership-rpg)
tomorrow. [Call of Cthulhu](https://www.chaosium.com/call-of-cthulhu-rpg/) next.
[Pathfinder](https://paizo.com/pathfinder) whenever. One specification reads any
rulebook. Zero hand-coding. Your books — running as a server you can play.

## What's here

| You are a... | Start here |
|-------------|-----------|
| **New to Holonovel** — what is this thing and why should you care? | [What Holonovel Is](What-Holonovel-Is) |
| **Player** — you want to play D&D with an AI Game Master | [Getting Started](Getting-Started) |
| **Game Master** — you want to run worlds, not track spreadsheets | [Game Mastering](Game-Mastering) |
| **Builder** — you have rulebooks and want a server for your system | [Building a Server](Building-a-Server) |
| **Server maintainer** — your spec changed and you need to update | [Updating a Server](Updating-a-Server) |
| **Spec contributor** — you want to improve the specification itself | [Spec Contributing](Spec-Contributing) |

## Why this is different

Every AI roleplaying tool asks you to pick. Rules engines serve one system and stop
there. AI storytellers improvise mechanics as they go — conditions vanish, hit points
drift, NPCs forget who they are. Holonovel doesn't pick. The engine enforces every
mechanic. The AI narrates. The Novel preserves everything.

| What you're used to | How Holonovel differs |
|--------------------|-----------------------|
| AI storytellers improvise rules — you hit the orc because the AI "felt like it" | Real dice. Real conditions. Deterministic RNG. The dice show their work. |
| Hit points and conditions exist only in the chat transcript — the AI can forget them | Engine-first state. Conditions expire on schedule. Characters die at zero HP. The engine is the source of truth. |
| NPCs flatten over time — everyone converges to the model's default voice | NPCs have independent memories, dispositions that evolve from player actions, and voice examples that persist across sessions. |
| Your campaign lives in a chat log — lose the log, lose the game | Novels are structured save files. Rebuild the server. Restart your machine. Export, share, clone. Your campaign survives everything. |
| One game system, locked in forever | One spec reads any rulebook. D&D today. Mothership runs. Your system next. |

## What ships today

The **D&D 5e** server is built and verified: ~106 tools, 1,021 indexed ruleset sections,
~29 resources, 5 prompts. The Gauntlet — a suite of automated adversarial tests —
validates every mechanic survives combat stress, state corruption, and hat boundary
probes.

The **Holonovel** server (`holonovel/`) is the engine core — a ruleset-free world-model
server with ~44 tools, ~22 resources, and 5 prompts. It serves as the build target for
ruleset-bearing servers and provides narrative infrastructure for any tabletop system.

Both servers run the same engine: the Holonovel specification (`holonovel.md`) —
one file, 11,287 lines, 287 requirements, 7 verification workflows (G0a, G0b,
G2–G6). The spec is the permanent artifact; servers are disposable and rebuilt on
demand.

## Where everything lives

| What | Where |
|------|-------|
| Specification | [`holonovel.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/holonovel.md) |
| README (project overview) | [`README.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/README.md) |
| Changelog | [`CHANGELOG.md`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/CHANGELOG.md) |
| D&D 5e server | [`dnd5e-holonovel/`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/dnd5e-holonovel) |
| Mothership server | [`mothership-holonovel/`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/mothership-holonovel) |
| World-model base server | [`holonovel/`](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/holonovel) |
| Issues | [Issues](https://git.gay/flukeatzerocool/Holonovel/issues) |

## See also

- [What Holonovel Is](What-Holonovel-Is) — the architecture, the failure modes it solves, the Holodeck scale
- [Style Guide](Style-Guide) — how these pages are written
- [FAQ](FAQ) — common problems, fast answers

Last updated: 2026-08-09.
