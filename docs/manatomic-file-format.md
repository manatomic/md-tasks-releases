# manatomic file format

- **Status**: v1 (settled by MAN-3)
- **Scope**: the markdown/YAML files under the data root that are the single source of truth for tasks, docs, decisions and project configuration. Read and written by humans (editor, Obsidian), by agents (`manatomic tasks` CLI) and by the UI (server).
- **Implementation**: `packages/tasks-core` (`parseTask`, `parseDoc`, `parseDecision`, `parseConfig` and the matching `serialize*` functions). The fenced examples below tagged `file=...` are parsed by the tasks-core test-suite, so this document and the parser cannot drift apart.

## 1. Data root and layout

The data root defaults to `manatomic/` at the repository root (configurable; it is the umbrella folder shared by future manatomic tools).

```text
manatomic/
  config.yml                     # project configuration (section 6)
  tasks/<ID> - <title>.md        # tasks, subtasks, bugs, spikes and epics
  tasks/archive/<ID> - <title>.md  # archived tasks (section 8), same format
  docs/**/<name>.md              # free-form docs (brainstorms, research, specs)
  docs/**/<ID>/<file>            # a task's attachments: clips, screenshots, logs (section 9)
  docs/conflicts/<name>.md       # the other version of a text that two sides changed (section 7.2)
  decisions/<ID> - <title>.md    # decision records
  .manatomic/                    # what belongs to this machine: which project it is, and what a sync keeps (section 7.3)
```

- **Shared task folder**: a project in git can keep its data root outside every checkout, in one folder that all its branches, worktrees and tools share. Its files and rules are the same as anywhere else, with `config.yml` at the top. It lives in `~/manatomic-hub/<repo>`, with `-2`, `-3`, … added when that name is taken. Versions before 0.22 kept it in `~/.manatomic/projects/<repo>`: tools look there too, and once they moved it, a link at the old path leads to the new one. In a shared project tools never read a checkout's own copy instead, and when the folder can't be used, they fail. A symlink in each checkout, named by `shared.link` (section 6), leads to the folder for people and editors; tools don't use it. A sync server can carry the files to the project's other machines. Without one they are on this machine only, and nothing else has a copy. The project file (next point) makes a project shared, and nothing else does.
- **Project file**: `.manatomic.yml`, committed at the top of the code repo, says which project the tasks belong to, and which sync server it is on, if any. It holds no secret.

  ```yaml
  id: "2gB-IwpNDo3uQK-YZ5A8iA"
  server: "https://sync.example.com"
  ```

  A project on this machine only has `server: none`.

  `id` is the project's name, also on the server: 16 random bytes in base64url, so 22 characters of which the last is `A`, `Q`, `g` or `w`. It is quoted, since YAML reads some ids as numbers. `server` is `none`, or an `http` or `https` address with nothing after the host and port, and no user name or password. Other keys are ignored. A missing or wrong `id` or `server` is an error that names the file and the key, and so is one that may not be read, in the checkout a tool is asked from or in the main one: neither means that the project isn't shared. A missing `server` isn't taken for `none`, or a line that got lost would end a sync unnoticed.

  The task folder is a plain folder, in no git repository, and every clone of the repo on the machine uses the same one. Two more files connect it with the clones. Both belong to the machine and are never committed or uploaded:
  - `manatomic-project.json` in the git folder that all worktrees of a clone share (`git rev-parse --git-common-dir`) is the clone's note, `{ "id", "server" }`, `server` `"none"` without one. A clone without a note takes the first project file it finds in the checkout it is asked from, the main checkout and its other worktrees, and writes the note. Another worktree that may not be read is skipped. So a worktree on a branch from before the file finds the project too. After that the note's `id` counts, whatever file a branch has. Only the main checkout's file is still read: its `server` is the current address, and another `id` there is an error that names both files. `none` there never replaces an address that the clone knows, since the checkout may be on a commit from before the server was added. `sync logout` is what stops a sync.
  - `.manatomic/project.json` in the task folder, `{ "id", "repos" }`, says which project the folder is and lists the git folders of the clones that use it. Tools find the folder by this `id` among those in `~/manatomic-hub`; two folders with one `id` are an error that names both. `repos` leads from the folder back to a checkout, and an entry counts only when it is outside `~/manatomic-hub` and that clone's own note has the same `id`.

  To add a server, a tool writes its address into the checkout's project file and into the notes of the clones in `repos`, this one last. The `id` and the folder stay, and the first sync sends every file. One folder can't be on two servers, so the tool refuses when the note of another clone in `repos` has another address.

  When the machine has no folder with the `id`, tools fail and name the server, or say that the tasks are on the machine where they were shared. They start no empty folder, since its ids would begin at 1 again. Where there is no server, a folder without its `config.yml` or its `.manatomic/project.json` may be the only copy, so tools say how to repair it and never to move it away. Section 7.3 says how `tasks sync` carries the folder's files between machines. The first one in a clone makes the folder and gets the tasks from the server. It fills the folder under a name that no tool takes for a project, `.<repo>.<id>.new` in `~/manatomic-hub`, and renames it to its place in one step once it is whole: from half of the tasks a tool would give out an id that is taken. A sync that was stopped goes on with the same hidden folder, and a tool that is pointed at it, or runs in it, refuses it.

  `.manatomic/renumbered.json` in the task folder lists the ids that a sync took from tasks and decisions of this machine, since another machine had used them (7.1, Same new id): `[{ "kind", "from", "to", "title", "other", "at" }]`, `kind` `task` or `decision`, `other` the title of what has the id now, `at` when it was so in this folder, and further keys that tools add for themselves. `to` is empty for a deleted one whose id another machine has given to another one since: who still uses the id can mean the deleted one by it. A task that got another title, file name and text between two syncs counts as deleted too, unless the two have a log entry in common: another machine can't tell it from a new one. One with `elsewhere: true` was given by another machine, to a task that this folder had under `from` until then, and what this machine had not sent yet for that task got the new id with it: new files, edits of docs that went along with it there, and mentions, but for a text that names the id for the other task too, where the sync says the line. It says each such line for a decision, whose old id stays there, since no log tells when it got the new one. The new id is listed also when the other machine gave it long ago, since this folder had the old one until now. A sync lists each task once, from the id that it had in this folder to the one that it has, whatever it was called in between. They stand in the order in which they apply, one after the other: when `MAN-8` became `MAN-9` and the task that had `MAN-9` here became `MAN-10`, that one comes first. When tasks changed ids with each other, one of them goes by way of `MAN-0`, which nothing ever has: to that before the others, and from it after them. For 24 hours after `at` tools refuse to write to `from`, unless the caller says that it means the other one: an agent that still has the old id would write into the wrong task. A note stays for 90 days, since a branch from before it can be named after the old id, and is about the task that has the new one.
- **Names that start with a dot** in a shared task folder belong to this machine and are never uploaded. No list, search or index shows those at the top of the folder, such as `.manatomic/`; an entry below `tasks/`, `docs/` or `decisions/` is listed there like any other.
- **Ids** are `<PREFIX>-<n>` (`MAN-12`). Tasks, epics, subtasks, bugs and spikes share the task prefix from `config.yml`; decisions use `DEC-<n>`.
- **Filenames** are `<ID> - <title>.md`. Only the leading id is significant for resolution, so renaming the title part never breaks links. A name that ends in ` (conflict YYYY-MM-DD HHmm …).md` marks a conflict copy, the name manatomic notes gives one; Dropbox and Syncthing copies count too (section 8). When it shares its id with another file, the other file is kept (section 8, Duplicate ids).
- **Archived tasks** live under `tasks/archive/`, keeping any sub-folder they had under `tasks/`. A task is archived exactly when its path is under `tasks/archive/`; it carries `archived_at` and `archived_by` (3.1), keeps its id — no other task gets it — and its links still resolve. Tooling treats it as read-only until it is restored, leaves it out of lists and search unless asked, and still counts it in its epic's progress.
- **Wikilinks** (`[[MAN-12 - Login form]]`, `[[MAN-12 - Login form|MAN-12]]`) are Obsidian-compatible. Resolution takes the leading id of the link target; the rest of the target and any alias are display text. In YAML they must be quoted (`"[[...]]"`) because `[` starts a flow sequence.

## 2. General file rules

- UTF-8. Line endings are detected per file (`\n` or `\r\n`) and preserved on write, as is the presence or absence of a final newline.
- Every file starts with a YAML frontmatter block delimited by `---` lines. The frontmatter is YAML 1.2 core schema (dates are plain strings, never converted).
- **Passthrough**: unknown frontmatter keys, YAML comments, blank lines inside the frontmatter and unrecognised `##` sections are preserved byte-for-byte. Tools only re-render the specific key, item or entry they change. `serialize(parse(text)) === text` for any input.
- **Errors never throw.** Parsing a malformed file returns a best-effort model plus a list of `{ line, message }` errors with 1-based, file-relative line numbers.

