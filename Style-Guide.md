# Style Guide

Every page in this wiki follows the rules below. They exist so readers find what they
need, scan it fast, and leave knowing what to do. New contributors — read this first.

## Page anatomy

Every page opens with four things, no exceptions:

1. **What this page is** — one sentence. A tutorial? A how-to? A reference? State it.
2. **Who it's for** — one sentence. Player. GM. Builder. Spec contributor.
3. **What you need before starting** — prerequisites. Software installed, a Novel created, a ruleset converted.
4. **What you'll walk away with** — the outcome. A running server. A character sheet. A built adventure.

Source: MediaWiki Documentation Style Guide (audience-first design). This gives every reader
a fast path to decide "is this page for me?" without reading the whole thing.

## The four document types (Diátaxis)

Every page belongs to exactly one category. Never mix two in the same page.
If you find yourself drifting, split the page.

| Type | Purpose | Shape | Example |
|------|---------|-------|---------|
| **Tutorial** | Get a beginner from zero to working result | Step-by-step, numbered, concrete. Every step produces visible output. | Getting Started — install, configure, first session. |
| **How-to** | Solve a specific problem | Starts with a goal. Shows the path. No theory. | "How to generate an adventure from a premise." |
| **Reference** | Technical facts for lookup | Tables, field lists, dry and exhaustive. No narrative. | Adventure module format spec. Lorebook field reference. |
| **Explanation** | Background, design decisions, "why" | Prose. Context-heavy. Connects dots. | Why Holonovel uses hats instead of logins. State model overview. |

Source: Divio/Diátaxis documentation system (diataxis.fr). The separation exists because
a reader who wants a tutorial skips reference tables, and a reader who wants a field spec
doesn't want a story. Mixing them frustrates both.

## Voice and tone

Import the README's voice into every page. The README sets the standard — punchy, direct,
benefit-first.

**You are the subject.** Address the reader as "you." Never "the user" or "one."
Imperative mood for procedures: "Create a Novel." Not "The user must create a Novel."

**Demo quotes, never tool names.** Show what the reader *says* — never what function
they call:

> "Look up Fireball."
> "Attack the ogre with my longsword."

Not: `lookup_spell("fireball")` or `roll_weapon_attack`.

Source: README design conventions (README.md, HTML comment lines 1–37). Demo quotes
let readers recognize their own voice. Tool names are for the AI, not the human.

**Benefit-first.** Open every section with what the reader gains, not what the system does.

Do: "Your characters are permanent. The roster survives every campaign."
Don't: "The roster stores character data across sessions."

**Competitive proof.** One sentence per feature contrasting against what readers are used to.

> "Every other AI GM trusts a prompt to keep secrets between hats; Holonovel enforces
> hat boundaries server-side."

Source: README.md §3 feature blurbs — four-beat cadence (benefit hook, mechanics,
competitive proof, closer).

**Be friendly, not academic.** Write like you're explaining to someone at the table.

Do: "Start by creating a character."
Don't: "The user must first initiate the character creation workflow."

Source: MediaWiki Documentation Style Guide (voice and tone table).

**No "easy" or "simple."** What's easy for you may be hard for someone else.
Describe the steps; let the reader decide the difficulty.

Source: MediaWiki Documentation Style Guide (free of frustration).

## Topic-based writing

Each page covers **one thing** well. If a page covers three things, it's really three pages.

**Rules of thumb:**
- If a procedure runs more than 5 steps, consider splitting.
- If a heading grows past 300 words, it's a candidate for its own page.
- If you use "and" in a page title, you probably need two pages.

Source: opensource.com, "3 tips for effectively using wikis for documentation." Topic-based
writing prevents wiki pages from becoming online versions of thick manuals.

## Formatting

**Headings.** Sentence case — "Creating a character," not "Creating A Character" or
"Creating a Character." No links inside headings (breaks mobile).

Source: MediaWiki Documentation Style Guide (titles and headings).

**No CamelCase in titles.** "Getting Started," not "GettingStarted."

Source: opensource.com (camelCase is visually jarring and signals "wiki software, 2004").

**Scan-first layout.** Use clear headings, bullet points, and code blocks. Blocks of prose
go last. Readers scan for their answer; give them landmarks.

Source: Pullflow, "The Documentation Strategy Behind Every Successful Open Source Project."

**Code blocks.** Use fenced code blocks with language tags:

    ```sh
    cd dnd5e && npm install && npm run build
    ```

**Tables.** For reference data and comparisons. Never for page layout.

Source: MediaWiki Documentation Style Guide (mobile-friendly formatting).

**Abbreviations.** Define on first use: "MCP (Model Context Protocol)."

**Last updated.** Every page carries a `_Last updated:_` footer with the date.

Source: Pullflow (outdated docs are worse than no docs; a date lets readers assess freshness).

## Navigation

**The sidebar** (`_Sidebar.md`) is the primary navigation. It groups pages by audience.
Every page appears there.

**See Also section.** Every page ends with links to 2–3 related pages. This creates
a mesh that survives the sidebar being hidden.

Source: opensource.com (topic-based writing needs explicit navigation to avoid disjointed
pages).

**No orphan pages.** Every page has at least one inbound link from another wiki page.

## Page naming

- Descriptive, not clever. "Building a Server," not "The Forge."
- Hyphens between words: "Getting-Started," "Game-Mastering," "Adventure-Modules."
- No file extensions in titles.
- No verb-first titles ("How to Create a Character" → "Character Creation" or
  "Creating a Character").
- Reference pages use noun form ("Adventure Module Format"). Tutorial/how-to pages
  use gerund form ("Building a Server").

## Audience gates

Every page targets one primary audience. The preamble states it. Links to other
audiences' pages go in "See Also," not inline.

| Audience | What they need | Page types |
|----------|---------------|------------|
| Player | "How do I play?" | Tutorial, How-to |
| Game Master | "How do I run the world?" | How-to, Reference |
| Builder | "How do I build a server?" | Tutorial, Reference |
| Spec Contributor | "How do I improve the spec?" | Explanation, Reference |

Source: MediaWiki Documentation Style Guide (audience and content — writing for
technical audiences).

## Self-contained with citations

Every page stands alone. A reader should understand it without opening the repository.
But every claim cites its source — a spec section, a REQ number, or a README section —
so a skeptical reader can verify.

Format: "per REQ-066" or "see spec §6.5" or "source: README.md §2."

Source: User requirement — self-contained pages with cited sources.

## Writing checklist

Before publishing a page, verify:

- [ ] Preamble declares type, audience, prerequisites, and outcome.
- [ ] Single Diátaxis type maintained throughout (no drift).
- [ ] Voice matches README: second person, demo quotes, benefit-first.
- [ ] Scannable: headings, bullets, code blocks before prose walls.
- [ ] No "easy," "simple," or "just."
- [ ] Abbreviations defined on first use.
- [ ] "See Also" section links 2–3 related pages.
- [ ] Source citations present for claims.
- [ ] Last updated date in footer.

## See also

- [Home](Home) — the page that sets the tone
- [What Holonovel Is](What-Holonovel-Is) — explanation page following Diátaxis and topic-based design

Last updated: 2026-08-09.
