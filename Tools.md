# Tools

**Reference.** For players, Game Masters, builders, and spec contributors who want
to know what the server can do. No prerequisites — this page describes the tools; you
don't need a running server to read it. You'll walk away with a complete catalog of
every tool the base holonovel server registers, grouped by function.

The holonovel server registers **127 tools**, **46 resources**, and **5 prompts**.
This page lists the tools. Installed ruleset packages register their own tools at
runtime under a `<slug>_` prefix (for example `mothership_search_rules`), so those
aren't listed here — run `help` or `list_rulesets` to see the live set for your server.
Resources and prompts are summarized at the end.

Each entry names the tool and what it does in one line. Access notes appear only where
a tool is restricted — otherwise it is callable by the active badge.

## Badges and workflow

| Tool | What it does |
|------|--------------|
| `set_badge` | Switch your active role: player, game master, observer, or editor. Always callable. |
| `respond` | Answer a pending workflow decision, such as confirming a campaign's end. |
| `undo` | Revert the most recent change, restoring the prior snapshot. |
| `redo` | Re-apply the most recently undone change. |
| `help` | List the tools available to you, optionally filtered by a search term. |
| `set_help_category` | Override the category a tool is filed under (Game Master only). |

## Novel lifecycle

| Tool | What it does |
|------|--------------|
| `create_novel` | Create a named campaign; it persists to disk. |
| `resume_novel` | Re-open a campaign from disk. |
| `switch_novel` | Change which campaign is active for your connection. |
| `end_novel` | Close the active campaign — deactivates the badge and removes the save after confirmation. |
| `rename_novel` | Rename the active campaign on disk (Game Master only). |
| `update_novel_description` | Set or clear the campaign's one-line description (Game Master only). |
| `list_novels` | List every campaign on disk with metadata. |
| `archive_novel` | Move a campaign to long-term, read-only storage (Game Master only). |
| `unarchive_novel` | Restore an archived campaign to active status (Game Master only). |
| `novel_info` | Show extended metadata for a campaign. |
| `clone_novel` | Make an independent copy of a campaign (Game Master only). |
| `export_novel` | Export the active campaign as JSON or Markdown (Game Master only). |
| `import_novel` | Import a previously exported campaign (Game Master only). |
| `set_genre` | Tag the campaign with a genre — noir, sci-fi horror, high fantasy, and more (Game Master only). |

## Characters

| Tool | What it does |
|------|--------------|
| `create_character` | Create a character — step-by-step, or quick-create from a name and class. |
| `stage_character` | Save an in-campaign character into the persistent roster for later import. |
| `import_character` | Bring a roster character into the active campaign. |
| `character_sheet` | Render a character's sheet as Markdown or ASCII. |
| `set_active_entity` | Choose which character you are currently playing. |
| `set_personality` | Set narrative personality fields for a character or NPC. |
| `set_voice_examples` | Set dialogue examples that shape how a character is voiced. |
| `remove_entity` | Remove a character from the active campaign (Game Master only). |
| `list_roster_characters` | List every character in the persistent roster. |
| `remove_roster_character` | Remove a character from the roster (Game Master only). |

## World model

| Tool | What it does |
|------|--------------|
| `command` | Run a parser command — go, look, take, open, and more — against the world. |
| `resolve_intent` | Resolve a spatial intent against the world without changing state. |
| `create_room` | Create a new room in the world model (Game Master only). |
| `remove_room` | Remove a room and everything it contains (Game Master only). |
| `create_thing` | Create a new object in the world model (Game Master only). |
| `remove_thing` | Remove an object from the world model (Game Master only). |
| `create_exit` | Create a directional exit between two rooms — the reverse is made automatically (Game Master only). |
| `remove_exit` | Remove a directional exit from a room (Game Master only). |
| `convert_source` | Populate an empty world model from hybrid text assertions (Game Master only). |

## Lookups and server health

| Tool | What it does |
|------|--------------|
| `search_rules` | Search the active ruleset's index for matching terms. |
| `suggest_actions` | Map a player's intent to the right world-model tool calls. |
| `spec_health` | Report build health, indexed counts, and resource URI completeness. |

## Rulesets

| Tool | What it does |
|------|--------------|
| `install_ruleset` | Install a ruleset package from a file bundle (Game Master or Editor only). |
| `remove_ruleset` | Remove an installed ruleset package (Game Master or Editor only). |
| `list_rulesets` | List installed rulesets with loaded-versus-installed state. |
| `bind_novel_ruleset` | Bind the active campaign to an installed ruleset (Game Master or Editor only). |