## 3. Tasks

### 3.1 Frontmatter

| key | type | notes |
|---|---|---|
| `id` | `PREFIX-n` | required |
| `title` | string | required; the H1 is intentionally not used so Obsidian, the UI and the CLI agree on one title |
| `type` | `task \| bug \| spike \| epic \| subtask` | required; epics are tasks with `type: epic` |
| `status` | string | required; must be one of `config.yml` `statuses` (validated by tooling, not by the parser) |
| `epic` | wikilink | the epic this task belongs to |
| `parent` | wikilink | for `type: subtask`, the parent task |
| `sprint` | string | sprint id from `config.yml` |
| `milestone` | string | milestone id from `config.yml` |
| `assignee`, `reporter` | string | `@handle` for humans, `@claude` etc. for agents |
| `priority` | string | free text, typically `low \| medium \| high \| critical` |
| `deadline` | date-only `YYYY-MM-DD` | the day the task is due; a value that is not a real date is a parse error and is not used (section 8) |
| `external` | `<tracker>:<key>` | the ticket on a shared board this task stands for, such as `jira:APP-1423` or `azure:20417`. The tracker is a lowercase word (`[a-z][a-z0-9-]*`), the key has no spaces: for `jira` a project key and a number (`[A-Z][A-Z0-9_]*-\d+`), for `azure` a work item number, for any other tracker any text. A malformed value is a parse error and is not used (section 8). The task keeps its own id |
| `labels` | string list | |
| `related` | wikilink list | linked docs, decisions or other tasks (shown on the task page) |
| `created`, `updated` | ISO 8601 string | maintained by tooling |
| `plan_approved_by`, `plan_approved_at` | string, ISO 8601 | the **plan-approval marker** (3.5) |
| `archived_at`, `archived_by` | ISO 8601, string | when and by whom the task was archived; set on archive, removed on restore (section 8) |
| `seen_by`, `seen_at` | string, ISO 8601 | the **seen marker** (3.6) |
| anything else | any | **custom fields** — passthrough, exposed on the model as `custom` and validated against `config.yml` `custom_fields` by tooling |

### 3.2 Sections

The body is split on `##` headings. Five section titles are recognised (case-insensitive): `Description`, `Acceptance criteria`, `Implementation plan`, `Decision log`, `Summary`. Any other `##` section is kept verbatim as an unknown section. Deeper headings (`###` …) inside Description / Implementation plan / Summary are ordinary content. Text before the first `##` heading is preserved as a preamble.

- **Description** — markdown, the *why* and scope.
- **Acceptance criteria** — checklist, see 3.3.
- **Implementation plan** — markdown, the *how*; its approval state is the plan-approval marker (3.5).
- **Decision log** — typed entries, see 3.4. Replaces free-form comments.
- **Summary** — markdown, PR-ready completion summary ("Copy for PR").

### 3.3 Acceptance criteria

```text
- [ ] <criterion text>
  - verify: <shell command>
  - evidence: <pass|fail> by <who> at <ISO timestamp> (<commit sha> on <branch>): <short output>
```

- One top-level checkbox item per criterion; items are numbered by position (1-based) in CLI and UI, never in the file.
- `verify:` is optional. A criterion without `verify:` is **manual**.
- `evidence:` is written by `manatomic tasks task verify` and the server's verify endpoint (which the web UI calls) — never by hand or by Obsidian. `(<sha> on <branch>)` and `: <output>` are optional. Output is a single line; long output is truncated by the writer.
- **Branch**: ` on <branch>` names the branch the commit was on, so a task says where its code is before that code lands. Without a branch, as on a detached `HEAD`, the parentheses hold the sha alone, `(<sha>)`, and so does evidence written before branches were recorded. The name is one token: the writer drops `(`, `)`, white space and control characters from it, which git allows in a name and which would break the line. Parentheses that don't read as `<sha> on <branch>` are one commit text. A task's own branch (`branch` in the JSON shape, `task view`) is the one its newest evidence with a branch names; evidence without one, like a manual check, doesn't change it.
- **Manual evidence**: a person's check of a manual criterion is recorded as `- evidence: pass by <who> at <ISO timestamp>: manual check` — written by `task verify --ac <n> --manual --by <who>` or a Passed answer in the web UI, which tick the box in the same write. It runs nothing, so it works with `verify.enabled` off; a criterion that has a `verify:` command is refused. A plain checkbox click still ticks without evidence. The derived state stays `manual`, and readers recognise the `manual check` output to show who checked it and when. A person's **failed** check is recorded as `- evidence: fail by <who> at <ISO timestamp>: manual check: <what>` — written by `task verify --ac <n> --manual --failed <what> --by <who>` or a Failed answer (`recordManualAnswer`, section 8), which untick the box in the same write. `<what>` is what went wrong, collapsed to one line and kept whole; `: <what>` is left out when there is none. The line stays on the criterion until the next answer: a pass replaces it, Not run yet drops it, and so does ticking the box through the tools, or unticking one that was ticked in an editor. The derived state is still `manual` (rule 1 below). A ticked box wins over a fail line, so readers show the failure only while the box is unticked.
- **Writer rules** (`verify.*` in section 6): the command runs with `sh -c` in the parent directory of the data root by default, and a caller may name another directory (the CLI's `task verify --cwd <dir>`, for a data root that lives outside the repo); output is combined stdout and stderr collapsed to one line and truncated to `max_output` characters keeping the tail (an elided line starts with `…`); a command that outlives `timeout_seconds` is killed and recorded as `fail` with an output starting `timed out after <n>s` — the kill signals the `sh` process, so a still-running grandchild may linger; `<sha>` is `git rev-parse --short HEAD` in that directory and `<branch>` is `git branch --show-current`, both read before the first command runs, and the parentheses are omitted outside a git repo; a criterion without `verify:` is manual, its command is never run, and only a person's check, passed or failed (Manual evidence above), writes its evidence.
- The **checkbox is the single source of truth** for "done". Tooling may refuse to check a manual criterion without a human doing it, but the parser only reports state.
- Unknown sub-bullets and continuation lines under an item are preserved. Indented continuation lines are the criterion's **steps** — by convention a manual criterion's numbered walk-through, one step per line indented two spaces under the checkbox line, details as `-` bullets under their step. Readers expose them with the common leading indentation removed (`steps` in the JSON shape, `[]` when there are none); a writer adding a criterion from multi-line text takes the first line as the criterion and indents the remaining lines this way, whatever indentation it was given.
- **Editing criteria** (section 8): rewording a criterion, editing its steps and moving it keep its checkbox and evidence; changing or removing its `verify:` command clears its `evidence:` and unticks it, since the evidence was for another command.
- **Derived state** (`AcItem.state`):
  1. no `verify:` ⇒ `manual`
  2. evidence result `fail` ⇒ `failing`
  3. evidence result `pass` ⇒ `verified`
  4. otherwise ⇒ `pending`

### 3.4 Decision log

Each entry is a `###` heading of the form `### <type> | <author> | <ISO timestamp>` followed by free markdown until the next entry. `type` is one of `plan`, `decision`, `progress`. `author` is `@handle` (human) or the agent handle (`@claude`). Entries are append-only and kept in file order (chronological). Content under `## Decision log` before the first entry is preserved as a preamble; a `###` heading that does not match the grammar is reported as a parse error and kept verbatim.

```text
### decision | @najdan | 2026-08-22T10:30:00Z
Use the yaml package instead of a hand-written YAML subset.
```

**Question and answer.** A question put to a person, its options and the outcome are recorded as one `decision` entry in this convention, which tooling parses (`parseDecisionQa`) and the UI renders as question, options, recommendation and choice:

```text
### decision | @claude | 2026-08-22T10:35:00Z
Q: Which port should serve use? / Options: 4400, 8080 (free) / Recommendation: 4400 / User chose: 8080 (free)
```

- The parts are `Q:`, `Options:`, `Recommendation:` and `User chose:` (or `Chosen:`), separated by ` / `; every part but `Q:` is optional, and prose after the last part is kept as a note.
- `Options:` splits on `;` outside parentheses when there is one, else on commas outside parentheses; an option's label is the text before a `/`, `.` or `?` that explains it.
- Writers list every option they offered in `Options:`, and write `Recommendation:` and `User chose:` as one option's label, copied word for word, with any reason after ` — ` (`User chose: 8080 (free) — 4400 is taken`). An answer outside the offered options is written as given.
- An entry with no `Q:`, or with several, is plain text. An entry that records `User chose:` or `Chosen:` is **answered**: it no longer waits on anyone.
- The UI marks the chosen option, and shows an answer outside the options as an extra answer marked custom. It says the choice went against the recommendation only when the two name different offered options or, with no options recorded, share no meaningful word; when it cannot tell, it shows no badge.

### 3.5 Plan-approval marker

"Approved by you" on the implementation plan is recorded in frontmatter as `plan_approved_by` (who) and `plan_approved_at` (ISO timestamp). Both keys present ⇒ plan approved; tooling removes them whenever the `## Implementation plan` body changes, so approval always refers to the plan as it was read. The approval is *also* a normal `decision` entry in the decision log when a human approves via UI/CLI, which keeps the audit trail readable without the marker.

### 3.6 Seen marker

"Seen" on a task is recorded in frontmatter as `seen_by` (who) and `seen_at` (ISO timestamp) — the web UI's Agents → Needs you writes them with Mark as seen. A task seen since its last decision-log entry (`seen_at` not older than that entry's timestamp) is left out of Needs you; a newer entry brings it back. Writing the marker does not change `updated`, since the task's content did not change.

