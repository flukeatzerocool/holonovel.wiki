# Spec Contributing

**Explanation.** For contributors who want to improve the Holonovel specification
itself. You can read code. You care about requirements engineering.

## How the spec is organized

`holonovel.md` is one file, <!-- @spec:line_count -->11,740 lines. It's structured in layers:

| Section | What it covers | Read when... |
|---------|---------------|-------------|
| §1 | Mission and play model | You need to understand what Holonovel is |
| §2 | Requirements at a glance | You want a map of the REQ namespace |
| §3 | How this build fails (failure modes, fault trees) | You're hardening against a known failure |
| §4 | Standing rules and terminology | You're writing new REQs or builder instructions |
| §5 | Requirements (<!-- @spec:req_count -->416 REQs) | You're auditing or modifying a specific REQ |
| §6 | Build process (intake, discovery, construction, verification, updates) | You're changing how builders work |
| §7 | Runtime conventions (anchors, IDs, output contracts, state model, Narrative Freshness) | You're changing server surface contracts |
| §8 | Verification workflows (<!-- @spec:gate_list -->G0, G0a, G0b, G1, G2, G3, G4, G5, G6, G7, G8, Pattern Buffer) | You're changing how builds are verified |
| §9 | Artifacts and handoff (4 artifacts, H1–H18 verification steps) | You're changing what builds produce |
| §10 | Independent verification (adversarial round) | You're hardening cross-model verification |
| §11 | Optional workflows (Synthesis) | You're changing community-sourced content |
| Appendices A–Z | Parsing principles, fixtures, formats, catalogs, threat model | You're implementing or verifying a specific subsystem |

Source: holonovel.md "How to read this specification."

## The improvement loop

Spec changes flow through a loop that terminates — it does not spiral. The
process is governed by the repository's AGENTS.md under "Review-loop governance":

- **Completion bar.** Every plan states its own done-bar — what must pass and
  what must close for that plan to be done. The after-action report judges
  against the declared bar, never an idealized zero-backlog state.
- **Finding triage (P0–P3).** P0 (demonstrated wrong output or gate failure) is
  fixed in-session. P1 (a normative REQ unevidenced and unscheduled) is scheduled
  on `ROADMAP.md`. P2 (an improvement preventing a demonstrated failure) is
  bounded, else downgraded. P3 (informational) is recorded and closed.
- **Register hygiene.** Findings live in `spec/audit/review-register.md` with a
  terminal disposition. The REQ-coverage register (`spec/audit/req-coverage.md`)
  and `ROADMAP.md` are the tracking surfaces.

`ROADMAP.md` holds upcoming items (newest first); per-increment plans land in
`plans/`. When a plan ships, its entry moves from `ROADMAP.md` to `CHANGELOG.md`.

Source: AGENTS.md "Review-loop governance."

## Validation toolchain

Before committing any spec change:

```sh
npm run assemble && npm run check:fast
```

`assemble` regenerates `holonovel.md` from the `spec/` source files. The gate
commands are:

| Command | What it checks |
|---------|---------------|
| `npm run lint` | markdownlint style rules (`.markdownlint.json`) |
| `npm run validate:fast` | REQ integrity, shape, violations, ambiguity, cross-refs, assumptions, implementation-coverage audit — proofreading skipped |
| `npm run validate-readme` | README guardrail (design comment, headings, tool names, voice, links, comparison table) |
| `npm run check-traceability` | DECISIONS.md traceability drift |
| `npm run check-script-discipline` | Script standards across `scripts/` and `holonovel/scripts/` |
| `npm run typecheck` | TypeScript type checking (`tsc --noEmit`) |
| `npm run check` | Full gate including the proofreading pass — use for CI and pre-push |
| `npm run check:full` | Full gate including near-duplicate detection |
| `npm run validate:sdd` | Full validation including proofreading |
| `npm run build-order` | Assemble + check + propagate + typecheck + version sync (the holonovel→dnd5e pipeline) |

All must pass with 0 errors. Warnings (proofreading quality, stale appendix
ranges, hardcoded cross-section counts) are informational.

Source: README.md §5, AGENTS.md.

## REQ authoring conventions

Requirements are the spec's currency. Appendix M defines what belongs in a REQ
and what belongs elsewhere (builder instructions, convergence loop, verification
workflows). Key rules:

- Canonical form: `**REQ-NNN — Title.**` followed by body ending in `*Check:*`
  or `_Check:_`
- REQ bodies state contracts, not implementations. No parameter type annotations,
  no `Default:` clauses, no enumerated token catalogs (>5 tokens).
- Acceptance criteria sit between the body and the Check line.
- EARS notation recommended: Ubiquitous, Event-driven, State-driven,
  Unwanted-behavior, Optional-feature patterns make trigger/condition/response
  explicit.
- `npm run validate` mechanically flags REQ body violations before commit.

Source: Appendix M, §4 Standing Rule 7.

## Pre-commit checklist

After changing `holonovel.md`, before committing:

- [ ] `npm run check` passes with 0 errors
- [ ] All cross-section counts match their targets (e.g., §6.5 metric count matches
  REQ-025 text)
- [ ] Appendix ranges like "Appendices A–Z" match actual appendix count
- [ ] No REQ body contains parameter types, `Default:` clauses, or enumerated
  catalogs — `npm run validate` flags these
- [ ] Renamed headings or appendices are followed by a spec-wide grep for stale
  references
- [ ] Gate/workflow references use `GN` form (not "Gate N") outside §8

Source: AGENTS.md.

## See also

- [Building a Server](Building-a-Server) — how spec changes become running servers
- [Updating a Server](Updating-a-Server) — applying spec changes to existing servers

_Last updated:_ <!-- @spec:date -->2026-09-10.
