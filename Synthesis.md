# Synthesis

**Reference.** For Game Masters. Synthesis enriches your server with community GM advice,
lore templates, and action patterns. It is an optional workflow — your server works
without it. Activate what matters to you.

## What Synthesis is

Synthesis runs during the Build workflow (or independently as a post-build step) and
produces guidance material — not rules, not mechanics. The output appears in badge
briefings as supplementary content, tagged by provenance so you know where every
suggestion came from.

Ruleset Wisdom is build output, active by default. Three synthesis source categories
follow: external and internal synthesis are inert until the GM activates them, while
player-authored items are active immediately. Each source activates independently;
Ruleset Wisdom and player-authored items persist through revert.

Source: spec §11 (REQ-260 through REQ-268).

## Source layers

### Ruleset Wisdom (build output)

Curated play advice and reference material from established TTRPG communities. Processed
at build time alongside ruleset extraction. Active by default. Survives
`manage_synthesis (action: revert)`. Examples:

- Dungeon World SRD (GM principles, fronts, moves)
- Ironsworn: Starforged SRD (vows, progress tracks, oracle moves)
- Sly Flourish Lazy GM (encounter design, campaign planning)
- The Alexandrian (node-based design, Three Clue Rule, faction intrigue)

Source: spec §11.4 (REQ-225, REQ-227).

### External Synthesis (web research)

Community play advice, actual-play breakdowns, and GM discussion gathered from web
sources. Tagged `[supplementary]`. Removed by `manage_synthesis (action: revert)`. Inert
by default — activate it explicitly when you want it.

Source: spec §11.1 (REQ-227).

### Internal Synthesis (Novel-generated)

Synthesized from your own Novel state — lore entries, NPC backgrounds, faction goals,
story journal entries, scene history. Tagged `[supplementary]` with `novel://` source
URIs. Generated on demand and inert by default. Removed independently from external
synthesis.

Source: spec §11.2.

### Player-authored items

The GM can add guidance directly. Player-authored items carry the `[player]` tag and are
active immediately. They persist through `manage_synthesis (action: revert)` and can be
deactivated individually.

Source: spec §11 (REQ-260, REQ-260e).

## Output modules

Ruleset Wisdom and synthesis sources produce content across seven output modules:

| Module | What it provides |
|--------|-----------------|
| **Voice examples** (`voice_examples`) | Dialogue patterns from example-of-play, matched to NPC archetypes |
| **Briefing order** (`briefing_order`) | Recommended ordering for the badge briefing sections |
| **Lore templates** (`lore_templates`) | Keyword-triggered lore entries for common RPG situations — taverns, dungeons, wilderness travel |
| **Action patterns** (`action_patterns`) | Suggested player actions matched to scene types — combat tactics, social gambits, exploration moves |
| **Supplementary guidance** (`supplementary_guidance`) | General GM and player play advice, with anti-pattern warnings |
| **Adventure advice** (`adventure_advice`) | Genre-specific advice for horror, mystery, action, and adventure design |
| **Narrative voices** (`narrative_voices`) | Narrative voice profiles drawn from inspirational media |

Source: spec §11.1 (REQ-080, REQ-159, REQ-225).

## Activating Synthesis

Synthesis activates through natural language during the Build workflow or standalone:

> "Synthesize the server with community GM advice."
> "Run external synthesis, focused on dungeon design."
> "Generate internal synthesis from the current campaign state."
> "Add a player-authored note: the ossuary floods when the third bell rings."

Use `manage_lore (action: suggest)` to get context-specific suggestions during play based on
the current scene, NPCs, and lore.

## Reverting

> "Revert all Synthesis content."

External and internal synthesis revert independently. Ruleset Wisdom and player-authored
items survive revert. The server returns to its pre-synthesis state.

Source: spec §11 (REQ-265).

## See also

- [Building a Server](Building-a-Server) — the full build pipeline
- [Game Mastering](Game-Mastering) — the GM tool surface
- [Codex](Codex) — your worldbuilding vault

_Last updated:_ <!-- @spec:date -->2026-12-13.