### 3.7 Example

```markdown file=manatomic/tasks/MAN-12 - Login form validation.md
---
id: MAN-12
title: Login form validation
type: task
status: In Progress
epic: "[[MAN-3 - Onboarding]]"
sprint: S2
milestone: M1
assignee: "@claude"
reporter: "@najdan"
priority: high
labels: [web, forms]
related: ["[[DEC-7 - Client-side validation]]", "[[2026-08-20-login-ux]]"]
component: web
created: 2026-08-20T09:12:00Z
updated: 2026-08-22T10:31:00Z
plan_approved_by: "@najdan"
plan_approved_at: 2026-08-21T15:00:00Z
---

## Description

Users get no feedback when the login form is submitted with an invalid email.
Show inline validation before the request is sent.

## Acceptance criteria

- [x] Invalid email shows an inline error before submit
  - verify: bun test packages/tasks-web -t login-validation
  - evidence: pass by @claude at 2026-08-22T10:30:00Z (a1b2c3d): 4 tests pass
- [ ] Error copy reviewed by design
- [ ] Submit button disabled while the form is invalid
  - verify: bun test packages/tasks-web -t submit-disabled
  - evidence: fail by @claude at 2026-08-22T10:30:00Z (a1b2c3d): expected disabled, got enabled

## Implementation plan

1. Add `validateEmail` to the form model.
2. Render the error under the input.

## Decision log

### plan | @claude | 2026-08-21T14:50:00Z
Proposed the two-step plan above. Validation stays client-side; the API already rejects bad emails.

### decision | @najdan | 2026-08-21T15:00:00Z
Plan approved.

### progress | @claude | 2026-08-22T10:31:00Z
Step 1 done, step 2 in progress. Submit-disabled test still failing.

## Summary

Inline email validation on the login form with disabled submit while invalid.
```

## 4. Docs

Docs live anywhere under `docs/` (sub-folders are free: `brainstorms/`, `research/`, …). Frontmatter:

| key | type | notes |
|---|---|---|
| `title` | string | required |
| `type` | string | free, e.g. `brainstorm`, `research`, `spec` |
| `status` | string | free, e.g. `draft`, `explored`, `final` |
| `tags` | string list | |
| `related` | wikilink list | tasks, decisions or other docs |
| `created`, `updated` | ISO 8601 string | |
| anything else | any | passthrough `custom` |

The body is free markdown and is never restructured.

```markdown file=manatomic/docs/brainstorms/2026-08-20-login-ux.md
---
title: Login UX brainstorm
type: brainstorm
status: explored
tags: [web, onboarding]
related: ["[[MAN-12 - Login form validation]]", "[[DEC-7 - Client-side validation]]"]
created: 2026-08-20
author: "@najdan"
---

# Login UX brainstorm

## Problem

Users abandon the login form when errors only appear after submit.

## Decisions

- Validate inline.
```

## 5. Decisions

One file per decision under `decisions/`, `DEC-<n>` ids. Frontmatter:

| key | type | notes |
|---|---|---|
| `id` | `DEC-n` | required |
| `title` | string | required |
| `status` | `proposed \| accepted \| rejected \| superseded` | required |
| `date` | ISO 8601 date string | required |
| `deciders` | string list | |
| `supersedes`, `superseded_by` | wikilink | |
| `related` | wikilink list | |
| anything else | any | passthrough `custom` |

The body is free markdown; the conventional headings are `## Context`, `## Decision`, `## Consequences` but they are not enforced.

```markdown file=manatomic/decisions/DEC-7 - Client-side validation.md
---
id: DEC-7
title: Client-side validation
status: accepted
date: 2026-08-21
deciders: ["@najdan"]
related: ["[[MAN-12 - Login form validation]]"]
---

## Context

The API rejects malformed emails but the form gives no feedback.

## Decision

Validate in the browser before submitting; keep server validation as the safety net.

## Consequences

Duplicate rules live in two places until a shared schema exists.
```

## 6. `config.yml`

```yaml file=manatomic/config.yml
prefix: MAN
statuses:
  - To Do
  - In Progress
  - name: In Review
    category: in_progress
  - name: Done
    category: done
issue_types: [task, bug, spike, epic, subtask]
custom_fields:
  - name: component
    type: select
    options: [web, server, core]
  - name: estimate
    type: number
  - name: people
    type: links
sprints:
  - id: S1
    name: Sprint 1
    start: 2026-08-11
    end: 2026-08-22
  - id: S2
    name: Sprint 2
    start: 2026-08-25
    end: 2026-09-05
    goal: Ship login
milestones:
  - id: M1
    name: v1 public beta
    start: 2026-09-01
    due: 2026-10-01
boards:
  - id: B1
    name: Web work
    group_by: labels
    columns: [web, forms]
    swimlanes: component
    filters:
      status: [To Do, In Progress]
      custom:
        component: [web]
definition_of_done:
  - Tests pass
  - Docs updated
verify:
  enabled: true
  auto_check: false
  timeout_seconds: 60
  max_output: 200
avatar:
  text: MA
  color: "#3b82f6"
  image: assets/logo.svg
features:
  sprints: true
  plan_approval: false
archive:
  after_days: 30
```

- `prefix` (required) — task id prefix: letters and digits, starting with a letter. Files are named after it, so one with a slash, a backslash, a control character or a dot at its start is an error, and the data root can't be opened or synced with it.
- `statuses` — ordered list; each entry is a string or `{ name, category }` where `category` is `todo | in_progress | done`. Strings default to `todo` for the first entry, `done` for the last and `in_progress` in between. The first status is the default for new tasks.
- `issue_types` — allowed `type` values (default `[task, bug, spike, epic, subtask]`).
- `custom_fields` — `{ name, type: text | number | select | date | boolean | links, options?, required? }`. A `type: links` field holds a list of wikilinks, `[[target]]` or `[[target|alias]]`, written as a block list of quoted strings (`people:` then `  - "[[Vincent]]"`), as Obsidian writes a list property. Its targets need not resolve: a links field usually names notes outside the data root, such as people.
- `sprints` — `{ id, name, start, end, goal? }`; a task is in a sprint when its `sprint` equals the id. The list is writable through `setConfig` (section 8), which replaces it whole — the web UI creates sprints this way.
- `milestones` — `{ id, name, start?, due?, description? }`; a task is in a milestone when its
  `milestone` equals the id. Both dates are ISO `YYYY-MM-DD` and both are optional: `due` is what
  puts a milestone on the roadmap's chart, and a missing `start` is derived by the UI from the
  previous milestone's `due` — derived, never stored.
- `boards` — named boards the web app shows beside the built-in status board, `{ id, name, group_by?, columns?, swimlanes?, lanes?, filters? }`. The list is writable through `setConfig` (section 8), which replaces it whole, and an empty list removes the key. A task is never rewritten by a board: boards only read and group what tasks already carry.
  - `group_by` is what the columns are: `status` (the default), `labels` or a custom field's name. `swimlanes` is what the rows are, from the same choices, and differs from `group_by`. `setConfig` refuses a list where they match, and so refuses every whole-list save until a hand-written board like that is fixed.
  - `columns` and `lanes` are the exact values shown, in order, numbers and booleans read as strings. Without one an axis shows: for `status`, the configured statuses in order, plus any unknown status found, leaving out statuses a saved `status` filter excludes; for a `select`, its options in order, plus any unknown value found; for a `boolean`, true and false; anything else, the distinct values on the tasks the board's saved filters match, numbers numerically and the rest alphabetically.
  - The **None** column or lane, always last, holds tasks with no listed value on that axis. Status has no None: a task on an unlisted status is left out. A task with several values on an axis (`labels`, or a `links` field, compared by target without alias) shows one card per listed value.
  - `filters` are the board's saved filters: `status`, `type`, `assignee`, `labels`, `epic`, `sprint`, `milestone`, each a list, and `custom`, a map of custom-field name to list. A task matches when it holds any listed value in every dimension set. A dimension whose feature is switched off is ignored and kept.
  - Unknown keys on a board and inside its `filters` are ignored, so a newer app's board blocks no save, and a save replaces them with the list it was given. What a board names need not exist: a `group_by` or `swimlanes` naming no field is the UI's to report, never a config error. A board with no `id` is a config error; `name` defaults to the id.
