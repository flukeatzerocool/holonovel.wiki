# Hats and Playing the Game

**How-to and reference.** For players and Game Masters. Covers the four hats,
character creation and management, dice and resolution mechanics, rules
lookup, player signals, combat, and every tool you use from the Player hat.

---

## The Four Hats

Holonovel enforces roles at the server level. Four hats, switched without
restart. Hat gating is not a prompt instruction — it is enforced server-side.
The response the player sees never leaks what the GM knows.

### Editing mode (no hat)

When no hat is active, you have full access to all tools. This is where you
set up the campaign:

> "Start a new game called the Dragon Tomb."
> "Load the Sunken Temple adventure."
> "Set the scene: the village of Marshfen. Evening. The innkeeper eyes the
> party with suspicion."
> "Create an NPC: Elder Myra, the village elder. She knows the marsh."

Build the world, create characters, load adventures, import lorebooks. When
everything is ready, activate a hat to begin the story.

### Player hat

> "Put on my Player hat. Let's play."

Wearing the Player hat means you are in the story. The AI's narrative role
becomes Game Master by default. Your tool surface narrows to player tools —
character sheets, dice rolls, rules lookups, action suggestions, player
signals, and shared lore. GM-only content vanishes. The enforcement is
server-side — even error messages are hat-filtered so GM-only spell names
don't appear in "Did you mean?" hints.

### Game Master hat

> "Put on the Game Master hat. I need to fix something."

Full access to every tool. You narrate, build the world, control NPCs, set
scenes, trigger lore, manage combat. The AI's narrative role becomes Player
by default — it inhabits the characters rather than running the table. Switch
to GM whenever you need to correct state, inject a complication, or look
behind the screen.

### Observer hat

> "Observer mode. Let the AI run the table."

The AI plays both Player and Game Master while you watch. You have read-only
access to the Novel. The engine proposes actions, the AI narrates outcomes,
and you step in for mechanical decisions at your chosen autonomy level.

---

## AI Role and Autonomy

### AI role

The AI's narrative role is the counterpart of your active hat by default:

| Your hat | AI role |
|----------|---------|
| Player | Game Master — narrates the world, runs NPCs, adjudicates rules |
| Game Master | Player — inhabits characters, describes intent, defers to you for outcomes |
| Observer | Both — plays Player and Game Master simultaneously |

You can lock the AI to a fixed role via the `TTRPG_AI_ROLE` environment
variable. With `TTRPG_AI_ROLE=game_master`, the AI always narrates as GM
regardless of your hat. With `TTRPG_AI_ROLE=player`, the AI always plays
characters.

### Autonomy

Configurable AI decision delegation via four sliders:

| Slider | Values | What it controls |
|--------|--------|-----------------|
| `level` | `full` / `mechanical_prompt` / `manual` | How much the AI auto-plays vs. defers to you |
| `confirmation` | `auto` / `confirm` / `prompt` | Whether the AI asks before making changes |
| `safety` | `safe` / `moderate` / `hardcore` | Content boundaries for AI narration |
| `creativity` | `predictable` / `standard` / `chaotic` | How much the AI introduces unexpected elements |

> "Set autonomy to full. Let the AI handle everything."
> "Autonomy: mechanical decisions only. I'll handle the roleplay."
> "Safety: hardcore. I want real stakes."
> "Creativity: chaotic. Surprise me."

Autonomy is Novel-scoped, GM-only, and persisted to disk. The `mechanical_prompt`
setting pauses only for TTRPG mechanics — world-model and narrative actions
are never paused.

---

## Characters

### Creating a character

> "Create a character. A half-elf rogue named Kael. Urchin background.
> Standard array stats."

The builder reads every stat, save, derived field, skill, and proficiency the
ruleset defines and walks you through creation. Two modes:

**Step-by-step.** Answer prompts for each step — stats, race, class,
background, name.

> "Create a character." (answer prompts one at a time)

**Quick creation.** Provide everything in one call:

> "Create a character. Half-elf rogue named Kael. Urchin background.
> Standard array stats. Focus on Dexterity and Charisma."

