# Playing the Game

**How-to.** For players. You have a character and a Novel is active.
This page covers everything you can do from the Player hat.

## Hats

Two hats, switched without restart. The AI narrates as Game Master. You play
as Player.

> "Put on my Player hat. Let's play."

The Player hat sees your character sheet, dice results, shared lore, and your
action suggestions. GM-only content — NPC stats, hidden lore, countdowns,
GM directives — is invisible. The enforcement is server-side, not a prompt.
Switch to GM when you need to fix state or inject a complication.

> "Switch to the Game Master hat. I need to fix something."

When no hat is active (before session zero), you have full access to set up
Novels, import characters, and load adventures.

Source: spec §5.5 (REQ-031, REQ-032, REQ-066). Hats are a narrative-integrity
feature, not a security boundary — `set_hat` is always callable by design for
solo play (spec Appendix P).

## Characters

**Creating.** Walk through step by step:

> "Create a character. A half-elf rogue."

The AI asks you about stats, race, class, background, and name. Answer each
prompt. Or create in a single call:

> "Create a character. Half-elf rogue named Kael. Urchin background.
> Standard array stats."

Both modes produce a complete character with all ruleset-defined statistics
and starting equipment.

**Importing.** Characters created previously live in the roster — a permanent
store that survives every campaign and rebuild:

> "Import my fighter from the roster."

**Sheets.** View your character sheet anytime:

> "Show me my character sheet."

The sheet isn't a template — it's built from your ruleset. The builder
reads every stat, save, and derived field the rulebook defines, then
renders them in the ruleset's own format and order. D&D gets your six
abilities and proficiency bonus. Mothership gets your four stats and
Stress. If the ruleset doesn't provide a character sheet at all, the
spec designs one from the entity model extracted during discovery.

Outputs in Markdown (readable) or ASCII (compact). The sheet is always
live — every condition, wound, and level-up updates it in place.

You can also feed the Convert workflow a character sheet from your
group's PDF or template. The builder indexes it alongside the ruleset
as a reference resource.

Source: spec §5.1 (REQ-004a — ruleset baseline format, REQ-060 —
comprehensive output), spec §5.4 (REQ-104 — dual-mode creation),
spec §6.2 (character sheet intake).

## Dice

Every roll shows its work. You see the die faces, the modifiers, the target.

> "Make a Dexterity save to dodge the trap."
> "Roll a Stealth check to sneak past the guards."
> "Attack the ogre with my longsword."

The AI translates your intent into the right roll. Advantage flips two dice.
Critical hits double damage. RNG is seeded — the same seed with the same
input always produces the same result. Dispute an outcome, replay it, get
the same result. The AI narrates. The dice decide.

Saving throws, skill checks, and weapon attacks all follow the same pattern:
you describe what you're doing, the AI picks the right tool and reports
the outcome with full transparency.

Source: spec §5.1 (REQ-003 — roll transparency), README.md §3 (Dice).

## Action suggestions

You don't need to memorize tool names. Describe what you want to do:

> "I want to sneak past the guards."
> "What can I do in combat?"

The AI maps your intent to ruleset-legal tools. Suggestions are
context-sensitive — they know the scene type, your conditions, and your
hat's visible tools. Multiple plausible tools may be returned for ambiguous
intents. Unrecognized intents return an empty list — no guesswork.

Source: spec §5.3 (REQ-023), §5.8 (REQ-084), README.md §3 (Action Suggestions).

## Looking up rules

The server indexes every rule, spell, monster, class, and piece of equipment
in the ruleset. Look them up by name:

> "Look up Fireball."
> "Search the rules for grappling."
> "What can a level 3 rogue do?"

Every result cites a source page. Full-text search returns match context,
ordered by relevance. Canonical lookups include pointers to related sections
when the source text cross-references them.

Source: spec §5.1 (REQ-113), §5.2 (REQ-111), §5.3 (REQ-110, REQ-112), §5.8
(REQ-114) — rules access, README.md §3 (Rules Access).

## Player signals

You control the game's direction. Send structured signals that persist in the
GM's briefing and shape every response until you change them:

> "I want things to move faster." (pace)
> "Make this harder." (difficulty)
> "Boundary: no body horror." (boundary)
> "I want more exploration, less combat." (focus)

Five axes: pace, difficulty, tone, focus, and boundary. Each signal carries
the value you set and when you last updated it. Signals don't get buried in
chat history — they're part of the GM's briefing every turn.

Source: spec §5.6 (REQ-069, REQ-128), README.md §3 (Player Signal).

## Undo and redo

> "Undo that."

Every mutation is a snapshot. Undo reverts the last step — 10 levels minimum
per hat. Redo puts it back. The undo stack survives server restarts.
Mutations clear the redo stack, matching standard undo/redo semantics.

Source: spec §5.6 (REQ-041, REQ-116). README.md §3 (State & Recovery).

## See also

- [Getting Started](Getting-Started) — setup and first session
- [Game Mastering](Game-Mastering) — the other side of the screen
- [FAQ](FAQ) — common issues

Last updated: 2026-08-08.