- `definition_of_done` — default checklist copied into new tasks' acceptance criteria by tooling.
- `verify` — how `manatomic tasks task verify` may run acceptance-criteria commands: `enabled` (default `false`), `auto_check` (default `false`), `timeout_seconds` (positive integer, default `120`) and `max_output` (positive integer, default `200`, the characters of output kept in an evidence line). The whole map is optional; a key of the wrong type is a config error naming it and keeps that key's default.
- `features:` — which parts of the web app the project uses: `sprints`, `epics`, `roadmap` (the roadmap and milestones), `archive`, `docs` (docs and decisions), `agents` (the agents feed and its needs-you count) and `plan_approval`, and the task detail sections `acceptance_criteria`, `plan`, `decision_log` and `summary`, and `task_tabs` (the task page shows one section at a time behind tabs; off, every section on one page), each a boolean defaulting to `true`. A switched-off feature's screen, nav item, task fields, filters and keys are hidden in the web app; nothing in the files changes and no CLI command is refused. A switched-off task detail section leaves the task page, and so does what is built from it: acceptance criteria progress, columns and verify buttons; plan approval; the decision-log questions that wait on someone. With `plan_approval: false` (or `plan: false`) an unapproved plan waits on no one. A host may default a key the file does not set differently (the Obsidian plugin starts with the four task detail sections off); a key the file sets always wins. A non-boolean value is a config error naming the key and keeps that default; unknown keys under `features:` are kept and ignored.
- `archive` — `after_days` (positive integer, default `30`): how many days a Done task waits, by its `updated` date, before `task archive --stale` and the web UI's Archive now take it. Nothing archives in the background.
- `avatar` — how the project shows in the hub's rail and Projects page in place of its prefix:
  `text` (1–4 characters, counted as graphemes so an emoji is one), `color` (`#rgb` or `#rrggbb`,
  quoted — an unquoted `#` starts a YAML comment) behind the text or image, and `image` (a png,
  jpg, jpeg, gif, webp or svg file). `image` is relative to the data root's **parent folder** —
  the repo folder, where verify commands also run — uses forward slashes, and may not be
  absolute or climb out with `..`; a host serving it also refuses a symlink that resolves outside
  that folder. The image wins over the text when both are set; without `text` or `image` the
  default (the prefix) shows, on `color` when one is set. Every part is optional and a bad part is
  a config error naming it, dropping only that part. A file uploaded from Settings is stored as
  `<data root>/avatar-<8 hex>.<ext>` and referenced here.
- `shared` — only in a shared task folder (section 1), where it holds one optional key:

  ```yaml
  shared:
    link: manatomic
  ```

  `link` (default `manatomic`) is the folder's name in a checkout, relative to its top, with
  forward slashes; it may be nested, such as `apps/x/backlog`. It may not be absolute, contain an
  empty part, one that starts with a dot (`.git`, `.claude`) or one called `node_modules`, a control
  character or any of `\ ! # * ? [ ]`, or start or end with a space. In a checkout whose
  `.gitignore` ignores another name than the default, no link is made: programs load code from
  such folders. A bad link is a config error and keeps the default. Any other key under `shared`
  does nothing and is preserved, such as the `auto` that versions 0.18 to 0.20 wrote. `shared`
  doesn't make a project shared, the project file does (section 1); anywhere else it does nothing
  and the CLI warns about it. In a shared project "the data root's parent" means the folder that
  holds the link in a checkout: `verify:` commands run there in the caller's checkout, and
  `avatar.image` is relative to it in the main checkout, except that a path starting with the
  link's last part is in the shared folder.

Unknown top-level keys are preserved and exposed as `custom`.

A data root without a `config.yml` that can be read is not synced, in either direction: one that
was emptied by mistake would delete the tasks on every machine.

A UI save (`setConfig`, section 8) rewrites only the keys it was given and edits the file
through the YAML document model, so unknown top-level keys, untouched managed keys and the
comments attached to either survive byte-for-byte — a comment *inside* a list the save
rewrites does not, because that list is re-emitted. A status is written as a bare string
when its category is the one its position already implies and as `{ name, category }`
otherwise, so a hand-written file does not churn. `verify` and `avatar` are written one
sub-key at a time, leaving sub-keys the UI does not manage alone; an `avatar` the save leaves
empty is removed. `features` and `archive` are written one switch at a time too, and only the
switches a save carries.

## 7. Concurrency (v1): last-write-wins with a conflict signal

Three writers touch the same files: the human's editor/Obsidian, agents via the CLI, and the UI via the server. Writes to one folder are **not** merged. Two versions of a whole data root, such as those of two machines, are (7.1).

**One writer at a time.** The CLI and the server take a lock on the data root before a write, read the files again under it, and free it after the write, so what another program wrote just before is kept and a new id is really free. The lock is `flock` (exclusive) on the data root folder itself: there is no lock file, and the system frees it when its holder dies. A program that can't get it within 10 seconds fails with `locked` and writes nothing; in the server, writes that wait for each other count from when they were asked for, so they don't add up. It is not held while a `verify:` command runs, and the evidence a verify run recorded before a `locked` stays. Windows and file systems without `flock` have no lock between programs. Editors and Obsidian don't take it; their edits are seen because each write reads first.

**Whole files.** A write goes to a temp file beside the target, named `.<name>.<random>.tmp` (`<random>` is 8 hex digits, a long `<name>` is cut to 80 characters), which is then renamed over it, so a reader never sees half a file. The file keeps its permissions, and a symlink stays one: the file it points at is replaced. A read-only file is refused. A new attachment gets its name only when it is whole. A program that dies in between can leave a temp file behind; readers skip dotfiles, and it can be deleted.

1. Every read returns the parsed model **and** a `fingerprint` (`fingerprint(text)`, FNV-1a over the exact bytes) of the text it was parsed from.
2. A writer passes the fingerprint it read back with the write (`If-Match` semantics). The server re-reads the file, compares fingerprints, writes the new content regardless (**last write wins**), and reports `conflict: true` when the fingerprints differed. The CLI prints a warning; the UI shows a conflict banner with a "reload" action.

   Over HTTP the tasks server realises this literally: the client sends the fingerprint it read in the **`If-Match` request header** (the bare fingerprint, not ETag-quoted), and every mutation answers `{ entry, fingerprint, conflict }` — **`conflict`** being that flag. Create and delete endpoints have nothing to match against and ignore the header. The endpoint list is in the README's Server section.

   The CLI realises it with the **`--if-match <fingerprint>`** option on its task-mutating commands (`task edit`, `task verify`): pass the fingerprint a `task view` (or a previous mutation) printed, and the CLI compares it against the file it loads for this invocation, writes regardless, and on a mismatch prints a conflict warning to stderr in plain mode; with `--json` the mutation payload carries the same **`conflict`** flag instead. Without `--if-match` there is nothing to match against — no warning, `conflict: false` — and create commands take no fingerprint, exactly like the server's create endpoints.
3. The file watcher re-parses on change and pushes the new model; an open UI page that has unsaved field edits shows the same banner instead of silently reloading.
4. Because tools re-render only the node they change and preserve everything else byte-for-byte, two non-overlapping edits that race lose at most the later one's view of the earlier one — never unrelated content.

### 7.1 Merging two versions of a data root

`mergeFolder(base, ours, theirs, readers)` brings two versions of a data root together, and `mergeTask` two versions of one task. `base` is the version both come from; for a file without one it is empty. They read and return texts and write nothing. To apply a merged folder, read the bytes that `writes` takes from a path first, then delete, then write: that path may be one of `deletes`, and macOS takes two names that differ only in case for one file.

