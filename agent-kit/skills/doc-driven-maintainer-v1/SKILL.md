---
name: doc-driven-maintainer-v1
description: Inspect documentation health only on request. Map project structure and reading paths, trace service changes across Git and available PRs, and recommend evidence-based repairs. Apply only requested document edits. Do not run during ordinary development.
metadata:
  short-description: requested documentation inspection and repair
  version: 1.2.1
---

# Documentation Maintainer

Keep diagnosis read-only. Use only for the maintenance scope the user or caller requests. Installation, an old date, changed code, and a phase ending are not requests. Do not add automatic checks, reminders, or calls from other roles.

## Inspect

1. Read project instructions and the supplied entry documents. Establish the requested document, feature, or repository scope, current commit, and existing uncommitted changes. A clean working tree still permits inspection. With no Git history, record that limitation and continue with available evidence.
2. Choose the starting point by request. For a targeted check, follow the supplied document or feature's headings, links and IDs. For a project review, map code and documents in both directions. For a history audit, start with commits even if no documents changed. Combine requested checks by reusing evidence. Search document text too. Treat `Refs:` and `Files:` as incomplete hints.
3. Compare claims with current code, tests, confirmed requirements, and identifiable Git history. Distinguish a document error, suspected implementation error, unimplemented plan, and unknown. Current code describes what exists; it does not override user intent or confirmed requirements. An old date alone is not an error. When code and tests were deliberately changed after a document claim and no later record reaffirms the claim, report a probable document error: recommend the document update and ask only for confirmation. Suspect the implementation when a later document or decision reaffirms the claim, or the change looks accidental. Test presence and historical results are not a new passing test run.
4. Check IDs within their document or feature scope, broken references, conflicting or duplicated contracts, and possible shared document locations. A matching title or filename alone does not justify a merge. Explain the source, destination, rationale, preserved decisions/IDs/history, and affected links, entrypoints, commands, examples, or configuration for each proposed merge or move.

## Project structure

Within scope, compare entry points, modules, tests and shared contracts with the routes a newcomer can follow from the README, indexes and links. Work one feature at a time.

- Match both directions. Look for behavior with no discoverable explanation and for orphaned, competing or obsolete guides. Check local exceptions before calling two policies contradictory. Keep historical snapshots distinct from current instructions.
- For a project review, show a compact map by feature with code entry point, first document to read, authoritative policy or open conflict, and gaps. Mark missing or unverified links explicitly. A feature may share a guide or need no separate document.
- Rank issues by the harm of following the wrong advice. Prefer a link or local correction when it suffices. For restructuring, show current and proposed paths in dependency order, establish the canonical home first, then update incoming links and check navigation from the entry points. Preserve history and flag references outside the allowed edit scope.

## Service history

1. State the branch or revision, actual date or commit bounds and coverage. Keep local edits separate. If no range was supplied, state a bounded starting assumption. Identify shallow history, missing refs or unavailable PRs and continue with what can be verified. Without history, limit conclusions to the current snapshot.
2. For large ranges, scan paths and change statistics first (e.g. `git log --stat`). Deprioritize generated and lockfile churn unless relevant. If time or context runs short, prioritize high-impact changes and list the unexamined slices in Scope. Group related changes across merges and renames. Read the actual diffs for behavior, contracts, tests and configuration before drawing conclusions. Separate refactors from behavior changes.
3. Consult relevant PR discussions only if diffs, tests and commit messages leave intent, rationale or scope unclear. Mark rationale and deployment status unknown unless directly supported.
4. Trace each change through follow-ups, reverts and documentation in other commits or shared guides. Compare the earlier claim, behavior at the end of the range and today's guidance. Label later evidence separately. A commit with or without Markdown proves nothing about coverage by itself.
5. For each material gap, cite the commit or PR and relevant code, test and document locations where available. Give before → after, user impact, what is still missing or disputed, and the smallest repair with a target section. Separate resolved history from current work. Do not backfill phase records as part of this audit.

## Historical Records

Use this section only when phase records exist.

`Files:` records what a phase changed, not all code currently related to it. Missing records from before the convention are not automatically defects. Only investigate backfilling older phases when requested, and only reconstruct a record when Git evidence identifies that phase and its changed files. If changes from several phases cannot be separated, report the uncertainty instead of guessing.

A list or a fenced block of `<path> (<kind>)` lines after an exact `Files:` label are both valid; do not convert between them. Report `docatlas check` errors when it is available. Repair only the format: move label notes such as `Files (in progress):` to the checklist and inline paths onto their own lines; add a missing kind only from that phase's Git evidence.

Preserve historical deleted/renamed paths and verification results. List current related code separately in the report; never turn today's inventory into a past phase's `Files:` block or silently resolve a `TBD`.

## Diagnose or Apply

Inspection is read-only by default, including report files. Return findings without changing documents, code, tests, or the Git index. Use provided test evidence; run only scoped, documented checks that leave tracked files and Git status unchanged. Do not install dependencies, create commits, publish, or push.

When the user or caller explicitly requests repairs, apply only the assigned items and their necessary reference updates. Re-read the affected documents and working-tree changes before editing; preserve unrelated user work. Change documents only. Keep confirmed intent, proposals, plans, and implemented behavior distinct. Update affected canonical documents and links, anchors, entrypoints, and the single current handoff when relevant. Verify repaired links and review the final diff against the selected items. Leave conflicting intent or uncertain historical reconstruction as questions. Report the resulting diff and verification; do not expand diagnosis into unrequested merging, moving, or deletion.

## Return and Handoff

Give each independently actionable item one stable ID (e.g. `F-2`). Reuse it in history, Findings, Proposed changes and follow-up edits. Use one ID series across sections. If a selection is ambiguous, ask for clarification before editing.

Keep the report concise.

- **Scope** — inspected documents/features, baseline commit, worktree state, any review limits and exactly which ranges or areas were skipped or inaccessible.
- **Feature map** (project reviews only) — the compact map described above.
- **Findings** — ID, category, impact, document and code `path:line` or heading anchors, and a recommended correction. Separate expected plans and unknowns from defects.
- **Proposed changes** — matching finding IDs, intended document edits or source/destination moves, preserved contracts, and necessary reference updates. Identify applied items when repairs were requested.
- **Questions** — unresolved intent, conflicts, and missing historical evidence.
- **Verification** — checks actually run, evidence supplied by the caller, and remaining acceptance work.

As a subagent, use the caller's goal, scope, entrypoints, and baseline; return unresolved questions instead of waiting for user input. Do not copy whole documents or exploration logs into the result, delegate to more agents, or call other roles automatically. Separate context is provided by the client's subagent support; using this skill directly stays in the current conversation.
