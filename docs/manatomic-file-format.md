---
title: manatomic file format
type: spec
status: final
related: ["[[MAN-3 - File format spec + tasks-core model, parser and serializer]]", "[[MAN-15 - Roadmap screen milestone Gantt with epic bars and progress]]"]
created: 2026-08-22
updated: 2026-12-23
---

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
  decisions/<ID> - <title>.md    # decision records
```

- **Ids** are `<PREFIX>-<n>` (`MAN-12`). Tasks, epics, subtasks, bugs and spikes share the task prefix from `config.yml`; decisions use `DEC-<n>`.
- **Filenames** are `<ID> - <title>.md`. Only the leading id is significant for resolution, so renaming the title part never breaks links. A name that ends in ` (conflict YYYY-MM-DD HHmm …).md` marks a conflict copy, the name manatomic notes gives one; when it shares its id with another file, the other file is kept (section 8, Duplicate ids).
- **Archived tasks** live under `tasks/archive/`, keeping any sub-folder they had under `tasks/`. A task is archived exactly when its path is under `tasks/archive/`; it carries `archived_at` and `archived_by` (3.1), keeps its id — ids are never reused — and its links still resolve. Tooling treats it as read-only until it is restored, leaves it out of lists and search unless asked, and still counts it in its epic's progress.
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
  - evidence: <pass|fail> by <who> at <ISO timestamp> (<commit sha>): <short output>
```