- **The sides are equal.** The result is the same when they are swapped, so two machines that merge the same versions get the same bytes. The one exception is which of two tasks gets a new id (Same new id, below).
- **Later** is the side that changed the file last; on a tie, the one whose text sorts higher. This is the time of the file and not of the field, so an older status change can win when that side added a log line afterwards. A time without a zone is read as UTC. With a sync server (7.3) a version that the server has counts from when it got it, and one that it doesn't have yet from when the file was written, but never from later than now. So of two edits the one that was made first can be the later side, when it was sent after the other one was made.
- **A file that one side changed** is taken from that side byte for byte. Everything below is about files that both sides changed.
- **A note** names what the merge had to decide. In a task all notes are one `progress` entry by `@manatomic` in its log: `Merged with changes from another machine: status: kept Done, not Needs Review.` Its time is the later side's. After a sync server went back to a backup (7.3) it begins with `Merged with changes from the sync server after it was put back to a backup:`. Settings, docs and decisions have no log; their notes go to the caller.

**Tasks**, by field:

- **Frontmatter**, key by key: a key that one side changed or removed is taken from that side; of two changes the later one stays, with a note. `labels` and `related`, and `tags` and `deciders` in docs and decisions, keep what each side added and removed; one that can't be read as YAML is one value, like any other key. `updated` is the higher date. `seen_by` with `seen_at` and `archived_at` with `archived_by` are pairs, and get no note.
- **The plan and its approval are one unit**, so an approval never stands beside a plan that nobody approved (3.5). An approval of the old plan is dropped when the other side changed the plan. When both sides changed the plan, both versions are kept (7.2) and no approval stays.
- **Description, summary, the text before the first section and unknown sections**: when both sides changed one, the later version stays in the task and the other one is kept (7.2). A section that one side removed is gone, unless the other side changed it.
- **Acceptance criteria** have no id. They are matched by equal text, then by equal `verify:` command, then by the same position, the last only when neither side has more or fewer criteria than the base.
  - One that a side deleted stays deleted, unless the other side changed it. One that a side added stays.
  - Another text at the same position may be a new wording or another criterion. When the other side changed the old one's tick, evidence or command meanwhile, they count as two: the old one stays with what that side did, and the new one doesn't get it.
  - Text and steps: the changed one, or the later one with a note.
  - A command goes with its evidence and its tick. One changed command brings its side's three; of two different ones the later side's three stay, with a note.
  - With one command, evidence that one side changed or removed is taken from that side, and of two runs the newer one stays. The tick is merged by itself, but failing evidence from a side that has the box unticked also unticks it.
  - Order: the base's, then what the later side added, then what the other side added. A move that one side made is not kept.
- **Decision log**: every entry of both sides, once; entries are the same when their type, author, time and text are. The base's come first in their order, then the new ones by time. A code block that an entry or a section leaves open to the end of its file is closed when something comes after it in the merged one.

**The folder**, by file:

- **Which files are one**: files with the same path; then tasks and decisions left over with the same id, since a new title renames the file and archiving moves it. Several of those files with one id are paired by filename, then by title, then when only one is left on each side and the two have a log entry in common, other than one that a renumbering or a merge wrote, or differ in the title only: they have the same text and the same criteria, and the new one didn't get the id by a renumbering since. Others stay apart, and so does a file made on another day, since an id can go to another task: an edit of the one that had it would else end up in that. So a task without a log entry that gets another title and another text at once counts as a new task, and so does one that has nothing but a title and gets another one. When the other side changed it, both stay. Conflict copies (section 8) are left out.
- **Moved and edited**: archiving, the sub-folder and the filename are merged by themselves, so a task that one side archived and the other renamed or edited is archived, with the new name and the edit.
- **Deleted**: gone when the other side didn't change the file, else the changed file stays, with a note.
- **Same new id**: two new files with one id are one task when they have the same `created` and the same path, the same title or a log entry in common, and are merged without a base. Decisions need the same `date` and the same path or title. Without a day on both sides, the path and the title have to be the same. Otherwise both stay, and ours is returned in `renumber`, since theirs is already shared: it needs another id, and its docs and attachments, which stay apart from theirs, are named with it. So is every other text where only our side names the id, neither theirs nor the base: nobody there knew of their task, so each mention means ours and gets the new id too. Files whose id several files had before are not returned.
- **`config.yml`**: by key, and maps such as `verify` by sub-key. A list is one value: of two changes the later one stays, with a note. Comments are those of the later side.
- **Docs and decisions**: the frontmatter by key, the body line by line. Changes of the two sides that overlap or touch (one ends on the line where the other starts) count as the same lines, unless both sides wrote the same. When both sides changed the same lines, the later body stays and the other one is kept (7.2).
- **Verification docs** (section 10): section by section, matched by the criterion in the heading. A section gets the number that its criterion has in the merged task, also when only one side wrote the doc. A section whose clip would be another file afterwards gets a `- Clip:` link to the one it had.
- **`.gitignore`**: line by line; where both sides changed the same lines, the lines of both stay.
- **Any other file** with different bytes on both sides is kept twice: the later one under its name, the other one as `<name> (2).<ext>`, with the name cut when the whole would be longer than 255 bytes. A criterion's evidence (section 9) keeps its number instead: a second `ac-2.mp4` is `ac-2-file.mp4`. Kept versions with one name get `-2`. Two names that differ only in case, one from each side, count as one name, and so do others that a Mac's disk has one file for, such as `Straße.md` and `Strasse.md`. A file whose name is a folder on the other side gets another name too, `<name> (2)`; the folder keeps its own.
- **A folder that each side spells another way** (`docs/Design` and `docs/design`, or `Straße` and `Strasse`) is one folder and gets one name, for all its files: the one of the side that renamed it, else the first by code unit. The folders of this format (`tasks/`, `docs/` and so on) keep the names they have here. A side that has both spellings is on a disk that tells them apart, and then each stays.

A folder that is in use is changed while other programs work in it. Section 7.3 says how a merge gets into such a folder.

### 7.2 Kept versions

When both sides changed one text, only a person can choose. The later version stays where it is, and the other one becomes a doc, `docs/conflicts/<ID or doc name> <section> <YYYY-MM-DD>.md`; a second one on that day ends in `-2`. The ID or doc name is cut when the whole would be longer than 255 bytes. The file it belongs to doesn't say so, and older versions show the doc like any other. Its frontmatter, besides `title` and `created`:

| key | type | notes |
|---|---|---|
| `type` | `conflict` | what makes the doc a kept version |
| `for` | string | the id of the task or decision, or the key of the doc (section 8, Doc identity) |
| `for_type` | `task`, `decision` or `doc` | what `for` names, since the key of a doc can look like an id |
| `for_file` | string | the filename of the task or decision, only when another file in the merged folder has its id too |
| `section` | string | the heading of the task's section, ` (2)` added for a second section with that heading, or `preamble`; `text` for the body of a doc or a decision, and `AC <n>` for a section of a verification doc |
| `from` | string | where this version comes from: the name of a machine, `another machine`, or `the sync server after it was put back to a backup` (7.3); left out when unknown |
| `at` | ISO 8601 | when that side last changed the file; its date in UTC is the one in the filename |

The body is the text itself, for `AC <n>` with its heading. `listKept(index)` lists them, and `resolveKept` settles one (section 8).

```markdown file=manatomic/docs/conflicts/MAN-12 Implementation plan 2026-08-22.md
---
title: "Other version of MAN-12: Implementation plan"
type: conflict
for: MAN-12
for_type: task
section: Implementation plan
from: MacBook Pro
at: 2026-08-22T10:31:00Z
created: 2026-08-22
---

1. Add `validateEmail` to the form model.
2. Render the error above the submit button.
```

### 7.3 A folder on a sync server

A sync server can keep a shared task folder (section 1) the same on several machines. Each machine has its own folder, and a sync sends what changed in it and brings what the others sent. `tasks sync` does one, and a running hub syncs its projects by itself. When both sides changed something, the folders are merged by 7.1, with the server's files as `theirs`, so of two new tasks with one id the one of this machine gets another, which `.manatomic/renumbered.json` then lists (section 1). So does a new task whose id is in the names of files under `docs/` that a deleted task has left on the server and that this folder didn't have yet: else they would count as its own, as they do where the folder has them already. A task that somebody renumbers on one machine (section 8) and somebody else edits on another stays one task, with the new id and the edit, whoever syncs first. The same goes for a decision, and for a doc or an attachment that one person moves and another one edits. The server stores the files as they are, not encrypted: whoever can log in to it can read them.

**What is carried**: every file of the folder with its path, attachments too, and that a file was deleted. Whether a file is executable is not. A text that isn't UTF-8 keeps every byte, also in a merge. These stay on the machine, and a sync names each of them with the reason, but for a `.git`, a `.DS_Store` and what a write left behind:

