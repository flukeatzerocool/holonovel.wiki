# Lorebooks

**Reference.** For Game Masters and builders. Lorebooks are keyword-triggered lore
collections you can export, share, and import — the worldbuilding you carry between
campaigns.

## What lorebooks are

A lorebook is a collection of lore entries — keyword-triggered facts, descriptions,
reminders, and secrets — exported into an interchange format. Export your Novel's
lore as a file. Import someone else's. Merge into an existing campaign. Markdown
format entries are human-readable; the format is round-trippable — export as
Markdown and re-import to restore all metadata.

Lorebook export excludes mechanical state — no HP, conditions, or combat position.
It's pure worldbuilding.

Source: spec Appendix L, REQ-094.

## Exporting

> "Export the lorebook."

Export produces two formats:

- **JSON** — SillyTavern-compatible World Info array. Machine-readable.
- **Markdown** — human-readable entry document with metadata embedded in HTML
  comments. Round-trippable.

## Importing

> "Import this lorebook." (with pasted content)

Three modes:

| Mode | Behavior |
|------|----------|
| **dry-run** | Validate the lorebook without changing state. Reports conflicts, duplicates, what would change. |
| **merge** | Add entries. Skip conflicts (entries with matching keys). Existing entries unchanged. |
| **replace** | Overwrite all lore entries. Existing lore is replaced wholesale. |

Import auto-detects JSON vs. Markdown format. Non-lore entries found during import
are preserved as inert reference content — they don't trigger but remain in the
lorebook for future reference.

Source: REQ-094.

## Entry metadata

Every lore entry carries these fields:

| Field | Description |
|-------|------------|
| `key` | Unique identifier within a Novel |
| `content` | The lore text — what the GM sees when triggered |
| `triggers` | Keywords that activate the entry when they appear in scene text |
| `hat_scope` | `game_master` (GM only) or `shared` (visible to players) |
| `priority` | Sort order in briefing — higher numbers surface first |
| `sticky` | Number of briefings the entry persists after keywords leave the scene |
| `enabled` | Whether the entry is active — toggle off to suppress without deleting |
| `group` | Named group for organization — faction lore, location lore, plot threads |

## Markdown format

Markdown export embeds metadata as a JSON object within an HTML comment on the line
immediately following each entry heading:

```markdown
## tavern_rumor
<!-- holonovel-meta: {"triggers":["innkeeper","tavern"],"hat_scope":"game_master","priority":5,"sticky":2,"enabled":true,"group":"locations"} -->
The innkeeper at the Rusty Nail knows more about the missing caravan than she
lets on. She was the last to see the merchant before he left town.

## ossuary_secret
<!-- holonovel-meta: {"triggers":["ossuary","drowned priests"],"hat_scope":"shared","priority":3,"sticky":0,"enabled":true,"group":"locations"} -->
The drowned priests still pray down here. They will not harm anyone who
leaves an offering at the altar.
```

Round-trip fidelity is guaranteed: `export_lorebook(markdown) → import_lorebook`
produces entries indistinguishable from the `export_lorebook(json) → import_lorebook`
round-trip.

Source: spec Appendix L (metadata contract, round-trip fidelity).

## Lorebook groups

Entries can be assigned to named groups:

> "Put the tavern_rumor entry in the 'locations' group."
> "Show me all entries in the 'factions' group."

Groups help organize large lorebooks. Use them to separate faction lore from
location lore, plot threads from background worldbuilding. The `lore://groups`
resource lists entries by group.

Source: REQ-083, REQ-022.

## Workflow

1. **Build your world.** Create lore entries during play — locations, NPCs,
   factions, secrets.
2. **Export.** `export_lorebook` produces a portable file.
3. **Share or archive.** The file is your worldbuilding — back it up, share it,
   import it into a new campaign.
4. **Import.** `import_lorebook` with `merge` to add to an existing campaign or
   `replace` to start fresh with a known world.

## See also

- [Game Mastering](Game-Mastering) — creating and managing lore entries in play
- [Adventure Modules](Adventure-Modules) — adventure module format

Last updated: 2026-08-06.