## Combat

| Tool | What it does |
|------|--------------|
| `init_combat` | Start a combat encounter (Game Master only). |
| `advance_combat` | Advance to the next turn in combat (Game Master only). |
| `end_combat` | End the active combat encounter (Game Master only). |
| `add_combat_participant` | Add a participant to active combat (Game Master only). |
| `remove_combat_participant` | Remove a participant from active combat (Game Master only). |

## Conditions

| Tool | What it does |
|------|--------------|
| `apply_condition` | Apply a condition to a character or NPC. |
| `remove_condition` | Remove a condition from a character or NPC. |

## Scene and narrative

| Tool | What it does |
|------|--------------|
| `set_scene_state` | Set the scene description, location, time, and atmosphere (Game Master only). |
| `set_narrative_directive` | Set the overarching focus for the current scene (Game Master only). |
| `set_party_presence` | Declare which characters are present in the current scene (Game Master only). |

## NPCs

| Tool | What it does |
|------|--------------|
| `create_npc` | Create a named NPC with optional description and personality (Game Master only). |
| `update_npc` | Update an existing NPC's fields, such as disposition (Game Master only). |
| `remove_npc` | Remove an NPC from the campaign (Game Master only). |

## Factions

| Tool | What it does |
|------|--------------|
| `create_faction` | Create a faction with goals, resources, and a progress clock (Game Master only). |
| `update_faction` | Update a faction's fields (Game Master only). |
| `remove_faction` | Remove a faction and its clock (Game Master only). |

## Secrets and knowledge

| Tool | What it does |
|------|--------------|
| `set_secret` | Create a secret that stays hidden until revealed (Game Master only). |
| `reveal_secret` | Make a secret known to a specific character (Game Master only). |
| `get_knowledge` | Return which secrets a character knows (Game Master only). |

## Relationships

| Tool | What it does |
|------|--------------|
| `set_relationship` | Set a directed relationship — ally, rival, mentor, and more (Game Master only). |
| `get_relationships` | Return every relationship involving a character (Game Master only). |

## Vows

| Tool | What it does |
|------|--------------|
| `set_vow` | Track a vow, quest, or obligation (Game Master only). |
| `mark_milestone` | Advance a vow's progress by one milestone (Game Master only). |
| `resolve_vow` | Close a completed vow with its outcome (Game Master only). |
| `forsake_vow` | Abandon a vow with a reason (Game Master only). |

## Countdowns

| Tool | What it does |
|------|--------------|
| `set_countdown` | Set a countdown timer (Game Master only). |
| `advance_countdown` | Advance a countdown by one tick (Game Master only). |
| `remove_countdown` | Remove a countdown timer (Game Master only). |

## Lore

| Tool | What it does |
|------|--------------|
| `set_lore_entry` | Log a lore entry for the campaign (Game Master only). |
| `update_lore_entry` | Update an existing lore entry's fields (Game Master only). |
| `remove_lore_entry` | Remove a lore entry (Game Master only). |
| `toggle_lore_entry` | Enable or disable a lore entry (Game Master only). |
| `set_lore_group` | Assign or remove a lore entry from a named group (Game Master only). |
| `suggest_lore` | Suggest lore from templates based on the current scene (Game Master only). |
| `export_lorebook` | Export the campaign's lore in interchange format (Game Master only). |
| `import_lorebook` | Import lore from JSON or Markdown — dry-run, merge, or replace (Game Master only). |

## Story journal

| Tool | What it does |
|------|--------------|
| `record_story` | Record a memory — a decision, moment, revelation, bond, or consequence (Game Master only). |
| `update_story` | Edit a journal entry by index (Game Master only). |
| `remove_story` | Delete a journal entry by index (Game Master only). |
| `list_stories` | List journal entries, optionally filtered by type (Game Master only). |
| `promote_story_to_lore` | Turn a journal entry into a lore entry (Game Master only). |

## Notes

| Tool | What it does |
|------|--------------|
| `set_note` | Create or update a key-value note, scoped to a badge. |
| `remove_note` | Remove a note you own by key. |
| `list_notes` | List notes with previews, filtered by your badge. |

## Server notes

| Tool | What it does |
|------|--------------|
| `set_server_note` | Create or update a note that spans every campaign (Game Master only). |
| `remove_server_note` | Remove a server-level note (Game Master only). |
| `list_server_notes` | List all server-level notes (Game Master only). |