- a file or folder whose name starts with a dot. A `.gitignore` does nothing here;
- a symbolic link, and a folder with a `.git` in it;
- a file over 50 MB, one that the server finds too large, one that can't be read, and one that changes each time it is read;
- a name that not every machine can have: with a `\`, with bytes that are no text, or longer than 255 characters (bytes, on other systems than a Mac).

In the same way a file of the server stays away from a folder that can't have it: when its name is one of those or this disk refuses it, when a link is on the way to it, when another file is in its place whose name this disk takes for the same one, or when the file or its folder can't be written. Everything else syncs. The other version of a file that a merge keeps goes to `docs/` when its own folder takes no new file, and to the top of the task folder when that takes none either. A file that stays out is never deleted on the other side for it. The machine remembers the version that both had, so once the file takes part again, what changed on either side is merged.

**One name on a disk that knows no other.** Most Macs have one folder for `docs/Design` and `docs/design`. When the project has files in both, such a machine gives the folder one name for all of them, the first by code unit; the folders of this format (`tasks/`, `docs/` and so on) keep theirs. One of those that somebody renames to `Tasks` there gets its name back with the next sync, since no other disk would find the tasks in it. When two files would get one path by that, each keeps its own name, and the machine has one of the two. The two forms of a letter such as `é` are one name on every Mac: there a file is called what the project calls it.

**The state** is `.manatomic/sync.json` in the task folder: what this machine last had in common with the server. It belongs to one folder on one machine, is never carried, and is replaced as a whole file (above). Only a sync reads it or writes it, and a program that finishes a stopped one (below). It is JSON, with these keys and others that only the sync itself needs:

| key | notes |
|---|---|
| `format` | `1`. A sync refuses a file with a higher one and leaves it as it is |
| `project` | the `vaultId` and the `id` of the project on the server that this is about. A sync as another project, or with a login of another vault, changes nothing |
| `synced`, `lastSync`, `error` | whether a sync ever went through, when the last one did, and why the last one failed (`null` when it didn't) |
| `snapshot` | what the sync engine knows of the server, with the text of every file |
| `index` | per path the SHA-256 of the version that the folder and the engine last agreed on, with the file's size and times, by which a change is noticed |
| `newIds` | new ids that a sync gave out and that aren't known to have reached the server |
| `gone` | the ids that no task or decision of the folder has any more, with the time of the sync that noticed, and the title and the object of what had it; after 7 days they go |
| `arriving` | only while a sync changes the folder: what each file was (`before`), what it is to be (`target`), and which gets another name (`moves`) |

Files that are on their way lie in `.manatomic/tmp/`. A state that can't be read is renamed to `sync.json.broken`, and the sync goes on without a common version: nothing is lost then, but where the two sides differ both versions are kept, and a file that was deleted since can come back. Whoever moves the file away gets the same, for example to send a project again that the server has lost.

**Before anything is sent or written** both sides must have a `config.yml` that can be read. Only the first sync of a clone has none here yet: it fills a hidden folder, which gets its place once it is whole (section 1). A folder that was emptied by mistake looks like one in which every task was deleted. So with no `config.yml`, or with a broken one, the sync does nothing, on either side.

**Applying a merge to a live folder.** The folder is changed under its lock (above), and never while the server is asked; two syncs of one folder take turns by a lock on `.manatomic/`.

1. The files that come are fetched first. The plan for the whole folder is then saved as `arriving`, before the first change. Only the files that differ are changed.
2. Each file is written beside the others under a temp name, in `.manatomic/tmp/`, and renamed over the old one. New names come before old ones go, so a file is there twice for a moment and never not at all; only where a file takes the name of a folder, or a folder that of a file, the old one goes first. A name that only gets another case is renamed. Nothing is written through a link or outside the folder.
3. Right before a file is replaced or deleted it is read again. When it isn't what the plan began with, someone edited it: the folder is read again, the edit is merged with what comes by the rules of 7.1, and the plan is saved anew. The next sync sends the result. A file that the other side deleted and someone edits meanwhile stays, and so does a new one. An edit of a task goes with it when the task gets another id or name in that very sync, and with a new id so do the files that someone added for it under the old one, also after a stop, and the mentions of it; where a text names the id for the other task too, the sync says the line. A file that someone deletes, moves or archives meanwhile stays deleted or moved, unless what came for it has something that wasn't in the folder yet. After a stop, or beside a locked file, one can be there twice: who deletes the old one of the two keeps the new one, and who deletes one keeps the other when that is about to get another machine's version, or is what was locked, until a sync could change that. An editor that saves the old text over one that has just come in is noticed too, but only until the sync has ended. What it saves later under the old name of a task that was archived or got another id is a task of its own, since nobody knows how old that text is; while another file has its id, each sync gives it a new one. Where nobody can tell which of the two was edited, what came in is kept beside the edit.
4. A file that can't be written stays as it is, with its old name when it was to get another one, and the plan is made again without it. The next sync tries again.
5. When all is there, the index is what the server has, and `arriving` goes.

**Copies of what a sync takes away.** Before a sync replaces or deletes a file of the folder, it puts a copy of it in `.manatomic/kept/<time>/`, at the path that the file had. `<time>` is when the sync began, in UTC (`2026-12-28T101429Z`, with `-2` and so on for a second one in that second). The copy is whole and on the disk before the file goes, and a file that can't be copied isn't touched. A second copy of one path gets a number as in `a (2).md`, and one whose path is too long there lies right in `<time>/` under a shortened name. A sync removes the copies that were more than 30 days old by the last sync that went through, so that one sync with a wrong clock removes none. When the copies take more than 1 GB, it also removes the oldest until they don't, of one sync the largest first, but none of the last sync that made any. Nothing else reads them, and they are never carried. `cp ".manatomic/kept/<time>/<path>" "<path>"` in the task folder brings a file back, as an edit that the next sync sends; its folder has to be made again when that went with its last file. A task that has another name by now is copied over that file, with its present id in `id` and in the links to its own files. A secret that was in a deleted file is still in the copies of each sync that replaced or deleted the file, on every machine that had it, until they go.

A sync that was stopped in between is finished by whoever comes next, from the plan: the next sync, or the next program that writes in the folder. A program that writes there has to do that first, under the same lock, or it takes an id that the rest of the sync brings, or half of the other side's changes for its own. When it can't, nothing is written (`locked`).

**When the server went back** to an older backup, a sync notices it, takes what both have as new on both sides, and sends again what the server lost. Nothing of this machine is lost by that, but a file that was deleted since the backup comes back, one that was moved is back in its old place, and in the new one too when its text changed as well or when it is an attachment, and a task that got another id is there under both. A text that differs has two versions then (7.2). The later one stays in place, which is mostly this machine's. The other one is `from` the sync server after it was put back to a backup: mostly an older version of the text, but another machine can also have sent it since. When the server has no list of files at all, the project is gone there or its storage is away. The sync then ends and changes nothing, since both sides still have in common what they had.

## 8. Repository semantics

`packages/tasks-core` exposes a `Repository` (`openRepository(fs, { root })`) that is the one engine the CLI, the server and editor hosts use to read and change a data root. It talks to files only through an injected async `FileSystemAdapter` (`readFile`, `writeFile`, `deleteFile`, `exists`, recursive `listFiles`); `MemoryFileSystem` is the in-memory implementation used by tests and browser demos. Loading builds an in-memory index; every mutation is validated against `config.yml` and the index **before** anything is written, re-renders only the touched node (section 2) and returns the new fingerprint (section 7).

- **Id allocation** — the next task id is `<PREFIX>-<max existing n + 1>` and the next decision id is `DEC-<max existing n + 1>`. Gaps are never refilled. A deleted id stays taken until the next load: the allocator remembers the highest number it has seen even after the file is gone. After a load, the id of a deleted last task or decision is free again; the server loads before each task or decision it creates, so there the next one gets it. Not in a folder that is synced with a server (7.3): there tools give out no id that its last sync knew, nor one that nothing has any more since a sync of the last 7 days, or another machine, and an agent that is still at work, would mean the deleted one by it. A number in a filename counts too when its frontmatter has another id. Loading fails with a typed error when `config.yml` is missing or has no `prefix`.
- **Duplicate ids** — when several files under `tasks/` (`tasks/archive/` included) share a task id, or several files under `decisions/` share a decision id, loading keeps one of them. A conflict copy, a file whose name ends in ` (conflict YYYY-MM-DD HHmm …).md` as manatomic notes names one, ` (… conflicted copy YYYY-MM-DD …).md` as Dropbox does, or `.sync-conflict-YYYYMMDD-HHmmss-….md` as Syncthing does, never wins over a file whose name does not, whichever sorts first. Otherwise, when all of them are conflict copies or none is, the first by path wins. Each skipped file is a load warning: a conflict copy skipped for a file that is not one reads `conflict copy of '<kept path>', file skipped`, any other `duplicate id '<id>', file skipped`. Next to a conflict copy, mutations write the kept file, and the copy stays as it is on disk. A **duplicate id** is a problem to solve: the index lists it in `duplicates` with all its files, `duplicate id` warnings carry those paths as `files`, the CLI prints the skipped files on stderr, the web UI shows a banner, and every mutation of that id — edit, evidence, archive, restore, delete — is refused with `duplicate-id` and the file names until each file has its own id (see Renumbering) or the others are deleted. iCloud's `<name> 2.md` is such a duplicate, not a conflict copy, since a title may end like that too. Archiving old Done tasks passes over it.
- **New tasks** — `createTask` writes `tasks/<ID> - <title>.md` (the filename title is the task title with `/ \ : ? * " < > |` stripped), with `type` (default `task`), the first configured status unless one is given, `created` and `updated` set to today, an optional Description, and every `definition_of_done` entry seeded as an unchecked acceptance criterion. It is refused (`duplicate-id`) when a file under `tasks/` got the new id since the load, whatever its title; `createDecision` does the same. `createDecision` writes `decisions/DEC-<n> - <title>.md` with `status` (default `proposed`) and today's `date`.
- **Renumbering** — `renumberTask(path, newId?, { own?, at?, dryRun? })` gives the task at `path` a new id, by default the next free one, and `renumberDecision` does it for a decision. It takes a path since several files may share the id, and works on an archived task too. The new id must be `<PREFIX>-<n>` (`invalid-id`) and free: no file of that kind has it in its frontmatter or filename, and nothing under `docs/` is named after it (`duplicate-id`).
  - **What moves**: the file (same folder, same title in its name), every folder under `docs/` whose whole name is the id, every file under `docs/` whose name starts with it (verification docs, section 10, and `docs/conflicts/<ID> ….md` among them), and the conflict copies of the file. In every markdown file and in `config.yml`, links, embeds and mentions get the new id; headings, aliases and encoding stay, and only the renumbered task's `updated` changes. A task's log gets a `progress` entry by `@manatomic`: `Renumbered from <old> to <new>. Branch names and commits may still say <old>.` Such entries are history, which a later renumber leaves alone. A decision has no log.
  - **What stays, and is returned in `left`** with its path and line: the id in code, on `verify:` and `evidence:` lines, in `external` or `branch`, in a web address, inside another name (`MAN-5-login`, `MAN-5_login`) or the name of a file or folder that keeps it, and in a path that leads to nothing that moves (`feat/MAN-5`, `src/fixtures/MAN-5/x.json`). A list such as `MAN-5/MAN-6` is not a path.
  - **A doubled id**: the file at `path` moves and the others keep the id. Its own text changes, and so do links whose title is this file's and not another's, compared with the filenames first and then the `title` keys. A `docs/` file named after the id goes along when only this task's `related` links it, or when its own `related` or `for` links this task by title. A file in a `<ID>/` folder goes along when only this task's text or such docs name it; the folder's other files stay, since any of the tasks may have put them there. `own` names further files and folders that the caller knows belong to it. What could mean either is left, and returned in `left`, with `line: null` for a file or a whole folder.
  - **Stopped halfway**: the file is written under its new id first, then the other texts, then folders and docs move, and the old file is deleted last. Running it again finds the file it wrote, takes the same id and does what is left. When only one of the two files changed in between, it is refused (`stale`) and nothing is written: bring what changed into the new file, copy that over the old one with the old id set again, and run it once more. The two then say the same, apart from the id, and the rest is done. A decision has no log that tells a stopped renumber from two decisions with one title in one folder: with the same text it is taken for a stopped one, with another text it is refused (`stale`), and another new id tells them apart.
