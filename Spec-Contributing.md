# Spec Contributing

**Explanation.** For contributors who want to improve the Holonovel specification
itself. You can read code. You care about requirements engineering.

## How the spec is organized

`holonovel.md` is one file, 11,256 lines. It's structured in layers:

| Section | What it covers | Read when... |
|---------|---------------|-------------|
| §1 | Mission and play model | You need to understand what Holonovel is |
| §2 | Requirements at a glance | You want a map of the REQ namespace |
| §3 | How this build fails (failure modes, fault trees) | You're hardening against a known failure |
| §4 | Standing rules and terminology | You're writing new REQs or builder instructions |
| §5 | Requirements (286 REQs) | You're auditing or modifying a specific REQ |
| §6 | Build process (intake, discovery, construction, verification, updates) | You're changing how builders work |
| §7 | Runtime conventions (anchors, IDs, output contracts, state model, Narrative Freshness) | You're changing server surface contracts |
| §8 | Verification workflows (G0a, G0b, G2–G6, Gauntlet) | You're changing how builds are verified |
| §9 | Artifacts and handoff (4 artifacts, 14 verification steps) | You're changing what builds produce |
| §10 | Independent verification (adversarial round) | You're hardening cross-model verification |
| §11 | Optional workflows (enrichment) | You're changing community-sourced content |
| Appendices A–Y | Parsing principles, fixtures, formats, catalogs, threat model | You're implementing or verifying a specific subsystem |

Source: holonovel.md "How to read this specification."

## The spec engineering loop

The process for improving a subsystem is documented in
`SPEC-QUEUE.md`. It runs in three phases:

**Phase 0 — Discovery.** Read the specification section, the CHANGELOG for its
revision history, the dnd5e-holonovel implementation as a reference, and the
`SPEC-QUEUE.md` for prior research. Collect open questions.

**Phase 1 — Research.** Load web research against community best practices,
competing implementations, and subject-matter norms. Search across community forums,
API design guidelines, and adjacent tool ecosystems. Calibrate against what real
users actually need.

**Phase 2 — Plan.** Produce a concrete implementation plan with exact spec prose
diffs. Plans land in `.holonovel-state/queue-plans/` with machine-readable
delimiters (`<!-- PLAN_BEGIN -->`, `<!-- CHANGE_BEGIN N -->`).

**Phase 3 — Execute.** Apply approved changes, run `npm run check`, run the
spec-driven update workflow to sync servers, run the scoped Gauntlet,
commit everything as one batch.

Source: SPEC-QUEUE.md, scripts/research-protocol.md.

## The spec queue pipeline

SPEC-QUEUE.md tracks 55 subsystems awaiting review through the spec-engineering
loop, organized in three priority tiers. Each item carries a score computed from
six axes: use frequency, criticality, implementation complexity, coupling,
specification maturity, and existing verification coverage.

The pipeline automates the full cycle:

```sh
./scripts/spec-queue-cycle.sh research [N]   # research N items in parallel
./scripts/spec-queue-cycle.sh status          # list all items with state
./scripts/spec-queue-cycle.sh execute         # review → approve → apply → sync → commit
```

**research** launches detached opencode sessions that analyze one subsystem each.
**execute** shows findings, lets you approve or reject each batch, applies
approved changes to the specification, runs the update workflow, validates,
and commits.

State markers: `[RESEARCH]` → `[PLAN_READY]` → `[EXECUTING]` → done.
`[REJECTED]` and `[FAILED]` are terminal states.

Source: SPEC-QUEUE.md, scripts/spec-queue-cycle.sh.

## Validation toolchain

Before committing any spec change:

```sh
npm run check
```

This runs seven checks:

| Command | What it checks |
|---------|---------------|
| `npm run lint` | markdownlint style rules |
| `npm run validate` | Cross-references, TOC sync, REQ blocks, separators, spec violations |
| `npm run audit-assumptions` | Structural assumption patterns |
| `npm run scan-ambiguity` | Hedging, vague qualifiers in REQ bodies |
| `npm run check-cross-refs` | Dead citations, orphan REQs, divergent scope |
| `npm run detect-dupes` | Near-duplicate paragraphs within 40-sentence window |
| `npm run validate-readme` | README guardrail (design comment, headings, tool names, voice, links, comparison table) |

Also available:

| Command | What it checks |
|---------|---------------|
| `npm run validate --traceability` | Full REQ↔test↔workflow traceability |
| `npm run fmea` | REQ-level failure mode and effects |
| `npm run graph-deps` | REQ dependency graph (DOT/Graphviz) |
| `npm run spec-health-trends` | REQ count, test count, cross-ref density |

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
- [ ] Appendix ranges like "Appendices A–Y" match actual appendix count
- [ ] No REQ body contains parameter types, `Default:` clauses, or enumerated
  catalogs — `npm run validate` flags these
- [ ] Renamed headings or appendices are followed by a spec-wide grep for stale
  references
- [ ] Gate/workflow references use `GN` form (not "Gate N") outside §8

Source: AGENTS.md.

## Knowledge base

A local knowledge base at `.holonovel-state/knowledge-base/` caches web research and
spec summaries across cycles, cutting token usage by roughly 50% for later queue
items. The knowledge base is in `.gitignore`.

Source: SPEC-QUEUE.md.

## See also

- [Building a Server](Building-a-Server) — how spec changes become running servers
- [Updating a Server](Updating-a-Server) — applying spec changes to existing servers

Last updated: 2026-08-09.