## Pause and checkpoints

| Tool | What it does |
|------|--------------|
| `set_pause_context` | Save Game Master context for resuming a session later (Game Master only). |
| `get_pause_context` | Return the saved context plus a campaign-state summary. |
| `set_checkpoint` | Save a named checkpoint of the full campaign (Game Master only). |
| `list_checkpoints` | List all checkpoints for the active campaign (Game Master only). |
| `restore_checkpoint` | Restore a checkpoint, with confirmation (Game Master only). |
| `remove_checkpoint` | Remove a named checkpoint (Game Master only). |

## Guidance and narration

| Tool | What it does |
|------|--------------|
| `set_briefing_order` | Reorder the sections of the badge briefing (Game Master only). |
| `set_verbosity` | Set output to full or terse. Callable by any badge. |
| `compress_audit` | Return a Markdown summary compressing recent audit entries. |
| `compact_audit_log` | Alias for `compress_audit`. |
| `toggle_action_patterns` | Turn enrichment-derived action patterns on or off (Game Master only). |
| `present_choices` | Present structured choices to the player, resolved via `respond` (Game Master only). |
| `set_autonomy` | Set how independently the AI acts — level, confirmation, safety, creativity (Game Master only). |

## Adventures and generation

| Tool | What it does |
|------|--------------|
| `load_adventure` | Load an adventure module into the campaign (Game Master only). |
| `list_adventures` | List adventure modules with metadata. |
| `generate_adventure` | Generate an adventure scaffold from a one-line premise (Game Master only). |
| `generate_encounter` | Generate a scene, NPC, and lore entry from context (Game Master only). |
| `roll_on_table` | Roll on a random-generation table from the bound ruleset. |

## Play and signals

| Tool | What it does |
|------|--------------|
| `player_signal` | Send a narrative signal — pace, tone, difficulty, focus, or boundary — to the Game Master. |
| `ask_oracle` | Resolve uncertainty with a d100 roll against the Ask-the-Oracle ladder. Callable by Player and Game Master. |
| `session_recap` | Summarize recent session activity. |

## Codex

| Tool | What it does |
|------|--------------|
| `codex_set` | Create or update a typed codex entry that persists across campaigns (Game Master only). |
| `codex_list` | List codex entries by kind, filtered by visibility. |
| `codex_capture` | Capture a character's corrected voice profile to the codex (Game Master only). |
| `codex_import` | Import a codex entry — such as a voice profile or adventure — into the campaign (Game Master only). |

## Synthesis

| Tool | What it does |
|------|--------------|
| `synthesize` | Run synthesis against the campaign's state and vendor content (Game Master only). |
| `revert_synthesis` | Remove all synthesis state, restoring the pre-synthesis baseline (Game Master only). |
| `list_synthesis_items` | List synthesis items by module and tier. |
| `activate_synthesis_item` | Activate a synthesis item for the active campaign (Game Master only). |
| `deactivate_synthesis_item` | Deactivate a synthesis item without deleting it (Game Master only). |
| `toggle_synthesis_module` | Enable or disable an entire synthesis module (Game Master only). |
| `player_synthesize` | Create a player-authored synthesis item (Player badge only). |
| `player_remove_synthesis` | Remove a player-authored synthesis item (Player badge only). |
| `player_list_synthesis` | List player-authored synthesis items (Player badge only). |

## Prompts

The server ships five prompts, surfaced in your client's prompt list:

- **intro** — welcome and getting started.
- **badge_briefing** — the current badge's full briefing: scene, lore, signals, and turn handoff.
- **session_zero** — a guided agreement on tone, safety, and the crew before play.
- **novel_setup** — a three-step wizard: characters, story source, session zero.
- **run_workflow** — maps a natural-language intent to the right tool.

## Resources

The server registers 46 resource URIs for direct lookup — from `novel://current` and
`entity://{id}` through `room://{id}`, `npc://{id}`, `lore://{key}`, `world://map`,
`audit://novel`, `codex://{id}`, and the `guidance://` surfaces. These are read-only
views into campaign state; the tools above are how you change it.

Source: holonovel server source (`holonovel/src/index.ts`), spec §5 (server surfaces).

## See also

- [Home](Home) — the wiki front page
- [What Holonovel Is](What-Holonovel-Is) — why the engine enforces and the AI narrates
- [Badges](Badges) — the four badges and what each can do

_Last updated:_ 2026-08-29.
