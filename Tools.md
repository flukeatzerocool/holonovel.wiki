# Tools

**Reference.** For players, Game Masters, builders, and spec contributors who want
to know what the server can do. No prerequisites — this page describes the tools; you
don't need a running server to read it. You'll walk away with a complete catalog of
every tool the base holonovel server registers, grouped by function.

The holonovel server registers **<!-- @spec:tool_count -->28 tools**, **<!-- @spec:resource_count -->22 resources**, and **<!-- @spec:prompt_count -->5 prompts**.
Each tool is an *action-discriminator*: one tool name, with an `action` parameter that
selects what it does. So where the old surface exposed `create_character`, `set_lore_entry`,
and `spec_health` as separate tools, today those are `character (action: create)`,
`lore (action: set)`, and `session (action: health)`. Installed ruleset packages register
their own tools at runtime under a `<slug>_` prefix (for example `mothership_search_rules`),
so those aren't listed here — run `help` or `ruleset (action: list)` to see the live set
for your server. Resources and prompts are summarized at the end.

Each entry names the tool, its actions, and what it does. Most mutation actions are
Game Master-gated and read actions are badge-filtered — see [Badges](Badges) for the
full access matrix.

## Badges and workflow

| Tool | What it does |
|------|--------------|
| `set_badge` | Switch your active role: player, game master, observer, or editor. Always callable. |
| `respond` | Answer a pending workflow decision, such as confirming a campaign's end. |
| `undo` | Revert the most recent change, restoring the prior snapshot. |
| `redo` | Re-apply the most recently undone change. |
| `help` | List the tools available to you, optionally filtered by a search term. |

## Characters

| Tool | Actions | What it does |
|------|---------|--------------|
| `character` | create, stage, import, sheet, set_active, personality, voice, signal, remove, roster_remove, roster_list | Create characters step-by-step or quick-create, manage the persistent roster, render sheets, set the active character, and send player signals. |

## NPCs

| Tool | Actions | What it does |
|------|---------|--------------|
| `npc` | create, update, remove, list, get | Manage named NPCs — stats, disposition, personality, and voice (Game Master only). |

## World model

| Tool | Actions | What it does |
|------|---------|--------------|
| `world` | create_room, update_room, remove_room, create_thing, update_thing, remove_thing, create_exit, remove_exit, convert, generate | Build and edit the world model's rooms, things, and exits, populate an empty world from hybrid text assertions, or generate a deterministic world scaffold (Game Master only). |
| `command` | execute, resolve, suggest | Run a parser command — go, look, take, open, and more — resolve spatial intent without mutating state, or map intent to actions. |

## Combat

| Tool | Actions | What it does |
|------|---------|--------------|
| `combat` | init, advance, end, add_participant, remove_participant, status | Run the combat lifecycle — initiative, turns, outcomes, and mid-encounter participant changes (Game Master only). |
| `condition` | apply, remove, list | Apply and track mechanical or narrative conditions on characters and NPCs. |
| `countdown` | set, advance, remove, list | Manage countdown timers — round and narrative types, decrement or increment direction (Game Master only). |

## Scene and narrative

| Tool | Actions | What it does |
|------|---------|--------------|
| `scene` | set, directive, presence, autonomy, choices, oracle | Set scene description and type, standing directives, party presence, autonomy sliders, structured choices, and Ask-the-Oracle resolution. |

## Factions, vows, and relationships

| Tool | Actions | What it does |
|------|---------|--------------|
| `faction` | create, update, remove, list | Track factions with goals, resources, and progress clocks (Game Master only). |
| `vow` | set, milestone, resolve, forsake, list | Track narrative vows, quests, and obligations with milestone progress (Game Master only). |
| `relationship` | set, get | Set and read directed relationships between entities (Game Master only). |

## Lore

| Tool | Actions | What it does |
|------|---------|--------------|
| `lore` | set, update, remove, toggle, group, suggest, list, get, export, import, set_secret, reveal, secret_list, knowledge | Manage keyword-triggered lore entries and secrets, group them, toggle them, and export or import lorebooks (Game Master only). |