Both modes produce a complete character with all ruleset-defined statistics
and starting equipment. If the ruleset supports stat methods (roll 4d6 drop
lowest, standard array, point buy), choose your method during creation.

### Character sheet

> "Show me my character sheet."
> "Show Kael's sheet as ASCII."

The sheet is built from the ruleset — every stat, save, skill, feature, and
derived field the rulebook defines, rendered in the ruleset's own format and
order. The sheet is live — conditions, damage, and level-ups update it in
place.

Two formats: **Markdown** (readable tables) and **ASCII** (compact, fits in
narrow windows).

### Roster

Characters are stored in the roster — a permanent store that survives every
campaign and rebuild. Characters created in one Novel are available in every
future Novel.

> "Import Kael from the roster."
> "Import my fighter. And my wizard. Bring the whole party."

The roster stores baseline values — the character as built. Novel-specific
changes (conditions, damage, level-ups) stay with the Novel. Importing a
character creates a Novel copy — the roster baseline is unaffected.

### Personality and voice

> "Describe Kael: a cynical street kid who trusts no one but would die
> for the crew. Speaks in short, sharp sentences. Hates authority."
> "Set Kael's goals: buy a ship. Leave the city forever. Never go hungry
> again."
> "Give Kael these voice examples."
> "Context: threatened. 'You got three seconds to rethink your choices.'"
> "Context: faced with magic. 'That's... not natural. Stay back.'"

Personality, background, goals, and voice examples control how the AI
portrays your character. Enter them once — the AI remembers every time it
speaks for you.

---

## Dice and Resolution

Every roll shows its work. The engine enforces the rules. The AI narrates
the outcome.

### The basic pattern

You describe what you're doing. The AI translates it to the right roll.

> "I try to sneak past the guards."
> "I want to persuade the innkeeper to lower his price."
> "Attack the ogre with my longsword."
> "Dodge the falling rocks."

The engine picks the right roll type, reports every die face, every modifier
with its source, the total, the target (DC or AC), and the outcome band
(success, failure, critical).

### Roll types

**Skill checks.** For any ability or skill the ruleset defines.

> "Roll a Stealth check to sneak past the guards."
> "Make a Persuasion check. I want to talk down the mercenary."

**Saving throws.** For resisting effects — traps, spells, environmental
hazards.

> "Make a Dexterity save to dodge the trap."
> "Constitution save against the poison gas."

**Weapon attacks.** Attack rolls against AC, with advantage or disadvantage.

> "Attack the ogre with my longsword."
> "Attack with advantage — I'm flanking."

**Damage rolls.** After a hit lands, roll damage.

> "Roll damage. I'm attacking with my longsword."

### Roll transparency

Every roll reports:
1. Dice notation and individual die faces (e.g., `d20 = 15`)
2. Every modifier source and contribution (e.g., `Strength +3, Proficiency +2`)
3. Total and outcome (e.g., `Total: 20. Hit.`)
4. For advantage/disadvantage: both faces shown, used face distinguished
5. For critical hits/critical failures: flagged with damage multiplier

> `Dice: 2d20 = [17, 4], used: 17 (advantage)`
> `Modifiers: Strength +3, Proficiency +2`
> `Total: 22 vs. AC 15 — Hit.`
> `Damage: 1d8 = 6 + 3 (Strength) = 9 slashing`

### Deterministic RNG

RNG is seeded and deterministic. The same seed with the same input produces
the same result. Dispute an outcome, replay it with the same seed, get the
same result.

> "Roll that again with the same seed."

The session PRNG position advances on every roll. `init_combat` preserves
the session seed so initiative order is reproducible.

### Pre-narration validation

Before you see the AI's narration of a roll outcome, the engine validates
it against the mechanics. If the AI tries to describe a mechanically
impossible outcome — Fireball dealing too much damage, a spell being cast
without a slot, a condition being applied in defiance of stacking rules —
the narration is rejected with a corrective suggestion. You never see the
invalid narration.

---

## Action Suggestions

You don't need to memorize tool names. Describe what you want to do:

> "I want to climb the wall."
> "What can I do in combat?"
> "How do I talk my way past the guard?"

