# Getting Started

**Tutorial.** For new players. You need Node.js 20+ and an MCP client.
By the end, you'll be playing D&D 5e with an AI Game Master — no commands to memorize.

## How it works

You type what you want to do. The AI narrates the result. The engine enforces the rules
behind the scenes. You never need to know what `roll_weapon_attack` is. You say
"Attack the ogre with my longsword" and the engine rolls the dice, checks your stats,
applies damage, and the AI tells you what happened.

## Prerequisites

1. **Node.js 20 or newer.**
   ```sh
   node --version
   ```
   Get it at [nodejs.org](https://nodejs.org) if you don't have it.

2. **An MCP client.** Opencode, Claude Desktop, Continue.dev, or Cursor.
   Holonovel is built and tested with DeepSeek on Opencode Go.

3. **This repository.** Clone it or download it — you only need the `dnd5e-holonovel/`
   directory to play.
   ```sh
   git clone ssh://git@git.gay/flukeatzerocool/Holonovel.git
   ```

Source: README.md §2, §6 ("Try it now," "Contribute").

## Install the D&D 5e server

```sh
cd Holonovel/dnd5e-holonovel
npm install
npm run build
```

That's it. The server is built. It indexes 1,817 entries — every spell,
monster, class, and mechanic from the D&D 5e SRD v5.1.

## Connect your MCP client

Add this to your MCP client's config. For Opencode, that's
`~/.config/opencode/opencode.json`:

```json
"dnd5e-holonovel": {
  "type": "local",
  "command": ["npx", "tsx", "src/index.ts"],
  "cwd": "/path/to/Holonovel/dnd5e-holonovel",
  "environment": {
    "TTRPG_NOVEL": "default"
  },
  "enabled": true
}
```

Replace `/path/to/Holonovel/dnd5e-holonovel` with the actual path on your machine.

Restart your MCP client. The server's tools, resources, and prompts should appear
in your client's tool list. If you don't see them, check the client's connection
logs — the server logs handshake details on startup.

Source: README.md §2 (config example verified against live dnd5e server).

## Your first session

Open a fresh conversation. Your AI now has access to every D&D 5e rule and tool.
Here's what you say:

> "Start a new game called the Dragon Tomb."

The AI creates a Novel — a persistent save file on disk. Everything that happens
next — characters, scenes, NPCs, combat — lives in that file and survives every
server restart and rebuild.

> "Create a character. A half-elf rogue."

The AI walks you through character creation step by step. Answer the prompts.
When it's done, your character is permanent — stored in the roster, importable
into any future game.

> "Put on my Player hat. Let's play."

The Game Master hat is the AI narrator. The Player hat is you. Hats are enforced
server-side — switch to Player and GM secrets vanish. You can always switch back
to GM with "Put on the Game Master hat" if you need to fix something. Or switch
to Observer hat to let the AI run the whole table while you watch.

Your AI Game Master answers. You're playing.

Source: spec §1 (play model), spec §5.5 (hats and access), README.md §3
(Novel, Character, Hat).

## Also available

This repo ships two more servers:

- **Mothership** (`mothership-holonovel/`) — a full sci-fi horror build with 53 tools,
  4 indexed adventures, and 25 enrichment items. Same install: `cd mothership-holonovel
  && npm install && npm run build`.

- **Holonovel base server** (`holonovel/`) — a ruleset-free world-model server with
  rooms, things, exits, parser commands, and narrative tools. No rulebook needed.

## What next

- [Playing the Game](Playing-the-Game) — dice, combat, looking up rules, character sheets
- [Game Mastering](Game-Mastering) — building worlds, running encounters, NPCs and lore
- [What Holonovel Is](What-Holonovel-Is) — the architecture and why it doesn't break

## See also

- [FAQ](FAQ) — common setup problems and solutions

Last updated: 2026-08-09.
