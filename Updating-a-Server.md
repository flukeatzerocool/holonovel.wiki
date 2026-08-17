# Updating a Server

**How-to.** For builders with an existing Holonovel server. The specification has
changed. Your server needs to follow — without losing your campaigns.

## When to update

The specification (`holonovel.md`) is a living document. It improves — new requirements,
hardened subsystems, bug fixes. Every change is recorded in the
[CHANGELOG](https://git.gay/flukeatzerocool/Holonovel/src/branch/main/CHANGELOG.md).

You update when:
- A spec revision changes a REQ your server implements
- The CHANGELOG announces a subsystem you depend on has been hardened
- The pre-push hook tells you the spec changed but the server wasn't updated
- You want the latest verification and quality guarantees

Updates are incremental by design. The spec delta determines the scope. Full rebuilds
have token and time costs; the builder prefers incremental updates when the delta is
narrow. A full rebuild is only required when the ruleset changes, the extraction model
changes, or the spec version changes.

Source: spec §1 (build model), spec §6.7 (REQ-098).

## The update workflow

The Spec-driven Update workflow (§6.7, REQ-098) runs four phases:

### 1. Intake (§6.2)

The AI asks update-specific questions:
- Where is the server to update?
- How should the spec version delta be detected? (auto — compare DECISIONS.md to
  current spec)
- Fetch the latest spec from repo before updating?

The AI fetches the latest `holonovel.md` from the repository URL recorded at build
time. Fetch failure doesn't block — you can update against the local copy.

### 2. Gap audit

The AI compares your server against the current specification across six surfaces:

| Surface | What's checked |
|---------|---------------|
| Tool catalog | New tools added? Existing tool signatures changed? |
| Resource map | New resources? URI patterns changed? |
| Prompt list | New prompts? Prompt content contracts changed? |
| State model | New state properties? Property group changes? |
| Badge gating | New GM-only tools? Gating rules changed? |
| Behavioral contracts | Output format contracts changed? Error taxonomy changed? |

Every gap gets a disposition: **implemented** (the fix was applied), **deferred**
(intentional — recorded with rationale), or **waived** (REQ doesn't apply to this
ruleset).

### 3. Implementation

The AI implements every gap marked `implemented`. Changes are applied
incrementally — tool additions, signature updates, resource registration, prompt
updates, state model extensions. Each change cites its REQ.

### 4. Scoped verification

The AI re-runs only the Gauntlet sub-workflows exercised by the changed surfaces —
not the full Gauntlet suite. The surface-to-sub-workflow mapping in §6.6 determines
which sub-workflows to run. S1 (tool surface sweep) is always selected when new tools
are added.

Example: if only badge gating changed, only S6 (cross-badge boundary enforcement),
S14h (Player badge `spec_health`), and S20 are selected. Combat, search, and lore
scenarios are skipped.

After verification, the server process is restarted and `spec_health` confirms the
updated specification version.

Source: spec §6.7, §6.6 (surface-to-scenario mapping).

## What survives

Your campaigns survive every update. Characters, Novels, worlds — they don't notice
the server changed underneath them.

- **Same ruleset rebuild**: All Novel state preserved. Enrichment items with matching
  ruleset hash survive unchanged.
- **Spec-only update**: Novel state preserved. The update is additive or corrective.
- **Ruleset changes**: Novel state preserved, but enrichment is replaced when the
  ruleset hash changes and Enrich re-runs.
- **Nuclear rebuild** (deleting `.holonovel-state/`): Roster survives (it's in
  `roster/`). Novels must be re-imported from exports.

Source: spec §6.7 (Update and rebuild), spec §11 (enrichment lifecycle).

## After the update

Run `spec_health` to confirm the server reports the new spec version. Check that
your existing Novels resume without errors. If the update added new tools, verify
they appear in your MCP client's tool list after restart.

## See also

- [Building a Server](Building-a-Server) — building from scratch
- [Spec Contributing](Spec-Contributing) — contributing spec changes
- [FAQ](FAQ) — common update issues

_Last updated:_ 2026-08-17.