## Story journal

| Tool | Actions | What it does |
|------|---------|--------------|
| `story` | record, update, remove, list, promote | Record decisions, revelations, bonds, and consequences, and promote them to lore (Game Master only). |

## Notes

| Tool | Actions | What it does |
|------|---------|--------------|
| `note` | set, remove, list, set_server, remove_server, list_server | Manage key-value notes — Novel-scoped per badge, or server-level notes that span every campaign. |

## Codex

| Tool | Actions | What it does |
|------|---------|--------------|
| `codex` | set, list, get, capture, import, delete | Maintain the cross-Novel codex library — NPCs, factions, rooms, spells, adventures, voice profiles — and import entries into the active Novel. |

## Novel lifecycle

| Tool | Actions | What it does |
|------|---------|--------------|
| `novel` | create, resume, switch, end, export, import, rename, description, list, archive, unarchive, info, genre, clone, save_context, get_context, checkpoint_set, checkpoint_list, checkpoint_restore, checkpoint_remove | Manage the campaign save file — create, resume, switch, clone, export/import, archive, and checkpoint. |

## Adventures

| Tool | Actions | What it does |
|------|---------|--------------|
| `adventure` | generate, generate_encounter, load, list | Generate adventure scaffolds and encounters, load indexed adventure modules, and list the catalog. |

## Rulesets

| Tool | Actions | What it does |
|------|---------|--------------|
| `ruleset` | search, install, remove, list, bind, roll | Search the active ruleset's index, install or remove ruleset packages, bind the Novel to a ruleset, and roll on generation tables. |

## Synthesis

| Tool | Actions | What it does |
|------|---------|--------------|
| `synthesis` | run, revert, list, activate, deactivate, toggle, toggle_action, player_add, player_remove, player_list | Run and manage the optional enrichment workflow — community GM advice, lore templates, and action patterns — across three independently removable tiers. |

## Session and health

| Tool | Actions | What it does |
|------|---------|--------------|
| `session` | recap, verbosity, briefing_order, compress, health, subscribe | Summarize the session, set output verbosity, reorder the badge briefing, compress the audit log, report `spec_health`, and subscribe to event notifications. |

## Base capabilities

| Tool | Actions | What it does |
|------|---------|--------------|
| `fate` | roll, aspect, fate_point, stress | Roll Fudge dice (4dF), manage aspects, spend and refresh Fate points, and track stress and consequences. |
| `ironsworn` | momentum, move, progress | Track Ironsworn momentum, resolve moves against two challenge dice, and manage progress tracks. |
| `forged` | action_roll, stress, downtime | Resolve Forged in the Dark action rolls with position and effect, mark stress and trauma, and run downtime recovery and indulgence. |

## Prompts

The server ships five prompts, surfaced in your client's prompt list:

- **intro** — welcome and getting started.
- **badge_briefing** — the current badge's full briefing: scene, lore, signals, and turn handoff.
- **session_zero** — a guided agreement on tone, safety, and the crew before play.
- **novel_setup** — a three-step wizard: characters, story source, session zero.
- **run_workflow** — maps a natural-language intent to the right tool.

## Resources

The server registers <!-- @spec:resource_count -->22 resource surfaces for direct lookup — from `novel://current` and
`entity://{id}` through `room://{id}`, `npc://{id}`, `lore://{key}`, `world://map`,
`audit://novel`, `codex://{id}`, the `guidance://` and `synthesis://` surfaces, and the
four MCP Apps UI surfaces (`ui://character-sheet`, `ui://codex`, `ui://lore`,
`ui://novel`) added for MCP Apps clients. These are read-only views into campaign state;
the tools above are how you change it.

Source: holonovel server source (`holonovel/src/index.ts`), spec §5 (server surfaces).

## See also

- [Home](Home) — the wiki front page
- [What Holonovel Is](What-Holonovel-Is) — why the engine enforces and the AI narrates
- [Badges](Badges) — the four badges and what each can do

_Last updated:_ <!-- @spec:date -->2026-09-10.
