# Playing Torre Nosferatu

**Tutorial.** For new players. You have Holonovel installed and an MCP client
connected, as described in [Getting Started](Getting-Started). By the end, you'll
have started the bundled starter Novel, understood its candle-and-key loop, and
known how to resume, remove, or reset it.

## What Torre Nosferatu is

Torre Nosferatu is a ruleset-free gothic-horror Novel that ships with a fresh
Holonovel install. You wake at the top of a seven-place tower with one candle
and no memory of climbing. Each place hides a key to the stair down. The wax
burns with every step. Five strangers are hunting the same exit, each on their
own clock. Count Orlok rides the edge of your candle and never crosses it.

The tower is authored, not generated. Rooms, items, and changes persist.
Backtracking returns you to the place you altered, not a fresh one. The Novel
holds 36 rooms across seven named places and the threshold, six NPCs, 14
countdowns, and 17 lore entries. It starts with 21 of 42 wax; seven bundles add
three each, and the designed descent is 35 transitions.

Source: REQ-565, `holonovel/content/torre-nosferatu.source.json`.

## Why start here

You do not need a rulebook, a converted PDF, or a built ruleset. The starter
teaches the parts every Holonovel game shares:

- Moving through a persistent world model.
- Reading scene state and sensory description.
- Talking to NPCs who remember what you did.
- Watching a countdown change the pressure.
- Discovering lore by keyword rather than by exposition.

The Spire, the arrival room, is a gentle tutorial: the first wax, the first
portrait, and the first choice. Each place below adds one decision that is not
walking — a bargain, a trap, a rival's cache — and the difficulty is the
decision, not route recall.

## Start it

On the first start of a data directory, the server copies the packaged Novel
into `novels/torre-nosferatu.json` and writes a sentinel at
`starter-seeded.json`. The seed runs before the server lists Novels, so the
starter is available immediately.

> "List my novels."

> "Switch to Torre Nosferatu."

If the Novel is already active, resume it by name:

> "Resume Torre Nosferatu."

The server's data directory is set by `TTRPG_DATA_DIR`. It defaults to the
per-OS user-data location; an existing `.holonovel-state` beside the server is
preserved.

### Opt out

Set `TTRPG_STARTER_NOVEL=off` before the first start to skip the seed. The values
`none` and `false` also opt out.

### Bring it back after deleting it

Deleting the Novel is sticky: the sentinel stops the server from recreating it.
To seed it again, stop the server, remove both files, and restart:

```sh
rm .holonovel-state/novels/torre-nosferatu.json
rm .holonovel-state/starter-seeded.json
```

The server seeds the Novel only when both the save and the sentinel are absent.

### Put on the Player badge

The seeded Novel starts on the Editor badge (`none`), which sees everything
the Game Master sees. Put on the Player badge before you play:

> "Put on my Player badge. Let's play."

The Player badge sees shared lore and what the character has learned; the
Editor badge remains available for inspecting state and editing the Novel.

## The seven places

| Floor | Place | Survivor | The decision |
|---|---|---|---|
| 7 | The Long Gallery | — | The painted key or the Mirror Room |
| 6 | The Counting House | Nadja | The ledger, the boxes, or her terms |
| 5 | The Velvet Salon | Ilona | Her candle or the boudoir key |
| 4 | The Vitrine | Sister Marta | The jar or a page for the combination |
| 3 | The Long Table | Vlask | The tallow vat or the dry stores |
| 2 | The Sleepers | Petr | Wake him or search the bell room |
| 1 | The Muster | Nadja's clock | Pay, force the bar, or find the guard-room key |

The threshold, **Beyond the Threshold**, lies past The Antechamber's exit.

## The loop

1. **Find the light.** Wax is the clock. Seven bundles add three each; the
   designed path leaves two wax after the hazards.
2. **Find the key.** Each place's key unlocks the stair down. The main room
   connects to both the key room and the hazard; the hazard is on the only
   winning route, and the stair stays locked until the key is in hand.
3. **Choose the company.** The five survivors trade, hoard, and race on clocks.
   A bargain or threat can retreat a cache; a wax reserve that fires turns the
   survivor hostile.
4. **Watch the weather.** Dread is the tower's mood. It rises with cruelty and
   with time, and it changes how close Orlok can come.
5. **Reach the ground floor.** The front door is the only exit. Escape on your
   own light, not another's wake.

When the candle gutters, Orlok closes the last of the dark. A snuff with no
match to relight it does the same. He does not chase; he collects.

## The cast and the threat

The survivors are Vlask the hoarder, Sister Marta the archivist, Ilona the
bitten, Petr the innocent, and Nadja the rival. Each has a voice, a goal, a wax
reserve, and a cache clock. Count Orlok is the sixth.

Orlok is not a combat encounter. He is the consequence of running out of light.
He speaks rarely, only when Dread shifts, and never explains himself. The
outline is the character: a long, thin silhouette at the edge of the flame.

## A spoiler-safe walkthrough

The starter's story beats are setup, escalation, turning point, and climax. The
details below stay behind a spoiler fold.

<details>
<summary>Open the four-beat walkthrough</summary>

1. **Setup — The Spire.** You wake at the top. The first wax is within reach,
   the portrait watches, and the sealed stair up is a dead end. The floor
   teaches "find wax, keep the flame" without naming a mechanic.
2. **Escalation — The Long Gallery and The Counting House.** The mirror gives
   back the room and not you. Nadja sells the ledger answer and races you to
   the strongroom cache. The first survivor choice is whether to pay her or
   outwalk her clock.
3. **Turning point — the middle places.** Ilona trades light for passage and
   drains wax when lit; Marta trades the jar's combination for a page; Vlask
   sells wax and strips the tallow. Dread reads as weather, and the caches fire
   if you linger.
4. **Climax — The Sleepers and The Muster.** Petr's kindness costs wax, the
   bell room offers the second key, and the last floor asks you to pay Nadja,
   force the bar, or reach the guard-room key before her final clock. The
   ending is earned by the light you kept, not by a roll.

</details>

## What carries forward

The starter is a normal Novel. You can export it, checkpoint it, clone it, or
capture its NPCs and rooms to the Codex. Nothing about it is a demo mode.

> "Export the campaign."

> "Capture Vlask to the Codex."

Characters created in the starter live in that Novel. The permanent roster is
separate; import a character into the Novel if you want to keep playing them
elsewhere.

## Troubleshooting

**The starter is missing.** Check that `TTRPG_STARTER_NOVEL` is not set to
`off`, `none`, or `false`, and that the server had write access to its data
directory on first start.

**The starter came back after I deleted it.** That should not happen: the
sentinel at `starter-seeded.json` marks the data directory as already seeded.
If you delete only the Novel and keep the sentinel, the server does not recreate
it. To seed it again, remove both files.

**I want a different starter.** Set `TTRPG_STARTER_NOVEL` to the slug of another
packaged Novel, or to `off` and create a Novel by hand.

## See also

- [Getting Started](Getting-Started) — install and connect a client
- [Novels](Novels) — the full campaign lifecycle
- [Codex](Codex) — keep the people and places for another campaign

_Last updated:_ <!-- @spec:date -->2026-12-12.
