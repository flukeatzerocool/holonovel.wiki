# Game Mastering

**How-to.** For Game Masters. You know how to play. This page covers every
GM tool — scenes, NPCs, lore, countdowns, combat, adventures, and safety nets.

## Novels

A Novel is your campaign container — one file on disk holding the party, NPCs,
scenes, lore, combat, and everything else. Multiple Novels coexist without leaks.

> "Start a new game called the Dragon Tomb."
> "Switch to my other campaign."
> "Resume the Ravenloft game."

Novels survive every server restart and rebuild. Export to JSON or Markdown,
import back with merge, replace, or dry-run. End a Novel and it moves to
`.trash/` with a configurable retention period — nothing is permanently deleted
unless you want it to be.

Source: spec §5.9 (REQ-088, REQ-095, REQ-096, REQ-117), README.md §3 (Novel,
State & Recovery).

## Setting the scene

> "Set the scene: a flooded ossuary. The air is thick with old incense.
> Water drips from the ceiling. Three stone sarcophagi line the walls."

The scene description governs lore trigger matching, action suggestion context,
and tool ordering in the GM briefing. Set location, time of day, and atmosphere
as structured fields. Scene types tag the narrative mode — combat, social,
exploration, neutral, or compound (e.g., "combat" + "social" for a duel amidst
negotiation).

Every scene change records a transition hook in the audit log. Narrative
countdowns tick automatically on scene transitions. Suppress the hook for
detail updates within the same scene.

Source: spec §5.6 (REQ-076, REQ-076a), §5.8 (REQ-087, REQ-125), README.md §3
(Narrative Management).

## NPCs

> "An acolyte named Sister Mora steps out of the shadows. She's terrified,
> not hostile."

NPCs carry stats, disposition, location, personality, and voice examples.
Voice examples are dialogue snippets tagged with scene context — they teach
the AI how the NPC speaks, not just what the AI knows about them. When the
NPC speaks in-character, examples render ahead of trait descriptions.

> "Make Sister Mora sound like this: [dialogue examples]"

Update NPCs on the fly. Remove them when they leave the scene. NPCs persist
in the Novel across server restarts.

Source: spec §5.6 (REQ-077, REQ-126, REQ-127), README.md §3 (Narrative
Management).

## Lore

Lore entries fire when keywords match the current scene. They appear in the
GM briefing at the right moment — no need to remember what's relevant.

> "When anyone mentions the ossuary, remind me: the drowned priests still
> pray down here."

Entries have configurable priority (sort order in briefing), stickiness
(stay visible for N briefings after keywords leave the scene), and hat scope
(GM-only or shared with players). A token budget caps lore output — when
entries exceed the budget, low-priority ones are omitted and reported.

Groups organize entries by theme — faction lore, location lore, plot threads.
`toggle_lore_entry` enables or disables individual entries without deleting them.

Source: spec §5.8 (REQ-083), README.md §3 (Narrative Management).

## Countdowns

Escalate tension on a schedule:

> "The ritual completes in five rounds. Start the countdown."
> "The ship hull buckles. It'll hold for three more hits."

Two types: **round** (decrements per combat round) and **narrative**
(decrements on scene transitions). Direction: decrement (counts down to zero)
or increment (progress clocks, counts up). Hat scope: GM-only for hidden
threats, shared for player-visible tension.

Expired countdowns fire an audit entry and free their name slot. A new
countdown with the same name creates a fresh timer — not a reactivation.

Source: spec §5.6 (REQ-073), §5.8 (REQ-125), README.md §3 (Narrative Management).

## Narrative directives

Standing instructions that shape every GM response:

> "The ossuary is sacred ground. Desecration will have consequences."
> "Sister Mora knows more than she's saying. She's watching the party."

Directives are stacked arrays — each has a label and instruction. Duplicate
labels replace the prior entry. They're GM-only; players never see them.

Source: spec §5.8 (REQ-081), README.md §3 (Narrative Management).

## Combat

> "Roll initiative. The goblins ambush from the treeline."

You list participants and dangers — the AI handles the rest. Turn order,
condition tracking, HP, automatic danger advancement. Tie-break: entity
before NPC before danger, then alphabetical. Combat state survives server
restarts. Bleeding stops when the rules say it does. Paralysis expires on
schedule. You focus on tactics.

End combat with an outcome — the AI records it and increments the total
rounds counter for session metadata.

Source: spec §5.6 (REQ-043), README.md §3 (Combat).

## Adventures and encounters

**Generate an adventure:**

> "Generate an adventure: a heist at the wizard's auction."

One sentence becomes a campaign scaffold — scenes, NPCs, hooks. The whole
outline in one call. Generated adventures are transient Novel artifacts,
distinct from indexed adventure modules.

**Generate encounters one at a time:**

> "Create an encounter: the party enters the flooded crypt."

Each encounter is a single undoable step — scene + NPC + lore entry, all
snapshotted together.

**Load adventure modules:**

> "Load the Dragon Tomb adventure."

Adventure modules are Markdown files in the `TTRPG_ADVENTURE` directory.
They follow the Adventure Module Format — see [Adventure Modules](Adventure-Modules)
for the reference.

Source: spec §5.6 (REQ-079, REQ-132), README.md §3 (Adventures & Encounters).

## Export and import

> "Export the entire campaign."

Export your Novel as JSON or Markdown — a single file containing every
character, NPC, scene, lore entry, countdown, and combat state. Import
with three modes:

- **dry-run** — validate without changing state
- **merge** — add entries, skip conflicts
- **replace** — overwrite everything

Round-trip fidelity is guaranteed — export as Markdown, re-import, get
the same state.

Source: spec §5.9 (REQ-096), Appendix Q (Novel Interchange Format).

## Session tools

> "Recap the session."
> "How's the game looking?"

Session recaps summarize recent activity. `spec_health` reports per-Novel
metrics — NPC count, lore count, audit log size, snapshot depth, file size,
and a `healthy` flag.

Source: spec §5.9 (REQ-093, REQ-097).

## See also

- [Adventure Modules](Adventure-Modules) — adventure file format reference
- [Lorebooks](Lorebooks) — lorebook interchange format
- [Playing the Game](Playing-the-Game) — the player side

Last updated: 2026-08-08.