- **New docs** — `createDoc({ title, dir?, type?, body? })` writes `docs/<dir>/<title>.md` (filename title sanitized like task filenames) with frontmatter `title`, `type` (only when given) and `created` set to today, followed by the optional markdown body. The new doc is registered in the index before the rebuild, so wikilinks to it resolve immediately. It is rejected when the key is already taken or the file exists (`duplicate-id`), when the title has no usable filename characters or when `dir` contains a `..` segment (`invalid-path`).
- **Recording evidence** — `setAcceptanceEvidence(id, n, evidence, { checked? })` writes the `evidence:` sub-bullet of criterion `n` (1-based), checking the box in the same write when `checked` is given, so evidence and checkbox never disagree on disk. A verify run is one write per criterion: interrupt it (or delete the task mid-run, which makes the next write throw `unknown-id`) and the evidence already written stays. Each write compares the criterion with the one the run started from: when its text or command changed meanwhile, or it is gone, nothing is written and it is reported as `skipped`, since the outcome is not about it.
- **Adding acceptance criteria** — `addAcceptanceCriterion(id, text, verify?)` appends one unchecked criterion after the existing ones (creating the `## Acceptance criteria` section when missing), with a `verify:` sub-bullet only when a command is given — so a criterion added without one is `manual` (section 3.3).
- **Editing acceptance criteria** — `editAcceptanceCriterion(id, n, { text?, steps?, verify? })` rewords criterion `n`, replaces its steps, or sets (`verify: "<cmd>"`) or removes (`verify: null`) its command; `moveAcceptanceCriterion(id, from, to)` moves it to position `to`; `removeAcceptanceCriterion(id, n)` drops it. Rewording, steps and moves keep the checkbox and evidence; a changed or removed command clears that criterion's `evidence:` and unticks it (section 3.3). `recordManualEvidence(id, n, by, at)` writes the `manual check` evidence of a manual criterion and ticks it, refusing a criterion with a command (`ac-has-verify`).
- **Doc identity** — a doc has no id; it is identified by its path relative to `docs/` without the `.md` extension (`brainstorms/2026-08-20-login-ux`). A wikilink without a leading id is resolved against docs, with any `#heading` part left out: first by exact key, then by basename when exactly one doc has that basename. An ambiguous basename or a missing target is an index warning, not an error, and yields no back-link.
- **Referenced-by** — every task, doc and decision carries `referencedBy: { from: { kind, id }, field }[]`, derived from task `epic`, `parent` and `related` links and decision `supersedes` and `related` links. Subtasks whose `parent` resolves appear in the parent's `children`; tasks with `type: epic` are listed as `epics`. Links are re-derived from the in-memory models after every mutation, without re-reading files.
- **Validation** — `status` must be a configured status; `type` must be in `issue_types`; `sprint` / `milestone` must be configured ids; `deadline` must be a real date-only `YYYY-MM-DD` (`2026-02-31` is refused with `invalid-deadline`); `external` must be a well-formed `<tracker>:<key>` (3.1; `APP-1423` is refused with `invalid-external`), and two tasks may name the same ticket; `epic` must link to an existing epic, `parent` to an existing task (never itself), `related` entries must resolve; custom fields are checked against `custom_fields` (unknown key, type and `select` options, and a links field takes only a list of wikilinks, resolving or not; `required` fields must be present on create). A rejected mutation throws a `RepositoryError` (`code`, optional `field` / `id`) and leaves file bytes and index untouched. Task mutations set `updated` to today; decision mutations never touch `date`.
- **Archive and restore** — `archiveTask(id, by, at)` moves a task to `tasks/archive/` (keeping its sub-path under `tasks/`) and stamps `archived_at` and `archived_by`; `restoreTask(id)` moves it back under `tasks/` and removes both keys; `archiveDoneBefore(days, by, at)` archives every live task whose status category is `done` and whose `updated` (else `created`) date is more than `days` days old, returning their ids. Both refuse a target path that already exists; archive refuses an archived task (`archived`) and restore a live one (`not-archived`). Every other task mutation refuses an archived task (`archived`) until it is restored. The id is never reused, links keep resolving, and an archived task still counts in its epic's progress.
- **Kept versions** — `resolveKept(key, "current" | "other", { by, at })` settles the kept version in the doc `key` (7.2): `other` puts its text in the place of the current one, which clears the approval of a plan, and `current` changes no text. In a task the choice is logged as a `decision` entry by `@manatomic` that names the person, so it never counts as the answer to an agent's question. The doc is then deleted. When the task, decision or doc is gone, or `for_file` says that the id is another file's now, `other` is refused (`unknown-id`) and `current` only deletes the doc. A kept version of an archived task waits until the task is restored (`archived`). Until it is settled, the entry of the task, decision or doc carries it in `kept`, beside the text it would replace, and the entry of the doc that holds it says in `keptFor` what it belongs to and whether that is `gone`.
- **Delete** — `deleteTask` / `deleteDecision` / `deleteDoc` remove the file through the adapter, archived or not. Links that pointed at the deleted entry become index warnings.
- **Editing `config.yml`** — `setConfig(patch)` rewrites the managed sections (`statuses`, `issueTypes`, `customFields`, `definitionOfDone`, `verify`, `features`, `archive`, `sprints`, `boards`, `avatar`, `shared`) in place, merging into whatever is on disk at write time (section 6); `avatar` merges per part — a string sets `text`, `color` or `image`, `null` removes it, an absent part is left alone — and `avatar: null` removes the whole key; `prefix` is not patchable, since changing it would leave existing ids on the old prefix and restart numbering. The patch is validated first (non-empty unique status names with a known category, unique non-empty issue types, unique custom-field names with a known type and a `select` carrying at least one option, positive `verify` numbers, boards with non-empty unique ids, a name and different fields on their two axes, avatar parts that follow section 6), and then checked against the index: a status, issue type or custom-field name the patch drops — a rename counts as a drop — that tasks still carry is refused with `config-in-use` naming the affected task ids in id order. A name already absent from the current config was not removed by this edit, so a pre-existing orphan never blocks a save. Nothing is written unless the result reparses cleanly; a successful save replaces the loaded config and rebuilds the index, so the next mutation is validated against the new one.
- **Attachments and walks** — loading also lists the non-markdown files under `docs/` (section 9), with their sizes when the adapter can tell (an optional `size(path)` on `FileSystemAdapter`), and every task entry carries its `attachments` and its `walks`: criterion number to the walk parsed from the task's verification docs (section 10). Both are re-derived after every mutation, like referenced-by links.
- **Manual answers** — `recordManualAnswer(id, n, { answer, what?, by, at })` records a person's Passed, Failed or Not run yet for manual criterion `n` in one write of the task: Passed writes the `manual check` evidence and ticks the box (as `recordManualEvidence`), Failed unticks it and writes the `manual check: <what>` fail evidence (section 3.3), Not run yet unticks it and drops the evidence, and every answer appends a `progress` entry `Manual AC <n>: passed | failed — <what> | not run yet`, followed by ` (clip: <path>)` when the walk has a clip. When the criterion has a walk, the answer is then written to its verification doc's `- Answer:` line (section 10). A criterion with a `verify:` command is refused (`ac-has-verify`).
- **Issue types** — for now the model only knows the five built-in `type` values (`task | bug | spike | epic | subtask`); an `issue_types` entry outside that list is accepted in `config.yml` but rejected on tasks until the model grows custom issue types (tracked as a follow-up).