The engine maps your intent to ruleset-legal tools. Suggestions are
context-sensitive — they know the scene type, your conditions, your hat's
visible tools, and your character's capabilities.

The GM briefing also surfaces proactive **Available Actions** — the most
contextually relevant moves given the current scene, filtered by what your
character can actually do. In combat, this includes attacks, spells, and
special actions. In social scenes, it includes influence, insight, and
persuasion options.

---

## Rules Lookup

The server indexes every rule, spell, monster, class, race, and piece of
equipment in the ruleset. Look them up by name:

> "Look up Fireball."
> "What does the Grappled condition do?"
> "Show me the Rogue class."
> "Look up a longsword."
> "Search the rules for mounted combat."

**Full-text search.** `search_rules` returns match context, ordered by
relevance, with source anchors (file, heading path, line range).

**Canonical lookups.** `lookup_spell`, `lookup_equipment`, `lookup_monster`,
`lookup_class` return complete entries — every field the ruleset defines,
not a summary. Source quotes preserve original formatting.

**Source anchors.** Every lookup result includes the exact source — file
name, heading path, and line range — so you can verify the output against
the ruleset without re-running extraction.

---

## Player Signals

Structured, persistent control over the game's direction:

> "I want things to move faster." (pace)
> "Make this harder." (difficulty)
> "Set the tone: heroic fantasy, not grimdark." (tone)
> "I want more exploration, less combat." (focus)
> "Boundary: no body horror. No harm to children." (boundary)

Five axes, each with a value and a last-updated timestamp. Every signal
persists in the GM's briefing, shaping every response until you change it.
Signals don't get buried in chat history — they're part of the briefing
every turn.

> "Check my signals. What's currently set?"

The `register` signal separates in-character from out-of-character talk:

> "Register: meta. I have a rules question."

In meta register, tool output is bare mechanical information — no narrative
framing. Switch back to character register for in-character play.

---

## Combat (Player Perspective)

### Starting combat

> "Roll initiative. The goblins ambush from the treeline."

Combat creates a turn order, tracks conditions, assigns HP, and advances
automatically. You focus on tactics — the engine runs the turns.

### Your turn

On your turn, the GM briefing surfaces:
- The current round and turn number
- Your position in the turn order
- Active conditions on you and visible enemies
- Available actions — attacks, spells, special abilities
- Countdowns with remaining ticks

> "Attack the goblin shaman with my longsword."
> "Cast Fireball on the group of goblins."
> "Disengage and move to cover."

### Enemy turns

The AI narrates enemy actions. The engine enforces the mechanics — attack
rolls, saves, damage, conditions. Every roll shows its work.

### Conditions

Conditions apply on hit, on failed saves, and from environmental effects.
They expire on schedule — poisoned for 3 rounds, paralyzed for 1 round,
bleeding until healed. The engine tracks every condition's remaining
duration.

> "Am I still poisoned?"
> "What conditions are active on the goblin shaman?"

### Ending combat

Combat ends when all enemies are defeated, the party flees, or the GM
declares an outcome:

> "The goblins scatter into the trees. End combat: victory."
> "We're outmatched. End combat: the party retreats."

Ending combat records the outcome, increments the total rounds counter, and
returns the Novel to narrative play. Combat state is cleaned up — conditions
with combat-only duration expire.

---

## Knowledge Gating

Characters only know what they were present for. The engine tracks entity
presence per scene.

If your rogue scouts ahead alone, the rest of the party doesn't learn what
they discovered. The engine gates knowledge by who was present. An NPC
absent from a scene doesn't learn what happened there. Split-party play is
mechanically sound — no pretending characters don't know things.

The `register` signal (character vs. meta) separates in-character
communication from out-of-character discussion.

---

## Undo and Redo

> "Undo that."
> "Redo that."

Every mutation is a snapshot. Undo reverts the last step — 10 levels minimum
per hat. Redo puts it back. The undo stack survives server restarts.

Mutations clear the redo stack, matching standard undo/redo semantics. Undo
while a workflow is pending (character creation, adventure generation) raises
a `STATE_CONFLICT` error — complete or cancel the workflow first.

---

Last updated: 2026-08-09.