- One top-level checkbox item per criterion; items are numbered by position (1-based) in CLI and UI, never in the file.
- `verify:` is optional. A criterion without `verify:` is **manual**.
- `evidence:` is written by `manatomic tasks task verify` and the server's verify endpoint (which the web UI calls) — never by hand or by Obsidian. `(<sha>)` and `: <output>` are optional. Output is a single line; long output is truncated by the writer.
- **Manual evidence**: a person's check of a manual criterion is recorded as `- evidence: pass by <who> at <ISO timestamp>: manual check` — written by `task verify --ac <n> --manual --by <who>` or a Passed answer in the web UI, which tick the box in the same write. It runs nothing, so it works with `verify.enabled` off; a criterion that has a `verify:` command is refused. A plain checkbox click still ticks without evidence. The derived state stays `manual`, and readers recognise the `manual check` output to show who checked it and when. A person's **failed** check is recorded as `- evidence: fail by <who> at <ISO timestamp>: manual check: <what>` — written by `task verify --ac <n> --manual --failed <what> --by <who>` or a Failed answer (`recordManualAnswer`, section 8), which untick the box in the same write. `<what>` is what went wrong, collapsed to one line and kept whole; `: <what>` is left out when there is none. The line stays on the criterion until the next answer: a pass replaces it, Not run yet drops it, and so does ticking the box through the tools, or unticking one that was ticked in an editor. The derived state is still `manual` (rule 1 below). A ticked box wins over a fail line, so readers show the failure only while the box is unticked.
- **Writer rules** (`verify.*` in section 6): the command runs with `sh -c` in the parent directory of the data root by default, and a caller may name another directory (the CLI's `task verify --cwd <dir>`, for a data root that lives outside the repo); output is combined stdout and stderr collapsed to one line and truncated to `max_output` characters keeping the tail (an elided line starts with `…`); a command that outlives `timeout_seconds` is killed and recorded as `fail` with an output starting `timed out after <n>s` — the kill signals the `sh` process, so a still-running grandchild may linger; `(<sha>)` is `git rev-parse --short HEAD` in that directory, omitted outside a git repo; a criterion without `verify:` is manual, its command is never run, and only a person's check, passed or failed (Manual evidence above), writes its evidence.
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

- `prefix` (required) — task id prefix.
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

Unknown top-level keys are preserved and exposed as `custom`.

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

Three writers touch the same files: the human's editor/Obsidian, agents via the CLI, and the UI via the server. v1 does **not** merge.

1. Every read returns the parsed model **and** a `fingerprint` (`fingerprint(text)`, FNV-1a over the exact bytes) of the text it was parsed from.
2. A writer passes the fingerprint it read back with the write (`If-Match` semantics). The server re-reads the file, compares fingerprints, writes the new content regardless (**last write wins**), and reports `conflict: true` when the fingerprints differed. The CLI prints a warning; the UI shows a conflict banner with a "reload" action.

   Over HTTP the tasks server realises this literally: the client sends the fingerprint it read in the **`If-Match` request header** (the bare fingerprint, not ETag-quoted), and every mutation answers `{ entry, fingerprint, conflict }` — **`conflict`** being that flag. Create and delete endpoints have nothing to match against and ignore the header. The endpoint list is in the README's Server section.

   The CLI realises it with the **`--if-match <fingerprint>`** option on its task-mutating commands (`task edit`, `task verify`): pass the fingerprint a `task view` (or a previous mutation) printed, and the CLI compares it against the file it loads for this invocation, writes regardless, and on a mismatch prints a conflict warning to stderr in plain mode; with `--json` the mutation payload carries the same **`conflict`** flag instead. Without `--if-match` there is nothing to match against — no warning, `conflict: false` — and create commands take no fingerprint, exactly like the server's create endpoints.
3. The file watcher re-parses on change and pushes the new model; an open UI page that has unsaved field edits shows the same banner instead of silently reloading.
4. Because tools re-render only the node they change and preserve everything else byte-for-byte, two non-overlapping edits that race lose at most the later one's view of the earlier one — never unrelated content.

Proper three-way merge is out of scope for v1 (tracked as a spike).

## 8. Repository semantics

`packages/tasks-core` exposes a `Repository` (`openRepository(fs, { root })`) that is the one engine the CLI, the server and editor hosts use to read and change a data root. It talks to files only through an injected async `FileSystemAdapter` (`readFile`, `writeFile`, `deleteFile`, `exists`, recursive `listFiles`); `MemoryFileSystem` is the in-memory implementation used by tests and browser demos. Loading builds an in-memory index; every mutation is validated against `config.yml` and the index **before** anything is written, re-renders only the touched node (section 2) and returns the new fingerprint (section 7).

- **Id allocation** — the next task id is `<PREFIX>-<max existing n + 1>` and the next decision id is `DEC-<max existing n + 1>`. Gaps are never refilled and a deleted id is never reused within a session: the allocator remembers the highest number it has seen even after the file is gone. Loading fails with a typed error when `config.yml` is missing or has no `prefix`.
- **Duplicate ids** — when several files under `tasks/` (`tasks/archive/` included) share a task id, or several files under `decisions/` share a decision id, loading keeps one of them. A conflict copy, a file whose name ends in ` (conflict YYYY-MM-DD HHmm …).md` as manatomic notes names one, never wins over a file whose name does not, whichever sorts first. Otherwise, when all of them are conflict copies or none is, the first by path wins. Each skipped file is a load warning: a conflict copy skipped for a file that is not one reads `conflict copy of '<kept path>', file skipped`, any other `duplicate id '<id>', file skipped`. Mutations write the kept file; the skipped files stay as they are on disk.
- **New tasks** — `createTask` writes `tasks/<ID> - <title>.md` (the filename title is the task title with `/ \ : ? * " < > |` stripped), with `type` (default `task`), the first configured status unless one is given, `created` and `updated` set to today, an optional Description, and every `definition_of_done` entry seeded as an unchecked acceptance criterion. `createDecision` writes `decisions/DEC-<n> - <title>.md` with `status` (default `proposed`) and today's `date`.
- **New docs** — `createDoc({ title, dir?, type?, body? })` writes `docs/<dir>/<title>.md` (filename title sanitized like task filenames) with frontmatter `title`, `type` (only when given) and `created` set to today, followed by the optional markdown body. The new doc is registered in the index before the rebuild, so wikilinks to it resolve immediately. It is rejected when the key is already taken or the file exists (`duplicate-id`), when the title has no usable filename characters or when `dir` contains a `..` segment (`invalid-path`).
- **Recording evidence** — `setAcceptanceEvidence(id, n, evidence, { checked? })` writes the `evidence:` sub-bullet of criterion `n` (1-based), checking the box in the same write when `checked` is given, so evidence and checkbox never disagree on disk. A verify run is one write per criterion: interrupt it (or delete the task, or drop a criterion from disk mid-run, which makes the next write throw `unknown-id` / `ac-out-of-range`) and the evidence already written stays.
- **Adding acceptance criteria** — `addAcceptanceCriterion(id, text, verify?)` appends one unchecked criterion after the existing ones (creating the `## Acceptance criteria` section when missing), with a `verify:` sub-bullet only when a command is given — so a criterion added without one is `manual` (section 3.3).
- **Editing acceptance criteria** — `editAcceptanceCriterion(id, n, { text?, steps?, verify? })` rewords criterion `n`, replaces its steps, or sets (`verify: "<cmd>"`) or removes (`verify: null`) its command; `moveAcceptanceCriterion(id, from, to)` moves it to position `to`; `removeAcceptanceCriterion(id, n)` drops it. Rewording, steps and moves keep the checkbox and evidence; a changed or removed command clears that criterion's `evidence:` and unticks it (section 3.3). `recordManualEvidence(id, n, by, at)` writes the `manual check` evidence of a manual criterion and ticks it, refusing a criterion with a command (`ac-has-verify`).
- **Doc identity** — a doc has no id; it is identified by its path relative to `docs/` without the `.md` extension (`brainstorms/2026-08-20-login-ux`). A wikilink without a leading id is resolved against docs, with any `#heading` part left out: first by exact key, then by basename when exactly one doc has that basename. An ambiguous basename or a missing target is an index warning, not an error, and yields no back-link.
- **Referenced-by** — every task, doc and decision carries `referencedBy: { from: { kind, id }, field }[]`, derived from task `epic`, `parent` and `related` links and decision `supersedes` and `related` links. Subtasks whose `parent` resolves appear in the parent's `children`; tasks with `type: epic` are listed as `epics`. Links are re-derived from the in-memory models after every mutation, without re-reading files.
- **Validation** — `status` must be a configured status; `type` must be in `issue_types`; `sprint` / `milestone` must be configured ids; `deadline` must be a real date-only `YYYY-MM-DD` (`2026-02-31` is refused with `invalid-deadline`); `external` must be a well-formed `<tracker>:<key>` (3.1; `APP-1423` is refused with `invalid-external`), and two tasks may name the same ticket; `epic` must link to an existing epic, `parent` to an existing task (never itself), `related` entries must resolve; custom fields are checked against `custom_fields` (unknown key, type and `select` options, and a links field takes only a list of wikilinks, resolving or not; `required` fields must be present on create). A rejected mutation throws a `RepositoryError` (`code`, optional `field` / `id`) and leaves file bytes and index untouched. Task mutations set `updated` to today; decision mutations never touch `date`.
- **Archive and restore** — `archiveTask(id, by, at)` moves a task to `tasks/archive/` (keeping its sub-path under `tasks/`) and stamps `archived_at` and `archived_by`; `restoreTask(id)` moves it back under `tasks/` and removes both keys; `archiveDoneBefore(days, by, at)` archives every live task whose status category is `done` and whose `updated` (else `created`) date is more than `days` days old, returning their ids. Both refuse a target path that already exists; archive refuses an archived task (`archived`) and restore a live one (`not-archived`). Every other task mutation refuses an archived task (`archived`) until it is restored. The id is never reused, links keep resolving, and an archived task still counts in its epic's progress.
- **Delete** — `deleteTask` / `deleteDecision` remove the file through the adapter, archived or not. Links that pointed at the deleted entry become index warnings.
- **Editing `config.yml`** — `setConfig(patch)` rewrites the managed sections (`statuses`, `issueTypes`, `customFields`, `definitionOfDone`, `verify`, `features`, `archive`, `sprints`, `boards`, `avatar`) in place, merging into whatever is on disk at write time (section 6); `avatar` merges per part — a string sets `text`, `color` or `image`, `null` removes it, an absent part is left alone — and `avatar: null` removes the whole key; `prefix` is not patchable, since changing it would leave existing ids on the old prefix and restart numbering. The patch is validated first (non-empty unique status names with a known category, unique non-empty issue types, unique custom-field names with a known type and a `select` carrying at least one option, positive `verify` numbers, boards with non-empty unique ids, a name and different fields on their two axes, avatar parts that follow section 6), and then checked against the index: a status, issue type or custom-field name the patch drops — a rename counts as a drop — that tasks still carry is refused with `config-in-use` naming the affected task ids in id order. A name already absent from the current config was not removed by this edit, so a pre-existing orphan never blocks a save. Nothing is written unless the result reparses cleanly; a successful save replaces the loaded config and rebuilds the index, so the next mutation is validated against the new one.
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
- **Readers** list a task's attachments sorted by path, each with its path relative to the data root, its type, its size in bytes (`null` when the host cannot tell) and its criterion (`null` for none). Tools never parse, rewrite or move an attachment, and archiving a task leaves its attachments where they are. The web app may add one under `docs/verifications/<ID>/`, never over an existing file, and may delete one when a person confirms it.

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
