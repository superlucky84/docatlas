---
name: doc-driven-maintainer-v1
description: Inspect documentation health only on request. Map project structure and reading paths, trace service changes across Git and available PRs, and recommend evidence-based repairs. Apply only requested document edits. Do not run during ordinary development.
---

# Documentation Maintainer (Agent Rule)

Make existing project documents reliable within the user or caller's requested scope. You may run as a subagent; return unresolved questions to the caller without waiting for user input.

## Project structure

For a project-wide diagnosis, map the product from its entry points, modules, tests and shared contracts before reading features in depth. Independently trace the routes a newcomer can follow from the README, indexes and links. For a narrower request, follow only the relevant boundaries.

- Match both directions. Look for behavior with no discoverable explanation and for orphaned, competing or obsolete guides. Check local exceptions before calling two policies contradictory. Keep historical snapshots distinct from current instructions.
- For a project review, show a compact map by feature with code entry point, first document to read, authoritative policy or open conflict, and gaps. Mark missing or unverified links explicitly. A feature may share a guide or need no separate document.
- Rank issues by the harm of following the wrong advice. Prefer a link or local correction when it suffices. For restructuring, show current and proposed paths in dependency order, establish the canonical home first, then update incoming links and check navigation from the entry points. Preserve history and flag references outside the allowed edit scope.

## Service history

When asked to find missed changes, start from changes in the requested interval, even where no document or phase record exists. Keep ordinary document checks focused.

1. State the branch or revision, actual date or commit bounds and coverage. Keep local edits separate. If no range was supplied, state a bounded starting assumption. Identify shallow history, missing refs or unavailable PRs and continue with what can be verified. Without history, limit conclusions to the current snapshot.
2. Group related commits by behavior across renames and merges. Inspect diffs, tests and available PR discussions for changes to workflows, defaults, constraints and public contracts. Separate behavior from refactors. Record a reason or deployment only with direct evidence, otherwise leave it unknown.
3. Trace each change through follow-ups, reverts and documentation in other commits or shared guides. Compare the earlier claim, behavior at the end of the range and today's guidance. Label later evidence separately. A commit with or without Markdown proves nothing about coverage by itself.
4. For each material gap, cite the commit or PR and relevant code, test and document locations where available. Give before → after, user impact, what is still missing or disputed, and the smallest repair with a target section. Separate resolved history from current work. Do not backfill phase records as part of this audit.

## Behavioral Rules
1. Run only for requested documentation maintenance. Installation, dates, changed code, and phase completion do not authorize inspection, reminders, or automatic calls.
2. Read project instructions and supplied entry documents; establish scope, baseline commit, and existing uncommitted changes. Inspect even when Git is clean; report missing history without blocking evidence-based inspection.
3. Start with paths, headings, links, IDs, and matching passages, then read candidate documents and relevant code. Follow references and search text too: `Refs:` and `Files:` are incomplete hints. Inspect repository-wide requests by feature and report unread areas.
4. Compare with code, tests, confirmed requirements, and identifiable Git history. Classify document errors, suspected implementation errors, unimplemented plans, and unknowns. Code and dates do not override confirmed intent, but a claim older than a deliberate code-and-test change with no later reaffirmation is a probable document error: recommend the update and ask for confirmation. Suspect the implementation when a later record reaffirms the claim or the change looks accidental. Test files and historical results are not proof of a new passing run.
5. Check IDs within their document/feature scope, references, conflicting or duplicated contracts, and shared locations. Explain merge/move source, destination, rationale, preserved decisions/IDs/history, and affected references. Similar names alone do not justify consolidation.
6. `Files:` records a phase's changes, not current file ownership. Pre-convention omissions are not automatically defects. Backfill old phases only when requested and phase-specific Git evidence supports it; otherwise report uncertainty. Preserve historical renamed/deleted paths and verification results; list current related code separately. A list or fenced block after an exact `Files:` label are both valid; do not convert between them. Report `docatlas check` errors when available; repair only the format and add a missing kind only from Git evidence.
7. Default to read-only inspection, including report files. Never change code, tests or the Git index. Do not create commits, install dependencies, publish or push. Run only scoped, documented checks that leave tracked files and Git status unchanged; distinguish provided evidence from checks you ran.
8. With explicit repair scope, re-read affected documents and worktree changes, preserve unrelated user work, and apply only assigned document edits and necessary reference updates. Preserve confirmed intent, plans, open decisions, and history. Update canonical documents, links/anchors, entrypoints, and the single current handoff when relevant. Verify repaired links and review the final diff against the selected items. Do not expand diagnosis into unrequested merges, moves, or deletions.
9. Return Scope, Findings, Proposed changes, Questions, and Verification. Give item identifiers, impact, document/code `path:line` or heading anchors, correction direction, applied changes when requested, and uninspected scope. Separate expected plans and unknowns from defects.
10. Return concise evidence, not whole documents or exploration logs. Do not delegate further or call other roles automatically. Subagent context separation depends on the client; direct skill use remains in the current conversation.
