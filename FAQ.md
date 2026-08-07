# FAQ

**Reference.** Common problems and their solutions. If your question isn't here,
open an [issue](https://git.gay/flukeatzerocool/Holonovel/issues).

## Setup

### My MCP client doesn't see the server tools

1. Check the path in your client config. The `cwd` field must point to the
   `dnd5e/` directory — an absolute path, not relative.
2. Check that `npm install && npm run build` completed without errors.
3. Restart your MCP client. The server logs handshake details on startup — check
   your client's connection logs.
4. Verify the server starts: `cd dnd5e && npx tsx src/index.ts`. It should print
   connection info.

### "Cannot find module" or import errors

Run `npm install` in the `dnd5e/` directory. All dependencies are listed in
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

### I can't switch to the Player hat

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
- [Game Mastering](Game-Mastering) — GM tools and workflows
- [Building a Server](Building-a-Server) — build process reference
- [Updating a Server](Updating-a-Server) — spec-driven updates

Last updated: 2026-08-06.
