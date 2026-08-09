# FAQ

**Reference.** Common problems and their solutions. If your question isn't here,
open an [issue](https://git.gay/flukeatzerocool/Holonovel/issues).

## Coming from other tools

### I'm coming from AI Dungeon / Character.AI / raw ChatGPT

You already know the appeal: open a website, start typing, the world responds.
Holonovel does the same thing — you type what you want, the AI narrates. The
difference is everything behind the narration.

In an AI-only RPG, mechanics exist only as text in the chat window. The AI can
and will forget hit points, conditions, and what happened 20 messages ago. In
Holonovel, an engine on your machine enforces every rule. Conditions don't
vanish. Characters die at zero HP. The dice show their work. Your campaign
survives server restarts because it's a structured save file, not a chat log.

The setup is slightly more involved — you install Node.js and clone the repo —
but once it's running, the experience is "you talk, it responds" just like
you're used to. Start with [Getting Started](Getting-Started).

### I'm coming from SillyTavern

You're used to character cards, WorldInfo entries, and prompt engineering to
keep the AI in-character. Holonovel replaces prompt engineering with engine
enforcement.

NPCs have structured memory — dispositions that evolve from player actions,
knowledge gated by what they were present for. Voice examples teach the AI
how an NPC speaks without you needing to write "stay in character" instructions.
Lore entries trigger automatically when keywords match the scene — like
WorldInfo entries that fire at the right moment without you remembering to
reference them. Hats enforce narrative roles server-side, not through
prompts — switch to Player and GM secrets actually vanish.

What you lose: the character card ecosystem, fine-grained prompt controls,
and the wide character trading community. What you gain: rules that actually
stick, mechanics enforced by code, and a world that remembers.

### I'm coming from a VTT (Foundry, Roll20, Fantasy Grounds)

VTTs automate mechanics beautifully — click to attack, auto-calc damage,
dynamic lighting and fog of war. Holonovel automates narrative — the AI
describes the scene, voices the NPCs, and narrates the outcome of every
roll.

You don't build maps in Holonovel. You describe them. There are no tokens
to position. You say "I move to flank the goblin" and the AI narrates the
result. The engine still enforces every mechanic — initiative, AC, hit
points, conditions — but the interface is conversation, not a tactical grid.

Holonovel doesn't replace your VTT for tactical combat with a group. It's
built for solo play with natural-language interaction. Think of it as the
missing half: your VTT does mechanics, Holonovel does narration.

## Setup

### My MCP client doesn't see the server tools

1. Check the path in your client config. The `cwd` field must point to the
   `dnd5e-holonovel/` directory — an absolute path, not relative.
2. Check that `npm install && npm run build` completed without errors.
3. Restart your MCP client. The server logs handshake details on startup — check
   your client's connection logs.
4. Verify the server starts: `cd dnd5e-holonovel && npx tsx src/index.ts`. It should
   print connection info.

### "Cannot find module" or import errors

Run `npm install` in the `dnd5e-holonovel/` directory. All dependencies are listed in
`package.json`.

### I get "command not found: npx" or "command not found: tsx"

You need Node.js 20 or newer. `node --version` to check. Get it at
[nodejs.org](https://nodejs.org). `npx` ships with Node. `tsx` is installed
by `npm install`.

## Playing

### My character disappeared

Characters in the roster are permanent. Characters imported into a Novel live
in that Novel. If you started a new Novel, import your character again:

> "Import my fighter from the roster."

If you ended the Novel without exporting, the Novel file is in `.trash/` with
a configurable retention period (default: 30 days). Move it back to restore.

### I can't switch hats

Hats require an active Novel. If you haven't created one:

> "Start a new game called My Campaign."

If a workflow is pending (e.g., character creation), complete or cancel it first:

> "Cancel character creation."

### My dice roll seems wrong

Every roll shows its work — die faces, modifiers, target. Check the output.
If the modifier looks wrong, check your character sheet:

> "Show me my character sheet."

If the seed is deterministic (same seed = same result), verify you're not
reusing a seed from an earlier roll.

### The AI narrated something mechanically impossible

This shouldn't happen — the pre-narration validation gate intercepts mechanically
impossible narration before you see it. If you do see one, it's a spec violation.
Report it as a bug. The engine should have rejected it.

## Game Mastering

### My lore entry isn't triggering

1. Check the triggers match the scene text exactly (case-insensitive, word
   boundaries respected).
2. Check the entry is enabled: `toggle_lore_entry` may have disabled it.
3. Check the token budget: if lore entries exceed `TTRPG_MAX_LORE_TOKENS`,
   low-priority entries are omitted. `spec_health` reports suppression counts.
4. Check hat scope: `game_master` entries don't appear in Player hat briefing.

### Combat state was lost after restart

Combat state should survive restarts. If it didn't:

1. Check that `TTRPG_NOVEL` is set to the correct Novel slug.
2. Check `spec_health` for corruption warnings — a corrupt state file triggers
   structured recovery (auto-restore from `.bak`).
3. If both primary and backup are corrupt, the server reports which keys could
   not be parsed. Export what you can, start a fresh Novel, and re-import.

Source: REQ-065, REQ-092.

### My countdown didn't fire

Check the countdown direction and tick type. Round countdowns only decrement
on `advance_combat()`. Narrative countdowns decrement on scene transitions
(if `on_scene_transition` is set) or on `advance_countdown()`.

Expired countdowns are removed from the active set — they don't tick again.
Create a fresh countdown with the same name.

Source: REQ-073, REQ-125.

### How does World in Motion work?

The engine autonomously advances faction agendas and NPC goals between scenes.
You see proposed changes in the `World in Motion` section of your GM briefing.
Accept them all, modify individual proposals, or defer everything. The engine
never changes state without your approval — it proposes, you decide.

Source: REQ-233a.

### How does Campaign Memory differ from lore?

Campaign Memory is automatic — the engine records facts from your tool calls
(creating NPCs, setting scenes, advancing combat) without you doing anything.
Lore is manual — you create entries with specific triggers for specific moments.
Campaign Memory gives you a searchable record of "what actually happened."
Lore gives you "what you want to remember at key moments."

Source: REQ-310, REQ-083.

## Building

### The build keeps failing in the convergence loop

1. Check RULESET_MODEL.md for defect log entries — low-confidence extractions
   are flagged there.
2. The viability pre-check may have warned about low mechanical density (below
   30% of sections). Try a different source or a more structured ruleset.
3. Check DECISIONS.md for the specific convergence metrics that failed.
   Each failure maps to a metric — the Gauntlet handshake sends failures back
   into Phase 2 for targeted correction.
4. If `production` mode is struggling, try `quick` mode for inner-loop iteration.
   It skips assumption audits and cross-model audits but still gates on the Gauntlet.

Source: spec §6.3, §6.5, §6.6.

### The Gauntlet fails with "no improvement"

After two stalled Gauntlet iterations (total failures not decreasing, no blocking
scenario downgraded), the builder stops. Residual failures are logged in
DECISIONS.md. Blocking failures must be resolved — the build is incomplete until
they pass. Non-blocking failures are accepted limitations.

Source: spec §6.6 (exit criteria).

## See also

- [Getting Started](Getting-Started) — setup walkthrough
- [What Holonovel Is](What-Holonovel-Is) — the architecture and why it works
- [Game Mastering](Game-Mastering) — GM tools and workflows
- [Building a Server](Building-a-Server) — build process reference
- [Updating a Server](Updating-a-Server) — spec-driven updates

Last updated: 2026-08-09.