## 9. Attachments

A task's **attachments** are the files that go with it but are not markdown: the clip of a walked manual criterion, a screenshot, a log, an export. They live in a folder named after the task's id, anywhere under `docs/`:

```text
manatomic/docs/verifications/MAN-12/ac-2.mp4     # criterion 2's clip
manatomic/docs/verifications/MAN-12/ac-2-before.png  # criterion 2's too
manatomic/docs/verifications/MAN-12/ac-2-login.yaml  # the Maestro flow that made them
manatomic/docs/verifications/MAN-12 verification.md  # a doc (section 10), not an attachment
manatomic/docs/research/MAN-12/crash.log         # the task's, no criterion
```

- **Owner**: every file in a folder whose whole name is an existing task's id (archived tasks included), anywhere under `docs/`, belongs to that task, files in sub-folders of it included. A folder named after an id no task has holds no attachments.
- **Nearest folder wins**: when `<ID>` folders nest, the file belongs to the deepest one — `docs/MAN-3/MAN-12/flow.png` is MAN-12's.
- **Not attachments**: markdown files (`.md`), which are docs (section 4), and any file or folder whose name starts with `.`.
- **Criterion**: a file named `ac-<n>.<ext>` or `ac-<n>-<slug>.<ext>` belongs to criterion `<n>` of its task (1-based, numbered as in section 3.3), so a criterion can have several; any other name belongs to the task as a whole. Writers make the slug of `[a-z0-9]` words joined by `-`; readers accept any text without a `/`. A file keeps its number when criteria are moved or removed: nothing renames it, so it then belongs to the criterion that has that number now.
- **Type**: the MIME type comes from the extension alone, case-insensitively — `mp4` `video/mp4`, `mov` `video/quicktime`, `webm` `video/webm`, `m4v` `video/x-m4v`, `mp3` `audio/mpeg`, `m4a` `audio/mp4`, `wav` `audio/wav`, `png` `image/png`, `jpg`/`jpeg` `image/jpeg`, `gif` `image/gif`, `webp` `image/webp`, `svg` `image/svg+xml`, `pdf` `application/pdf`, `txt`/`log` `text/plain`, `json` `application/json`, `csv` `text/csv`, `yaml`/`yml` `application/yaml`, `html` `text/html`, `zip` `application/zip`; anything else is `application/octet-stream`.
- **Readers** list a task's attachments sorted by path, each with its path relative to the data root, its type, its size in bytes (`null` when the host cannot tell) and its criterion (`null` for none). Tools never parse or rewrite an attachment. Only renumbering a task moves one (section 8), and a merge gives the second of two different files with one name another name (7.1); archiving a task leaves its attachments where they are. The web app may add one under `docs/verifications/<ID>/`, never over an existing file, and may delete one when a person confirms it.

## 10. Verification doc

A **verification doc** records how a task's manual criteria were walked — by an agent on a device, or by a person — one section per walked criterion. It is a doc (section 4) with `type: verification`, by convention `docs/verifications/<ID> verification.md`, beside the clips in `docs/verifications/<ID>/`.

- **Link**: the task names the doc in `related` by its doc key — `"[[verifications/MAN-12 verification]]"`. A bare `[[MAN-12 verification]]` resolves to the task itself by its leading id (section 1), so it links no verification doc. A task can link several; for a criterion walked in more than one, the first doc in `related` order wins, and within a doc the first section.
- **Sections**: one `## AC <n> — <criterion>` heading per walked criterion (an en dash or `-` also separate them): `<n>` is the criterion's number (section 3.3), `<criterion>` its text as it was when walked, without the `Manual — ` marker. Text before the first such heading, and any other heading, is free markdown that tools keep as written.
- **Steps**: a numbered list, one step per line, as the criterion's steps (section 3.3). A step may start with its start time in the clip, `[m:ss]` or `[h:mm:ss]`, which makes the steps the clip's chapters. Indented lines under a step are its details.
- **Lines**: after the steps, one bullet each, in this order, each optional:
  - `- Device: <name>` — the device or simulator walked on;
  - `- Date: YYYY-MM-DD HH:MM` — when the walk was recorded;
  - `- Observation: <text>` — what the walker saw, on one line;
  - `- Agent's verdict: looks passed | looks failed: <what> | not walked: <why>` — the agent's reading, which never decides the criterion;
  - `- Answer: Passed | Failed — <what> | Not run yet` — the person's decision;
  - `- Clip: [<file>](<path relative to this doc>)`.
- **Unknowns**: a missing line, a step without a time, or a value that does not parse reads as unknown; it is never an error.
- **The walk's clip**: the Clip link when it resolves to one of the task's attachments (section 9), else the video named exactly `ac-<n>.<ext>`, else the first other video of criterion `<n>` (section 9), else none. A screen recording made in the web app, `ac-<n>-recording.<ext>` or `ac-<n>-recording-<k>.<ext>`, is the clip only when the Clip link names it: a person made it, not the walk.
- **Older wording**: a walk attaches to criterion `<n>` by number. When the heading's criterion text differs from the task's criterion `<n>` — both without the manual marker, whitespace collapsed — readers still attach the walk and say it was recorded on an older wording.
- **Recording an answer**: a writer rewrites only the section's `- Answer:` line, adding it before the `- Clip:` line (else after the section's last line) when it is missing, and leaves every other byte of the doc as it was.

```markdown file=manatomic/docs/verifications/MAN-12 verification.md
---
title: MAN-12 verification
type: verification
related: ["[[MAN-12 - Login form validation]]"]
created: 2026-08-22
---

# MAN-12 verification

## AC 2 — Error copy reviewed by design

1. [0:00] Open the login page on the simulator
2. [0:06] Type `ana@` in the email field
   - the keyboard stays open
3. [0:14] Check that the error under the field reads "Enter a whole email address"

- Device: iPhone 18 Pro (iOS 27.1)
- Date: 2026-08-22 10:24
- Observation: The error appeared under the field while typing and read "Enter a whole email address".
- Agent's verdict: looks passed
- Answer: Not run yet
- Clip: [ac-2.mp4](MAN-12/ac-2.mp4)
```
