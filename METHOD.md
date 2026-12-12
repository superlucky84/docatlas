# Doc-Driven Development

> In this repository, **DDD means Doc-Driven Development**, not Domain-Driven Design.
> 한국어: [METHOD.ko.md](METHOD.ko.md)

Doc-Driven Development is a way to build software with AI coding agents. A small set of
Markdown documents is the single source of truth for context. Agents and chat sessions
come and go, but the documents remember what was asked, what was decided and why, what
was built, and what comes next.

It is a working agreement, not a tool. You can follow it with plain Markdown and any agent.
This repository provides the agent skills that run the workflow and a local map for reading
the documents it produces. The background essay is
[Doc-Driven Development With AI](https://subtleflo.com/2026/2/27/doc-driven-development-with-ai).

## Why documents

- **Context outlasts sessions.** Switching agents or starting a new session loses chat
  context. Files keep it.
- **Write down the why.** Without recorded intent, every later change is a guess.
- **Keep boundaries clear.** Requirements and design stay separate, so implementation
  does not drift from what was asked.
- **Validate continuously.** Phase gates and checklists stop "it kind of works" from
  becoming the norm.
- **Stay the owner.** You make the decisions, verify each phase, and review the code.

## Is this spec-driven development?

Close, and many people use the two names for the same idea. Both write before coding, and
`REQUIREMENTS.md` and `DESIGN.md` are specifications in all but name, so Doc-Driven
Development includes spec-driven work. Spec-driven tools such as GitHub Spec Kit and Kiro
turn a specification into a plan, tasks, and code.

The difference is what sits at the center.

| | Spec-driven development | Doc-Driven Development |
| --- | --- | --- |
| At the center | The specification | The documents, and how they are managed over time |
| Main question | Is the spec clear enough to build from? | Can a person or an agent pick up the project from its documents today? |
| Typical flow | Spec → plan → tasks → code | Requirements → decisions → phases → code, updating the documents as the work changes them |
| The person's role | Shapes and approves the spec | Knows where the documents are and what they say, makes decisions, and tells agents what to update or tidy |

Here the specification is one part of a larger, living document set. The documents are the
project's memory: they stay after the feature ships, sit beside the code they describe, and get
merged, moved, and pruned as the project grows (see
[Keep the documents healthy](#keep-the-documents-healthy)). Managing that set, with a person
who knows it, is the point; a precise spec is one of its results.

So to "Isn't this spec-driven development?": it includes it, but the center is the documents
and how they are managed, not the spec.

### Same moment, two lenses

A session ends halfway through Phase 3 of a checkout feature, and a new agent picks up the work.

- **With only a specification,** the agent knows what checkout should do. It does not know which
  parts are done, why taxes come from the pricing service, that the retry policy is still
  undecided, or what proved Phase 2. It has to rebuild that from the code, or guess.
- **With the document set,** it reads the handoff (done, next, blockers), sees that DC-3 is still
  `TBD`, checks the Phase 3 checklist and its test evidence, and continues with decline handling
  instead of inventing a retry policy.

The specification says what to build. The documents also say where the work stands and why.
The sample project is paused at this exact moment; see its
[checkout handoff](examples/sample-shop/docs/checkout/IMPLEMENT.md#handoff).

### Where it comes from

Little here is new on its own. Doc-Driven Development combines older habits:

- Writing requirements and design before code, which it shares with spec-driven development.
- [Architecture decision records](https://adr.github.io/), popularized by Michael Nygard in 2011,
  which keep each decision with its context and rationale.
- [Readme Driven Development](https://tom.preston-werner.com/2010/08/23/readme-driven-development.html),
  described by Tom Preston-Werner in 2010, which writes the description before the code.
- Handoff notes, which teams have long left for whoever works next.

What it adds is a way to run these habits with AI agents, and a choice of center: one living
document set that people and agents share, kept current and kept tidy.

## The document set

| Document | Answers | Contains |
| --- | --- | --- |
| `REQUIREMENTS.md` | What are we building? | Scope, success criteria, constraints, assumptions, non-goals |
| `DESIGN.md` | How will we build it? | Architecture, contracts, policies, test strategy, a decision checklist |
| `IMPLEMENT.md` | In what order? | Phases with entry criteria, task checklists, baseline tests, exit criteria, and `Refs:` and `Files:` records, plus the current handoff |
| `MANUAL_TEST_CHECKLIST.md` | How do we accept it? | Release-facing manual checks with pass/fail criteria |

Split out extra documents such as `CONTRACTS.md`, `SCHEMA.md`, or `PROTOCOL.md` only when
a contract needs its own specification or a plan grows too large. The handoff is not a
separate file: it is one block in `IMPLEMENT.md`.

## The flow

```text
idea ─► REQUIREMENTS ─► DESIGN ─────────► IMPLEMENT ─────────► code + tests ─► MANUAL_TEST_CHECKLIST
                         DC-1 [x] chosen   Phase 1: entry       evidence per
                         DC-2 [ ] TBD      tasks, tests, exit   phase, docs in sync
           ▲                                                        │
           └──────────── direction changed: update the documents first
```

0. **Requirements.** Talk the idea through with an agent and let it structure the result
   into `REQUIREMENTS.md`. Small projects can start at design.
1. **Design.** Turn requirements into `DESIGN.md`. Every open question becomes a decision
   item such as `DC-1`. It stays `TBD` until you close it with the chosen option and a short
   rationale. Ask the agent for more ambiguities and repeat this two or three times.
2. **Implementation plan.** Split the design into small phases in `IMPLEMENT.md`. Each phase
   has entry criteria, a task checklist, baseline tests, and exit criteria. Near the end,
   add a dedicated **Test Hardening** phase and an **Integration Test** phase.
3. **Extra documents.** Add contract or schema documents only when needed.
4. **Check before coding.** Ask the agent which decisions or documents are still missing.
5. **Implement.** Work one phase at a time. Each phase ends with test evidence, updated
   checklists, and a fresh handoff. You verify the result against the intent, update the
   documents early when the direction changes, and review the code.

### Testing stance

Requirements move during early work, so strict test-first development from day one is
not required. Every phase gets lightweight baseline tests; tests get stronger as the design
settles, and the late hardening and integration phases close the gaps. The more code
agents write, the more those tests are worth, and agents can write them too.

## Writing rules

These are the rules the agent skills follow for the documents you keep. Use them when you
write by hand too.

- Document before coding non-trivial work. Update the documents before changing a contract
  in code.
- Keep **confirmed requests**, **design proposals**, and **implemented behavior** distinct,
  and make clear which one each statement describes.
- Record each user decision, with its rationale, in every document it affects.
- Leave an unresolved decision as `TBD` until it is explicitly resolved. Never close one
  silently.
- Give requirements, decisions, and manual checks stable IDs such as `RQ-*`, `DC-*`, and
  `M-*`. Follow the existing scheme and never renumber.
- Link every major design decision to at least one validation step.
- Mark a checklist item `[x]` only with evidence. Unfinished items stay open.
- Give each phase a `Refs:` line with the IDs it covers, and give each implemented phase a
  `Files:` list of the files it changed, taken from git. See [Phase records](#phase-records-refs-and-files).
- Keep one canonical copy of each contract or plan. Update it rather than writing a new plan.
- Keep the documents resumable: another agent must be able to continue from the documents
  alone.
- Keep one current handoff block: **Done**, **Next**, **Blockers**, and **Latest commit**.
  Replace it when you stop; git keeps the history.
- Ask before destructive data operations, and keep secrets out of git.

### Phase records: Refs and Files

Each phase in `IMPLEMENT.md` keeps two short records in a fixed format: the IDs the phase
covers and the files it changed. People read them as part of the phase, and tools can pull
them out line by line to search by file or by requirement, or to build other documents.
Git alone does not give this: several phases often share one commit, squash merges erase
phase boundaries, and git does not know which requirement a change served.

```markdown
## Phase 2 — Guest session: done

Refs: RQ-1, DC-1, M-1

- [x] Issue a signed guest session cookie.

Files:
- `services/checkout/session.js` (added)
- `services/checkout/legacy-cart.js` -> `services/checkout/cart.js` (renamed)
- `docs/checkout/IMPLEMENT.md` (modified)
```

- **Refs** goes right under the phase heading. Write full IDs separated by commas
  (`RQ-1, RQ-3`, not `RQ-1·3`), or `Refs: none`. A subheading inherits its parent's `Refs:`.
- **Files** goes after the phase's checklist and records. Each item is a path from the
  repository root in backticks, followed by `(added)`, `(modified)`, `(deleted)`, or
  `(renamed)`. A phase that changed nothing gets `Files: none`. Many generated files in one
  folder can be a single folder entry ending in `/`.
- A fenced block right after `Files:` works too, with one `path (kind)` per line and no
  backticks unless the path has spaces; formatters leave it alone. Keep the label exactly `Files:` or `Files: none`: notes
  such as "in progress" belong in the checklist, and paths never go on the label line.
  `npx docatlas check` reports records that tools cannot read.
- Write Files when an implemented phase ends, whichever agent implemented it, from git
  (`git status --porcelain -uall` and `git diff --name-status`), not from memory. List only
  this phase's changes, documents included. Leave out files that earlier uncommitted phases
  changed unless this phase changed them again. Planned files stay in the checklist text.
- Keep `Refs:`, `Files:`, the kinds, and `none` in English whatever language the documents
  use. Tools ignore `Refs:` and `Files:` lines inside code blocks, so examples like the one
  above are not records.
- The records are a search aid, not a complete index. Older phases and work done without them
  have none, so when you or an agent look for documents about a file or ID, search the document
  text as well and never read a missing record as "unrelated".

## Where documents live

Read documents the user specifies first. When they do not establish the existing requirements
or design for the change, inspect linked documents and documentation near the relevant code.

Documents start beside the code they describe, the way tests often sit beside the module
they cover, so whoever changes that code finds them first:

1. Look for the nearest `docs/` folder or document entry point next to the files being
   changed, then work upward through the module, package, and repository.
2. If nothing suitable exists, create a feature folder near the responsible code and
   record that location in `REQUIREMENTS.md`. Follow the groups the code already shows by
   purpose, feature, or responsibility instead of giving every module its own `docs/`.
   A feature that spans several modules gets one location that covers it as a whole.
3. When a contract becomes shared, move it to the nearest common parent and link to it
   from the local documents. Leave a reference at the old location.

Directory names do not always show which pieces form a feature, especially in older code
or in a project that mixes old and new layouts. There, the agent proposes a location and
someone who knows the project decides.

So a growing project ends up with documents in many places, on purpose:

```text
repo/
  docs/payments/CONTRACTS.md              shared contract
  services/checkout/docs/                 feature documents beside the code
    REQUIREMENTS.md  DESIGN.md  IMPLEMENT.md  MANUAL_TEST_CHECKLIST.md
  web/catalog/docs/
    REQUIREMENTS.md  DESIGN.md
```

Keeping documents close to code makes them easy to find while editing, but hard to see as
a whole.

### Private documents

Some documents are for you alone, such as notes on an idea you are exploring or a plan you are
not ready to share. Those go in one folder at the project root, `.docatlas/private/<feature>/`,
instead of beside the code. The same documents and writing rules apply, and the `Refs:` and
`Files:` records point to the code with repository-root paths.

- `docatlas private init` creates the folder and hides it from git through `.git/info/exclude`,
  which applies only to your clone, so teammates see no trace.
- Deleting the clone deletes the folder. `docatlas private backup` keeps copies in
  `~/.docatlas/private-backups/`, and `docatlas private restore` brings them back in a new clone
  of the same repository. It never overwrites a file that differs unless you ask.
- The `doc-driven-private-v1` skill follows the designer with these rules added. It is not
  installed by default; install it with `docatlas agents install --all`.
- The optional `doc-driven-backup-v1` role helps with cloud backups and restores only when
  requested. It leaves this workflow and the existing roles unchanged; see the
  [backup guide](guide/cloud-backups.md) for named, tagged and selected-path backups.

## Keep the documents healthy

For a requested inspection, use `doc-driven-maintainer-v1` directly or as a subagent. It compares
existing documents with code and decisions, reports evidence and merge/move recommendations,
and applies only requested document repairs. It preserves historical records and distinguishes
document errors from implementation errors or unfinished plans. Install it with `--all` or
`--only doc-driven-maintainer-v1`; it is optional and does not run during ordinary development.

For a project review, ask where to start reading for each feature and which competing policies
need attention first. For a history review, specify a period or commit range. The maintainer
checks behavior against later corrections, reversions and shared documentation, even without
phase records. It reports gaps in the available evidence.

> Use doc-driven-maintainer-v1 to map each feature to its starting document. Check the last
> three months for policy changes missing from the guides. Show just the evidence and cleanup order.

Documents grow with the project, and not all of them keep paying off. A document for every
small change buries the ones that matter, so small fixes can go without one (see
[Apply it to a project](#apply-it-to-a-project)).

You do not have to clean up by hand; agents can do it. But to tell an agent what to clean up,
you need to know where the documents are and what they say. Typical requests:

- "Merge these duplicates and keep one canonical copy."
- "This contract is shared now. Move it up and leave a reference behind."
- "This plan no longer matches the code. Delete or archive it."
- "Move the old handoffs and verification logs into a history file." The designer skill does
  this only when you ask.

That is why this repository ships **docatlas**, a document viewer for people. It shows on one
local map where every document lives and what it says, so you can see the whole picture and tell
your agent what to tidy. The document map itself never edits the documents.

## Roles

| Role | Does | Skill |
| --- | --- | --- |
| Owner (you) | Supplies intent, makes decisions, verifies each phase, reviews code, unblocks the agent | — |
| Designer | Turns the conversation into the four documents and their decision checklists | `doc-driven-designer-v1` |
| Implementer | Implements one phase at a time with test evidence, synced documents, and a handoff | `doc-driven-implementer-v1` |
| Reviewer | Reviews uncommitted changes read-only against the phase, project rules, or stated intent | `doc-driven-reviewer-v1` |
| Maintainer (optional) | Inspects existing documents and recommends repairs, merges and moves; applies only requested document changes | `doc-driven-maintainer-v1` |

- The designer runs in the agent that talks to you. As a subagent, it drafts the documents,
  marks open questions `TBD`, and returns the questions instead of waiting.
- The implementer reads sources in this order: your latest instruction, `AGENTS.md` or
  `CLAUDE.md`, then the four documents. When they conflict, it stops and asks.
- At the end of each phase, the implementer asks whether to review the phase or continue.
  It never starts the next phase without your answer, except within a range of phases you
  approved in advance. It does not commit unless you ask.
- The reviewer rates each finding `critical`, `warning`, or `suggestion` and returns
  `APPROVE`, `REQUEST_CHANGES`, or `NEEDS_DISCUSSION`. It never changes files.
- In multi-agent work, the main agent owns the canonical documents and the handoff block.
  Each document has one writer at a time, and parallel subagents get separate file scopes.

The implementer and reviewer run only when you ask for them. The skill files in
[agent-kit/](agent-kit/) are the exact rules.

## Apply it to a project

You do not need the whole method everywhere. Use as much as the project and the change need:
a one-line fix needs no documents, while a new feature or a contract change usually does.

| Level | Setup | Fits |
| --- | --- | --- |
| On demand | Install the skills and add nothing to the project. Ask for the designer when a piece of work deserves documents. | Trying it out, or projects where only some features use it |
| Follow existing documents | Add a short note to `AGENTS.md` or `CLAUDE.md`, like the one below. | Most projects |
| Full rules | Project-wide rules for documents, phases, and checks, like this repository's [AGENTS.md](AGENTS.md). | Projects that plan all feature work in the documents |

A starting point for the middle level. Copy it, then change it to fit your project:

```markdown
## Documents

- Some features keep Doc-Driven Development documents (REQUIREMENTS.md, DESIGN.md,
  IMPLEMENT.md, MANUAL_TEST_CHECKLIST.md) under docs/ or beside their code.
- Before changing a feature that has them, read them and continue from the current
  handoff in IMPLEMENT.md.
- When behavior or a contract changes, update those documents in the same change.
  Leave undecided points as TBD.
- Small fixes and features without documents need no new documents unless I ask.
- `Refs:` and `Files:` lines in IMPLEMENT.md are search hints, not a full index. Older
  phases may not have them, so also search the document text when finding related documents.
```

Codex and Antigravity read `AGENTS.md` and Claude Code reads `CLAUDE.md`. If you use both, keep the text in
one file; a `CLAUDE.md` can import it with a line containing `@AGENTS.md`.
`docatlas agents install` never edits these files, so how much to adopt stays your choice.

## Talking to your agent

A few prompts that fit the flow:

- "Use doc-driven-designer-v1. I want to build *X*. Ask me questions, then write
  REQUIREMENTS.md."
- "Which decisions in DESIGN.md are still TBD? Ask me about each one."
- "Before we start coding, check whether any decisions or documents are missing."
- "Use doc-driven-implementer-v1 to implement Phase 1."
- "Review this phase with doc-driven-reviewer-v1."
- "Use doc-driven-maintainer-v1 to inspect the checkout documents against the code and propose repairs."
- "Use doc-driven-private-v1. Write private documents for *X*; they stay out of git."

## Tools in this repository

- **Agent kit:** `npx docatlas agents install` installs the designer, implementer, and reviewer
  skills and rules for Claude Code, Codex, and Antigravity. `--all` adds the private documents, backup, and maintainer skills.
- **Document map:** `npx docatlas` opens a local map of every document in a project.

Neither is required. The method is Markdown plus the habits above.

## Examples

[examples/sample-shop](examples/sample-shop/) is a small, made-up shop written in English.
Its checkout feature has the complete set of four documents: status labels, a decision
checklist with one `TBD`, phases with Test Hardening and Integration Test, a handoff, and
manual checks with a run log. The other features show partial sets, nested features, and a
shared contract. From the root of a clone, run `npm install` first, then open it with
`npx docatlas --root examples/sample-shop`.

docatlas itself is built this way. Its [planning documents](docs/) hold requirements
`RQ-*`, a decision checklist `DC-*`, phases from bootstrap to release with dedicated Test
Hardening and Integration Test phases, and manual checks `M-*`, with the current handoff in
`IMPLEMENT.md`. They are written in Korean. In the root of a clone of this repository,
run `npm install` first, then `npx docatlas` to explore them.
