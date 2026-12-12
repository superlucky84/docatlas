# Agent kit

The canonical doc-driven agent skills and agent rules for
[Doc-Driven Development](https://github.com/superlucky84/docatlas/blob/main/METHOD.md).
docatlas installs them for Claude Code, Codex, and Antigravity.

| Name | Version | Skill | Agent rule | Installed by default |
| --- | --- | --- | --- | --- |
| doc-driven-designer-v1 | 1.4.0 | [SKILL.md](skills/doc-driven-designer-v1/SKILL.md) | [rule](agents/doc-driven-designer-v1.md) | Yes |
| doc-driven-implementer-v1 | 1.4.0 | [SKILL.md](skills/doc-driven-implementer-v1/SKILL.md) | [rule](agents/doc-driven-implementer-v1.md) | Yes |
| doc-driven-reviewer-v1 | 1.6.0 | [SKILL.md](skills/doc-driven-reviewer-v1/SKILL.md) | [rule](agents/doc-driven-reviewer-v1.md) | Yes |
| doc-driven-private-v1 | 1.0.0 | [SKILL.md](skills/doc-driven-private-v1/SKILL.md) | [rule](agents/doc-driven-private-v1.md) | No; needs the designer |
| doc-driven-backup-v1 | 1.0.0 | [SKILL.md](skills/doc-driven-backup-v1/SKILL.md) | [rule](agents/doc-driven-backup-v1.md) | No; explicit cloud requests only |
| doc-driven-maintainer-v1 | 1.2.1 | [SKILL.md](skills/doc-driven-maintainer-v1/SKILL.md) | [rule](agents/doc-driven-maintainer-v1.md) | No; requested document inspection and repair |

Kit version 1.7.1. [manifest.json](manifest.json) records each item's version and hashes, and
`requires` names the items another item needs.

## Install

`docatlas agents install`, available since 0.3.0, copies the skills and rules to the folders that
Claude Code, Codex, and Antigravity read automatically.

```sh
npx docatlas agents install --dry-run   # preview; writes nothing
npx docatlas agents install             # designer, implementer, and reviewer
npx docatlas agents install --all       # also private documents, cloud backups, and document maintenance
npx docatlas agents install --only doc-driven-designer-v1   # only the designer
npx docatlas agents install --only doc-driven-maintainer-v1 # only document maintenance
```

The designer, implementer, and reviewer are installed by default because a piece of work usually
goes through all of them: design, then implementation, then review. Add `--only <name>` for each
item you want if you need fewer.

`doc-driven-private-v1` is for documents you keep out of git, in `.docatlas/private/<feature>/` at
the project root, with backups through `docatlas private backup`. It builds on the designer and is
used only when you ask for private documents, so it is not installed by default. Install it with
`--all`, or with `--only doc-driven-private-v1`; add `--only doc-driven-designer-v1` as well if the
designer is not installed yet. `docatlas agents help` tells an AI agent to preview, show you the result, and apply only
after you agree. The same help tells it to report any skipped files and to use `--force` only
when you say so.

`doc-driven-backup-v1` helps only with requested private cloud backup, restore, connection or
inspection. It uses an existing cloud folder and system tar through `docatlas private-cloud`.
Choose backup names, tags and paths; preserve other local folders during restore. It never
hooks into another role's phase completion or changes its instructions. See the
[cloud backup guide](../guide/cloud-backups.md). Select it with `--only doc-driven-backup-v1`;
it has no other skill dependency. Codex also receives its `agents/openai.yaml` with
`allow_implicit_invocation: false`.

`doc-driven-maintainer-v1` inspects existing documents against code, tests and decisions when
you request documentation maintenance. Ask it to map each feature to the code and first document to
read, or to trace a period of service changes through Git and available PRs. It checks later fixes,
reverts and shared policies before proposing repairs in priority order. Diagnosis is read-only.
For large ranges it reports what it skipped. Each proposed edit keeps the same ID as its finding.

> Use doc-driven-maintainer-v1 to map checkout and refunds. Check the last three months for
> policy changes missing from our guides. Show the evidence and suggest a cleanup order.

If the report identifies a broken link as `F-2`, you can follow up with this request.

> Apply only the link repair in `F-2`. Leave the proposed guide merge for later.

It works directly or as a subagent, has no skill dependency, and is excluded from the default
install. Select it with `--all` or `--only doc-driven-maintainer-v1`. Like the backup role, it
includes a Codex policy with `allow_implicit_invocation: false`; ordinary coding and phase
completion do not call it. Other items have no additional policy file.

The command installs for Claude Code, Codex, and Antigravity. Other agents can still use the kit: the
skills and rules are plain Markdown in this folder, and `docatlas agents help` prints their
location in the installed package. An agent should ask you where its client keeps rules or skills
and adapt the files there. docatlas does not track or update those copies, so repeat this after
updating docatlas.

- The default installs the three default items into your home folder: `~/.claude/skills`,
  `~/.claude/agents`, `~/.agents/skills`, `~/.codex/agents`, `~/.gemini/config/skills`, and
  `~/.gemini/config/agents`, for the clients whose folders exist. Claude Code is found by
  `~/.claude`, Codex by `~/.codex` or `~/.agents`, and Antigravity by `~/.gemini/config`,
  `~/.gemini/antigravity`, or `~/.gemini/antigravity-cli`, so if you use only one of them you get
  only its files. Add `--only <name>` to install fewer items, `--target` (`claude`, `codex`,
  `antigravity`, or `all`) to choose clients, and `--project` to install into the project instead
  (`<root>/.claude/`, `<root>/.agents/skills/`, `<root>/.codex/agents/`, and `<root>/.agents/agents/`).
  Claude Code uses a global skill before a project skill with the same name, Codex reads project
  agents only in trusted projects, and Antigravity prefers project skills and agents over global
  ones; the command warns about these rules.
- After updating docatlas, run the same command again. Files you edited, files from a newer docatlas,
  and files managed by ctxbin are skipped; `--force` replaces them after saving a backup in
  `~/.docatlas/backups/`. Install records are kept in `~/.docatlas/agents.json`, or in
  `.docatlas/agents.json` for a project install.
- In docatlas 0.3.1 and earlier, the default was the designer only. Running the default command
  again now adds the implementer and reviewer; the preview shows them as `create` lines. To keep
  only the designer, use `--only doc-driven-designer-v1`.
- The command never asks questions, so an AI agent can run it for you. It prints one tab-separated
  line per file and exits with 3 when something was skipped. `docatlas agents help` lists every option,
  action, and exit code with the steps an agent should follow.
- It never edits your documents, `AGENTS.md`, or `CLAUDE.md`.

## Changing a skill or rule

1. Edit the file. Keep agent rule frontmatter to `name` and `description`.
2. Raise the item `version` in `manifest.json` and the skill's `metadata.version`, then raise `kitVersion`.
   A new item starts at 1.0.0 with an empty `previous` list and also raises `kitVersion`.
3. Move the old hashes into the item's `previous` list.
4. Record the new hashes printed by `node scripts/agent-kit.js hash <file>`.
5. Update the versions in the table above.
6. Check that METHOD.md, METHOD.ko.md, and the summary at the top of the repository README still match the rules.
7. Run `npm run check`.

An item may declare `invocationPolicy` with the exact
`skills/<name>/agents/openai.yaml` path and hash. It contains only the boolean
`policy.allow_implicit_invocation` and is installed only for Codex as `skill-policy`.
Keep its hash current with the same hash command. No arbitrary script/resource installation
is added by this field.
