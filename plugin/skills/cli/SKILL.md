---
name: cli
description: Reference for the manatomic tasks CLI (md-tasks) — the markdown task system where tasks, docs and decisions live as files in a data root. Use whenever working in a repo with a manatomic data root (a manatomic/ directory holding config.yml, tasks/, docs/, decisions/), or when the user mentions manatomic, md-tasks, or asks to create, edit, list or verify tasks, docs or decision records managed by it.
---

# manatomic tasks CLI reference

The `manatomic tasks` CLI manages tasks, docs and decision records as markdown files in a data root (default `./manatomic`) committed with the code. Every command is non-interactive: output on stdout, one-line failures on stderr, exit codes a script can branch on (`0` success, `1` failure, `2` usage error, `3` still waiting: `task wait`'s `--timeout` passed — only `task wait` returns it). Nothing is written to stdout when a command fails.

```
manatomic tasks <command> [arguments] [options]
```

Global options, accepted by every command:

| option | meaning |
|---|---|
| `--root <dir>` | data root, relative to the current directory; absolute paths used unchanged (default `./manatomic`) |
| `--plain` | plain text output — the default, never colored |
| `--json` | JSON output on stdout, `{"error":{"code","message","field?","id?"}}` on stderr |
| `--help` | usage for the tool or for one command |

## The rule split: tasks via CLI, doc bodies as files

- **Tasks and decisions are CLI-only. Never hand-edit their files.** Every mutation goes through the CLI, which validates against `config.yml`, re-renders only what it changes, maintains `updated`, and prints the new fingerprint. Hand edits race other writers and skip validation.
- **Doc bodies are legitimately edited as files.** `doc create` only scaffolds frontmatter (`title`, `created`, optional `type`); the body is written and revised by editing the file directly — there is no `doc update` command, by design.

## Reading

| action | command |
|---|---|
| List tasks | `manatomic tasks task list` — one line per task: `ID  status  type  title` |
| Filter tasks | `task list --status "To Do" --type bug --epic MAN-2 --sprint S1 --milestone M1 --assignee @claude --label web` (AND-combined; `--epic` matches direct members only — tasks whose `epic:` is set to it; `task view <epic>` shows the full tree). Archived tasks are left out: `--archived` lists only them, `--include-archived` adds them |
| View a task | `manatomic tasks task view MAN-1` — fields, a `## Subtasks (<done>/<total> done)` tree of everything under the task (an epic's members, any task's `parent:`-linked subtasks, recursively, indented two spaces per level; omitted when empty), numbered AC — a criterion's steps, the lines under it in the file, print indented under its text — and the decision log; `--json` exposes each criterion's steps as `steps: string[]` (common leading indentation removed, relative indentation and numbering kept, `[]` when there are none) and adds `subtasks: [{ id, title, type, status, subtasks }]` (`[]` when empty). A walked criterion (one with a section in the task's verification doc) prints `clip: <path>` under its steps (`clip: none` when the walk has no clip, `(walked on an older wording)` when the criterion was reworded since), and a `## Attachments (<n>)` block lists the task's attachments — path, MIME type, size, `AC <n>` — after the criteria; `--json` adds `attachments: [{ path, type, size, ac }]` and, per criterion, `walk` (`{ doc, n, criterion, chapters: [{ step, time }], device, date, observation, verdict, answer, clip }` or `null`) and `walkTextMatches` |
| List / view docs | `manatomic tasks doc list`, `doc view <key>` (key = path under `docs/` without `.md`, e.g. `brainstorms/2026-08-20-login-ux`) |
| List / view decisions | `manatomic tasks decision list`, `decision view DEC-1` |
| Search everything | `manatomic tasks search "term"` — case-insensitive substring over ids, titles and body text of tasks, docs and decisions; prints a `tasks:` / `docs:` / `decisions:` header per non-empty kind with the same rows as the list commands; archived tasks only with `--include-archived` |
| Project config | `manatomic tasks config show` |
| Project avatar | `manatomic tasks config avatar [text] [--color <hex>] [--image <path>]` / `config avatar --clear` — see below |
| Structured output | append `--json` to any of the above |

**Start sessions with `config show`**: it reveals the configured statuses (with their `todo`/`in_progress`/`done` categories — the first status is the default for new tasks), issue types, sprints, milestones, boards, custom fields, the `definition_of_done` checklist seeded into new tasks' AC, the `verify` settings, the `features:` switches, `archive: after_days`, and the project's `avatar` when one is set.

**Feature switches** — `features:` in `config.yml`: `sprints`, `epics`, `roadmap`, `archive`, `docs`, `agents`, `plan_approval`, and the task detail sections `acceptance_criteria`, `plan`, `decision_log` and `summary`, and `task_tabs` (tabs on the task page; off shows every section on one page), each a boolean defaulting to `true` (the Obsidian plugin defaults the four task detail sections to `false` when the file does not set them) — say what the project uses. They only shape the web app (a switched-off feature's screen, nav item, fields, filters and keys are hidden), except that `task wait --plan-approved` reads `plan` and `plan_approval`; **no CLI command is refused because a feature is off**, and a task's sections stay in its file either way. With `plan_approval: false` or `plan: false` an unapproved plan does not wait on anyone. A non-boolean value is a config error naming the key (the default stays); unknown keys are kept and ignored:

```yaml
features:
  sprints: false
  plan_approval: false
archive:
  after_days: 30   # task archive --stale and the web's Archive now use it
```

**Project avatar** — how the project shows in the hub's rail and Projects page, stored under `avatar:` in `config.yml`: `config avatar [text] [--color <hex>] [--image <path>]` sets only the parts given (text 1–4 characters, an emoji counts as one; color `#rgb`/`#rrggbb`; image an existing png/jpg/gif/webp/svg file inside the repo folder — the data root's parent — resolved from the cwd and stored relative to the repo folder). An empty value (`--color ""`) removes that part, `--clear` the whole avatar; it prints the resulting `avatar:` block (`avatar: none` when cleared; `--json`: `{"avatar": {...} | null}`). A bad part or an image outside the repo exits 1 (`config-invalid`), nothing written; no part at all, or `--clear` with a part, exits 2. Pointing the avatar elsewhere deletes an image uploaded from the web UI's Settings (`<data root>/avatar-<hash>.<ext>`), never another file. A running hub shows the change without a restart.

## Creating

| action | command |
|---|---|
| Scaffold a data root | `manatomic tasks init --prefix MAN` (creates `config.yml`, `tasks/`, `docs/`, `decisions/`; refuses a folder that already has a `config.yml`; also records the new root in the hub registry when `hub.yml` already exists — never creates it, and a registry failure only warns on stderr) |
| Create a task | `manatomic tasks task create "Title" --description "why + scope" --labels a,b --set priority=high` — prints the new id |
| Create a doc | `manatomic tasks doc create "Title" --dir brainstorms --type brainstorm` — prints the key; write the body by editing the file |
| Create a decision | `manatomic tasks decision create "Statement" --status accepted --deciders @najdan` — prints the next `DEC-<n>` |

`task create` also takes `--type`, `--status`, `--epic <id>`, `--parent <id>`, `--sprint <id>`, `--milestone <id>`, `--assignee <handle>`, and `--set <key=value>` (repeatable, same syntax as `task edit`). New tasks get every `definition_of_done` entry from `config.yml` seeded as an unchecked acceptance criterion.

Acceptance criteria at create time: `--ac "criterion"` is repeatable and appends unchecked criteria in flag order, after the seeded `definition_of_done`. Each `--ac-verify "cmd"` attaches to the nearest preceding `--ac` (at most one per criterion; omit it for a manual criterion): `task create "Signup" --ac "Form renders" --ac-verify "bun test signup" --ac "Reviewed by design"`.

A manual criterion with steps is **one `--ac` value with real newlines inside the quotes** (no `\n` escapes): the first line is the criterion, then each step on its own line numbered `1.`, `2.`, …, a detail as a `-` bullet under its step. The CLI indents the steps two spaces under the checkbox line, keeping their relative indentation, whether or not you indented them:

```sh
manatomic tasks task create "Checkout" --ac "Manual — walk the happy path
1. Open the cart with one item
2. Pay with the test card
   - the confirmation page names the order"
```

lands in the task file as

```md
- [ ] Manual — walk the happy path
  1. Open the cart with one item
  2. Pay with the test card
     - the confirmation page names the order
```

`task view` prints the steps under the criterion and `--json` lists them as `steps`, so whoever walks the criterion sees them.

## Editing tasks

All through `manatomic tasks task edit <id>`; a successful mutation prints `<id>  <fingerprint>`.

| action | command |
|---|---|
| Status / assignee / any frontmatter key | `task edit MAN-1 --set "status=In Progress" --set assignee=@claude` |
| Remove a frontmatter key | `--set key=` (empty value) |
| Add acceptance criteria | `--ac-add "Outcome-focused criterion" --ac-verify "bun test login"` (repeatable pairs, appended in flag order; each `--ac-verify` attaches to the nearest preceding `--ac-add` — omit it for a manual criterion; a multi-line value writes the criterion with its steps indented under it, exactly as `task create --ac` does) |
| Check / uncheck AC n (1-based) | `--check-ac 1 --uncheck-ac 2` (repeatable) |
| Remove AC n (1-based) | `--remove-ac 2` (repeatable; the rest renumber by position — re-`view` before citing numbers again) |
| Reword AC n | `--edit-ac 2="New wording"` (repeatable; extra lines in the value become its steps, a one-line value keeps the steps it had; keeps the checkbox and evidence) |
| Set / remove AC n's verify command | `--set-ac-verify 2="bun test login"` / `--set-ac-verify 2=` (repeatable; either clears that criterion's evidence and unticks it) |
| Move AC n | `--move-ac 3:1` (to position 1; once per call, not with `--remove-ac`; keeps checkbox and evidence) |
| Append a decision-log entry | `--log decision --author @claude --message "text"` (`--log plan\|decision\|progress`) |
| Replace the Summary | `--summary "PR-ready completion summary"` |
| Append to the Summary | `--append-summary "paragraph"` (repeatable — each use appends one paragraph, without resending the existing text; creates the section if missing; combined with `--summary` in one call, the replace applies first) |
| Replace Description / Implementation plan | `--description <file>` / `--plan <file>`, or `-` for stdin (stdin usable once per call) |
| Guard against concurrent writers | `--if-match <fingerprint>` — the fingerprint from your read; a mismatch warns but the write still wins (see Fingerprints and write conflicts) |

Numbers in `--edit-ac`, `--set-ac-verify`, `--move-ac`, `--check-ac` and `--remove-ac` all refer to the numbering **before** the call.

`--set` semantics: `labels` and `related` split on commas; `epic`, `parent` and each `related` entry accept a bare id and are stored as wikilinks (`--set related=MAN-5,DEC-1`); custom fields are coerced to their configured `number`/`boolean` type, and a links field (`type: links`, e.g. people) splits on commas and stores each name as a wikilink that need not resolve (`--set "people=Vincent,Team PSS"`). `deadline` is the day a task is due, a date-only `YYYY-MM-DD` (`--set deadline=2026-11-02`): an impossible date such as `2026-02-31` is refused (`invalid-deadline`), `--set deadline=` removes it, and `task view` and `--json` show it (`deadline: null` when unset). `external` names the Jira or Azure ticket the task stands for, as `<tracker>:<key>` (`--set external=jira:APP-1423`, `--set external=azure:20417`; another lowercase tracker word is kept with any key without spaces): a malformed value such as `APP-1423` is refused (`invalid-external`), `--set external=` removes it, and `task view` and `--json` show it (`external: null` when unset). The task keeps its own id, and the command asks no tracker; in a project linked to a board of that tracker the hub then reads the ticket and its new comments (see Board links). Statuses, types, sprints, milestones and custom fields are validated against `config.yml` — a rejected value is refused without being written. But flags in one call apply **in order, each writing immediately**: when a later flag is rejected (exit 1), earlier flags from the same call are already on disk. After a failed multi-flag edit, `task view` to see what landed.

Multi-line content: `--description` and `--plan` take a **file path or stdin**, not inline text (only `task create --description` is inline). Write the markdown to a temp file, or pipe it: `manatomic tasks task edit MAN-1 --plan -` with the plan on stdin.

## Archiving tasks

`manatomic tasks task archive MAN-4 MAN-5 --by @claude` moves tasks to `tasks/archive/` (keeping any sub-folder) and stamps `archived_at` and `archived_by`; `task restore MAN-4` moves one back and drops both. Bulk: `task archive --done-before <days> --by <handle>` archives every Done task last updated more than `<days>` days ago, and `task archive --stale --by <handle>` does the same with `archive.after_days` (default 30) — give exactly one of ids, `--done-before` or `--stale`. Archive prints one archived id per line (`--json`: `{"archived": [...]}`); restore prints `<id>  <fingerprint>`.

An archived task keeps its id (ids are never reused) and its links still resolve; it still counts in its epic's progress. It is **read-only**: `task view` shows it (`archived: { at, by }` in `--json`), but `task edit` and `task verify` refuse it (`archived`) with a pointer to `task restore`. Archive refuses an archived task, restore a live one (`not-archived`), and both refuse a target path that exists. Nothing archives in the background — only these commands and the web UI's explicit actions. To delete a task for good, the web UI's Archive screen has Delete permanently; git history keeps it.

## Local web UI

`manatomic tasks serve [--port <n>] [--host <addr>]` serves the data root over HTTP and WebSocket until interrupted — a browser UI plus JSON API for humans reviewing what agents did (default `http://127.0.0.1:4400`; `--port 0` picks a free port). Agents normally don't need it; prefer the CLI.

`manatomic tasks hub [--port <n>]` serves every project in the hub registry from one process, always on 127.0.0.1 (default `http://127.0.0.1:4500`): each project's API under `/p/<id>/api/…` (same answers as `serve`'s `/api/…`), its change events at `/p/<id>/ws`, and `GET /api/hub/projects` (each row carries the project's config.yml `avatar` when set) / `POST /api/hub/projects {path, name?}` to list or register projects, `PATCH /api/hub/projects/:id {name?, path?}` to rename one or point it at another data root, and `DELETE /api/hub/projects/:id` to unregister it (its files stay); and the agent sessions its hooks report (see Agent hooks): `POST /api/hub/hooks` takes one Claude Code or Copilot hook (`204`), `GET /api/hub/agents/sessions` lists the live sessions newest first (`{ id, agent, app, state, taskId, phase, … }`, state `idle`/`working`/`permission`/`finished`), `GET /api/hub/agents/hooks` gives `{ claude, copilot, opencode, codex, pi }`, the last hook accepted from each (for `opencode`, its last OpenCode event; or `null` — `codex` and `pi` have no hooks, so they stay `null`), `GET /api/hub/agents/opencode` gives `{ enabled, state, url, version, since, lastEventAt, message }` — the hub follows the local OpenCode service through `$XDG_STATE_HOME/opencode/service.json` (loopback URLs only) with no hooks, switched by settings.json's `opencode` (default `true`) — and the hub's own `/ws` pushes `{ type: "session", action: "updated" | "removed", id }` and `{ type: "opencode" }` on each change of that link's state. The web UI's Settings → Avatar sets the avatar's text and color (`PUT /api/config {avatar}`) and uploads or removes its image (`PUT` / `DELETE /api/avatar`, png/jpeg/gif/webp/svg up to 512 KiB; `GET /api/avatar` serves it). It creates an empty `hub.yml` if there is none, writes `hub.json` (`{ port, pid }`) beside it while it runs, applies `hub add`/`hub remove` without a restart, and lists a missing root as unavailable (`503 project-unavailable` under `/p/<id>/`). A port in use exits 1; a stray word (`hub lst`) exits 2.

**Hub token and sign-in.** Every write to the hub (any method but GET/HEAD/OPTIONS) needs `Authorization: Bearer <token>` or a browser's sign-in cookie, else it answers `401 hub-login-required` ("sign in with: manatomic tasks hub login"). The token is `<hub dir>/token` (beside `hub.yml`, mode 0600, made on the hub's first start and kept across restarts); `manatomic agents hook` sends it. Reads, the WebSockets and `POST /api/hub/agents/approve` / `answer` (the OpenCode panel's) need none; `serve` and Obsidian need no token. `manatomic tasks hub login` asks the running hub (port from `hub.json`, else 4500) for a one-time sign-in link (`POST /api/hub/login-codes` with the bearer: `{ url, expiresAt }`), prints it and opens it in the default browser; `--print` only prints it (`--json`: `{ url, expiresAt, opened }`). A link works once, for 2 minutes: `GET /login?code=` sets the `manatomic_hub` cookie (the separate `<hub dir>/browser-secret`, never the token; HttpOnly, SameSite=Strict, 400 days) and redirects to the hub; a used or expired one answers a 401 page. `POST /login {code}` does the same for the web app's paste field (`204`, else `401 login-link-expired`). No hub running or no token yet: exit 1, `the hub is not running; start it with manatomic tasks hub`. Delete `token` or `browser-secret` and restart the hub to rotate them.

**Hub chats.** The hub can start Claude Code, Copilot or Codex on a task itself and own the session over ACP (v1): one adapter process per chat (`claude-agent-acp`, `copilot --acp --stdio`, `codex-acp`; not bundled — found on the hub's `PATH`, or at the absolute path settings.json's `agentCommands: { claude?, copilot?, codex? }` gives), run in the task's repo folder with `MANATOMIC_HUB_SESSION=1` and `MANATOMIC_TASK=<id>`. `GET /api/hub/agents/adapters` (no token) answers `{ adapters: [{ agent, command, path, install }] }` — each chat agent's adapter as the hub would run it, `path` `null` when it isn't there — so a client can show the install command before a start fails. `POST /api/hub/agents/chats {projectId, taskId, agent, text?}` starts one (`201 { sessionId }`; the session is listed with app `hub`, linked to the task, and the task log gets `Started <Agent> in Hub on <ID>` / `Finished …` by `@manatomic`); `GET /api/hub/agents/chats/:id` answers `{ sessionId, agent, state, seq, items, commands, modes }` with items `user` / `agent` / `thought` (`text`), `tool` (`toolCallId, title, kind, status, locations, content` of text and diffs), `plan` (`entries`), `permission` (`requestId, toolCallId, title, options, rule, outcome`; `rule` is what Always for this project would allow, `null` when it is not offered; `outcome` `{ optionId, decision? }` or `"cancelled"`) and `notice` (`level, text`); `POST …/prompt {text}` (`202`), `…/cancel`, `…/stop` and `…/permissions/:requestId` (`204`) drive it, each needing the hub token. A permission answer is `{ "decision": "once" | "always" | "reject", "message"? }` — Allow once (the agent's allow-once option), Always for this project (the agent's own always option when it has one, and a hub rule for the project and agent) and Reject with note (its reject-once option; a `message`, at most 2000 characters, stops the turn and goes to the agent as the next prompt) — or `{optionId}` / `{cancelled: true}`. A rule allows file tools by kind inside the checkout, commands by their first word (after unwrapping `sh`/`bash`/`zsh -c`), any other tool, or an `execute` request that names no command, by its exact title; a later matching request is answered at once with a notice and no card. No rule covers a request for network or more sandbox access, an MCP server's own question, a path outside the checkout or in `.git/` or `.claude/`, a mode switch, or a command that chains, pipes, redirects or substitutes or starts with a shell, `sudo`, `env` or `VAR=` (such a request's `rule` is `null`). Rules live in `<hub dir>/permissions.json`; `GET /api/hub/agents/permission-rules` lists them (`{ rules: [{ id, projectId, projectName, agent, kind, command, title, createdAt }] }`) and `DELETE /api/hub/agents/permission-rules/:id` removes one (hub token). `GET /api/hub/agents/chats/:id/ws` pushes `{ type: "chat-item", seq, item }` and `{ type: "chat-meta", seq, state, commands, modes }`; a gap in `seq` means re-read. Errors: `400 not-chat-agent | no-such-option | no-rule`, `404 no-such-chat | no-such-request | no-such-rule`, `409 agent-not-installed` (with the install command) `| turn-running | chat-finished`, `502 agent-failed`. Transcripts live in `<hub dir>/chats/<id>.jsonl` (never git), survive a restart (the chat then reads finished) and go when the session leaves the list. `manatomic agents hook` posts nothing when `MANATOMIC_HUB_SESSION=1`, the hub ignores hooks for sessions it owns, and an automatic update waits while a chat's adapter runs.

The hub keeps itself on the latest release: with **Update automatically** on (settings.json's `autoUpdate`, default `true`; Settings › Agents has the switch), a minute after start and then daily it asks `GET https://github.com/manatomic/md-tasks-releases/releases/latest`, its only internet request of its own besides reading linked boards (see Board links), and installs a newer release: it checks the downloaded binary against the release's `SHA256SUMS.txt` and its `--version`, renames it over the binary it runs from, and re-executes it in place with the same arguments and port, so an autostart hub stays under its service and a terminal hub keeps its terminal; a failed install leaves the binary as it was. A hub run from source (`dev`), from a folder it cannot write, or on Windows only shows the latest release and the command that updates it. `GET /api/hub/update` answers `{ version, latest, newer, checkedAt, state, error, canInstall, howTo }`; `POST /api/hub/update/check` checks now; `POST /api/hub/update` installs now (`202`; `409 cannot-update | busy | up-to-date`, `502 check-failed`). Off, the hub doesn't check on its own; it still reads linked boards. `MANATOMIC_RELEASES_URL` points it at another releases root.

`manatomic tasks hub autostart on [--port <n>]` starts the hub now and at every login; `hub autostart off` stops it and removes the entry (nothing installed → exit 0); `hub autostart restart` reloads the installed entry unchanged so the hub runs the binary now at its path (no entry → exit 1, `not-enabled`; no `--port`), and install.sh runs it by itself after an upgrade when the entry names the binary it installed (a failed restart only warns). macOS: LaunchAgent `~/Library/LaunchAgents/com.manatomic.hub.plist`, logs in `~/Library/Logs/manatomic-hub.log`, listed under System Settings → General → Login Items (macOS 13+ shows a "Background Items Added" notice). Linux: `systemd --user` unit `manatomic-hub.service` in `$XDG_CONFIG_HOME/systemd/user/` (else `~/.config/systemd/user/`), logs via `journalctl --user -u manatomic-hub`; a failing `systemctl --user` (no session bus) exits 1 with the unit path and the commands to run by hand. The entry restarts the hub after a crash and runs it with the current `PATH`, plus `XDG_CONFIG_HOME`, `XDG_STATE_HOME` (where the OpenCode app's `opencode/service.json` lives), `CLAUDE_CONFIG_DIR` and `COPILOT_HOME` when set and absolute — re-run `on` after a `PATH` change; a re-run keeps the `PATH` entries the installed entry already had, after the current shell's. On macOS `on` and `restart` wait until launchd has unloaded the old hub, then retry the load a few times. `on` needs the installed binary (exit 1 from a source checkout); `--port 0` exits 2. Windows: not supported yet (exit 1, nothing written).

Both refuse (`403`) a request whose `Host` is not `127.0.0.1`, `localhost` or `[::1]` on their port (`forbidden-host`; `serve --host <addr>` also accepts `<addr>`, and a wildcard `--host 0.0.0.0` or `::` skips only this check), and a write or WebSocket upgrade whose `Origin` is another host (`forbidden-origin`). Requests without an `Origin` — the CLI, curl — pass.

## Hub registry

`hub.yml` is the user-level list of manatomic projects on this machine: `$XDG_CONFIG_HOME/manatomic/hub.yml` (when set and absolute), else `~/.config/manatomic/hub.yml` on macOS and Linux, `%APPDATA%\manatomic\hub.yml` on Windows. It holds a `projects:` list of `{ id, name, root, tracker? }` (root = absolute data-root path; `tracker`, see Board links).

| action | command |
|---|---|
| Register a project | `manatomic tasks hub add [path] [--name <name>]` — `path` is a repo folder or a data root (default: the `--root` data root); prints `<id>  <root>`. The id is the repo folder name slugged (`-2`, `-3`, … on collision); re-adding a registered root prints its existing id and exits 0; a path without `config.yml` exits 1 (`not-a-data-root`) |
| Unregister | `manatomic tasks hub remove <id>` — unknown id exits 1 (`not-found`) |
| Rename | `manatomic tasks hub rename <id> <name>` — changes the display name; the id and `/p/<id>/` URLs stay; prints `<id>  <name>` |
| Change the data root | `manatomic tasks hub set-path <id> <path>` — a repo folder or data root, validated like `hub add`; prints `<id>  <root>` |
| List | `manatomic tasks hub list` — `id  name  root` per project, `unavailable` appended when the root has no `config.yml`; `--json`: `[{ id, name, root, available }]` |
| Sign a browser in | `manatomic tasks hub login [--print]` — opens (or prints) a one-time sign-in link to the running hub; see Hub token and sign-in |
| Store a board token | `manatomic tasks hub board login <id>` — for a project linked to a Jira or Azure board; asks for the token without echo, or reads it from a pipe (never an argument); see Board links |

**Board links.** A project follows one Jira Cloud or Azure Boards query through the `tracker` key of its `hub.yml` entry: `{ type: jira, url: https://<site>.atlassian.net, account: <email>, query: <JQL>, criteriaField?: customfield_<n> }` or `{ type: azure, url: https://dev.azure.com/<org>/<project>, query: <flat WIQL>, team? }`. `GET /api/hub/projects/:id/tracker` answers `{ link, problem, token: "stored" | "missing" | "unsupported" | "unknown" }` (`unknown`: the Keychain could not be read); `PUT` sets the link (`400 bad-tracker` with `field`), `DELETE` unlinks. `hub board login` sends the person's token (a Jira API token without scopes, or an Azure PAT for one organisation with Work Items read and write) to the running hub, which checks it and the query with the tracker, then stores it in the macOS Keychain (macOS only) and prints `signed in to <site> as <name>` (`--json`: `{ project, me }`); a refused token exits 1 and keeps the earlier one. `POST …/tracker/check` tests the stored token. The hub reads each linked board five seconds after it starts and then every five minutes, until it is unlinked. It writes to the tracker only when the person posts a comment from the hub, with the evidence files they tick, or moves a ticket with one. The token is the person's: ask them to paste it in the hub's web UI (the project's Settings › Linked board, which also sets the link) or to run the command, never ask for the token in a chat.

Other keys in `hub.yml`, on a project or at the top, are kept on every write. A `manatomic` from before board links drops them.

A `hub.yml` with bad YAML or a malformed or duplicate id fails with `hub-invalid`, naming the id.

## Agent hooks

The md-tasks plugin also ships Claude Code and Copilot hooks (`hooks/hooks.json`, installed with the plugin — Copilot: `copilot plugin install md-tasks@manatomic` after `copilot plugin marketplace add manatomic/md-tasks-releases`). They tell the hub what each agent session is doing — started, working, waiting on a permission, idle, finished — and which task it works on: the last `/flow:<phase> <ID>` in a prompt (one inside a closed fenced code block is quoted text and does not count), else a task id in the branch. Each hook runs `manatomic agents hook --event <name>`, which reads the hook's JSON on stdin, posts only the fields the hub keeps to the hub named in `hub.json` (else port 4500), with the hub's token from `<hub dir>/token` as a bearer, with a 1 s timeout, prints nothing and always exits 0; a missing or older `manatomic` makes the hook do nothing. Inside a Herdr terminal it also sends that terminal's address (`HC_TERMINAL_ID`, e.g. `t7`), so the hub shows the session as a Herdr tab and can paste notes from the web UI into it. Agents never run it themselves. The hub writes only fixed `Started …` / `Finished …` progress lines by `@manatomic` to the task log, never hook content.

Without the plugin, install the hooks for the user (use one or the other — both would report every event twice):

| action | command |
|---|---|
| Install | `manatomic agents hooks install --agent claude\|copilot` — `claude` merges one hook per event into `~/.claude/settings.json`, keeping every other setting and hook (an unreadable file exits 1, `unreadable-settings`, nothing written); `copilot` writes `~/.copilot/hooks/manatomic.json` (under `$COPILOT_HOME` when set). Safe to repeat. Hooks run the installed binary by its absolute path, so it exits 1 (`not-installed`) from a source checkout; a missing or other `--agent` exits 2. The Copilot app runs only plugin and repository hooks, so it needs the plugin |
| Remove | `manatomic agents hooks uninstall --agent claude\|copilot` — removes only these hooks |
| Check | `manatomic agents hooks status [--agent claude\|copilot]` — one line per agent: `claude: user hooks installed (<file>), last hook <time>`; `not installed`, `last hook never`, or `hub not running` when no hub answers |
| Install the OpenCode panel plugin | `manatomic agents opencode install` — writes `package.json`, `index.js` and `gui-experimental.cjs` into `<config>/plugins/manatomic` (`<config>` = `$XDG_CONFIG_HOME/opencode` when absolute, else `~/.config/opencode`) and adds `{ package: <that dir>, options: { hubDir } }` once to `plugins` in `opencode.json` (else `opencode.jsonc` when only that exists, else a new `opencode.json`), keeping every other key. A config that is not plain JSON (a `.jsonc` with comments) exits 1 (`unreadable-config`), nothing written, the entry printed; a source checkout without a build exits 1 (`not-built`). Safe to repeat; restart the OpenCode app. The panel shows the session's task (title, status, plan state, criteria, the agent's open question), Approve plan and Open in hub; the composer pill shows the task id |
| Remove it | `manatomic agents opencode uninstall` — removes only that folder and entry; exits 0 when not installed |
| Check it | `manatomic agents opencode status` — `opencode plugin: installed (<dir>, version <v>) in <file>` or `not installed`, then `hub: connected to OpenCode <v>`, `hub: waiting for OpenCode`, `hub: not following OpenCode` or `hub not running` |

## Field semantics

- **Description** — the *why*: purpose and scope, no implementation detail.
- **Acceptance criteria** — the *what*: outcome-focused checkboxes, numbered 1-based by position in CLI/UI output (never in the file). Each criterion may carry a `verify:` sub-bullet with a shell command; **a criterion without `verify:` is manual**. Continuation lines under a criterion are its **steps** — by convention a manual criterion's numbered walk-through — printed under it by `task view`, exposed as `steps` by `--json`, written by a multi-line `--ac` / `--ac-add`. The checkbox is the single source of truth for "done".
- **Attachments** — files that go with a task but are not markdown (a walked criterion's clip, a screenshot, a log): every non-markdown, non-dot file in a folder named after the task's id anywhere under `docs/` (`docs/verifications/MAN-1/ac-2.mp4`), the deepest such folder winning. A file named `ac-<n>.<ext>` or `ac-<n>-<slug>.<ext>` belongs to criterion `<n>`, so one criterion can have several (`ac-2-before.png`, `ac-2-after.png`); write the slug as lowercase words joined by `-`. Files keep their number when criteria are moved or removed. SVG and HTML files are listed, but cannot be added through the server. Commit them as files; no command writes or deletes them. The server does (`serve` and the hub): `POST /api/tasks/MAN-1/attachments?ac=<n>&name=<file name>` with the bytes as the body adds one under `docs/verifications/MAN-1/`, never over an existing file (10 MB at most, 50 MB for a video), and `DELETE /api/tasks/MAN-1/attachments?path=<path>` deletes one of the task's.
- **Verification doc** — how manual criteria were walked: a doc with `type: verification` (by convention `docs/verifications/<ID> verification.md`, beside the clips in `docs/verifications/<ID>/`), linked from the task by its **doc key** — `task edit MAN-1 --set related="verifications/MAN-1 verification"` (a bare `MAN-1 verification` resolves to the task itself). One `## AC <n> — <criterion>` section per walked criterion: numbered steps, each optionally starting with its time in the clip (`1. [0:09] Tap General`), then `- Device:`, `- Date: YYYY-MM-DD HH:MM`, `- Observation:`, `- Agent's verdict: looks passed | looks failed: <what> | not walked: <why>`, `- Answer: Passed | Failed — <what> | Not run yet` and `- Clip: [ac-<n>.mp4](<ID>/ac-<n>.mp4)` lines. The web UI plays the clip beside the criterion's steps, with the steps as chapters, and its Passed / Failed / Not run yet answers tick or untick the criterion (Failed also records the failure on it), log `Manual AC <n>: …` and rewrite the doc's Answer line. The full format is section 10 of the format spec.
- **Implementation plan** — the *how*; its approval state is the plan-approval marker (below).
- **Decision log** — append-only typed entries (`plan | decision | progress`, each with author and timestamp). This replaces free-form comments: questions asked, recommendations, choices made and progress notes all go here via `--log`. **Record a question and its answer as one `decision` entry in the Q&A convention**, which the web UI renders as question, options, recommendation and choice:

  ```
  Q: Which port should serve use? / Options: 4400, 8080 (free) / Recommendation: 4400 / User chose: 8080 (free)
  ```

  List every option you offered in `Options:`, and write `Recommendation:` and `User chose:` as one option's label, copied word for word, with any reason after ` — ` (`User chose: 8080 (free) — 4400 is taken`); an answer outside the offered options is written as given. That is how the web UI knows which option was chosen and whether the choice went against the recommendation. `Options:` split on `;` outside parentheses when there is one, else on commas outside parentheses; `Chosen:` may stand for `User chose:`, and a note may follow the choice. An entry that records `User chose:` or `Chosen:` counts as **answered** — an unanswered question from an agent is what puts a task in the web UI's Needs you. Keep one question per entry: an entry with several reads as plain text.
- **Summary** — short PR-ready completion summary.

## Verify evidence

`manatomic tasks task verify MAN-1 --by @claude` runs each criterion's `verify:` command (`--ac <n>` limits to one) and records the outcome as an `evidence:` sub-bullet — `pass|fail`, who, when, the commit sha, and one line of output. Failing commands are evidence, not errors: the criterion reads `failing`, its checkbox is untouched. A pass checks the box only when `verify.auto_check` is set; otherwise check it separately with `--check-ac <n>`. Manual criteria are never run.

- Verify is **opt-in**: without `verify.enabled: true` in `config.yml` the CLI refuses with `verify-disabled`. `config show` reveals the setting (plus `timeout_seconds` and `max_output`).
- Commands run with `sh -c` in the **parent directory of the data root** (`<repo>/manatomic` → `<repo>`), so write them repo-relative. When the data root lives outside the repo (e.g. a shared `--root ~/Documents/tasks`), pass `--cwd <repo root>` — or `--cwd .` from the clone's root — so commands and the commit sha come from that repo. A relative `--cwd` resolves against the current directory; a missing path or a file exits 2.
- Prefer recorded evidence over trusting checkboxes: `task view --json` reports each criterion's derived `state` — `manual`, `pending` (no evidence yet), `verified` or `failing`. Plain `task view` prints the checkbox, verify command, steps and a failed manual check; other evidence sub-bullets live in the file.
- **Manual evidence**: after a person walked a manual criterion's steps, `task verify MAN-1 --ac 3 --manual --by @najdan` ticks it, records `pass by @najdan at <ts>: manual check` — who checked, and when — and logs `Manual AC 3: passed`. When the criterion was walked, the verification doc's Answer line is rewritten too, for a pass and for a failure. It runs nothing, so it works with verify disabled, and refuses a criterion that has a command (`ac-has-verify`). The web UI's **Passed**, **Failed** and **Not run yet** on the Validate tab record the same. The state stays `manual`; a plain `--check-ac` still ticks without evidence. Only record it for a check the person actually made.
- **Failed manual check**: `task verify MAN-1 --ac 3 --manual --failed "step 2 shows no error" --by @najdan` unticks the criterion, records `fail by @najdan at <ts>: manual check: step 2 shows no error`, and logs `Manual AC 3: failed — …`. The failure stays on the criterion, also when it is reworded or moved, until the next answer (a pass, Not run yet in the web UI, or a tick). Plain `task view` prints it under the criterion as `failed: <what> (<who>, <when>)`; in `--json` it is the criterion's `evidence`, with `state` still `manual`. Read it before you fix a criterion. `--failed` takes an empty value, needs `--manual --ac <n>` (exit 2 otherwise), and is written `--failed=<what>` when the text starts with `-`.

## Plan approval

Frontmatter keys `plan_approved_by` + `plan_approved_at` (both present ⇒ plan approved) record who approved the implementation plan and when. **Replacing the plan body clears the marker automatically**, so approval always refers to the plan as it was read. To record an approval the user gave:

```sh
manatomic tasks task edit MAN-1 --set plan_approved_by=@najdan --set "plan_approved_at=2026-09-20T15:00:00Z"
manatomic tasks task edit MAN-1 --log decision --author @najdan --message "Plan approved."
```

`task view --json` reports it as `planApproval`. Check it before implementing: a task with a plan but no marker is waiting on a human (unless `features.plan_approval` is `false`).

**Waiting on the task file: `task wait`.** An approval or answer given in the web UI, the hub or Obsidian lands in the task file, not in your chat. To pick it up, log your plan or question, then wait on the file — in the background where your host wakes you when a shell command finishes, else in the foreground with `--timeout`:

```sh
manatomic tasks task edit MAN-1 --log plan --author @claude --message "Plan written: 6 steps, ready for review."
manatomic tasks task wait MAN-1 --plan-approved            # exit 0: approved, or a person replied
manatomic tasks task edit MAN-1 --log decision --author @claude --message "Q: Which port? / Options: 4400, 8080 / Recommendation: 4400"
manatomic tasks task wait MAN-1 --answer --timeout 540     # exit 0: answered; exit 3: still waiting, run it again
```

- **Log a `plan` entry each time you write or revise the plan, before `task wait --plan-approved`.** It ends with `approved by <who> at <when>` once the plan-approval marker is set (at once when it already is), or with `reply by <who> at <when>` and the entry's body when a person logs a `decision` entry after your latest entry — feedback such as "change step 3": address it, log a `plan` entry and wait again. An answer to an earlier question (`User chose:` / `Chosen:`) is not a reply. With `features.plan` or `features.plan_approval` off it prints `plan approval is off` and exits 0 at once; a task without a plan exits 1 (`no-plan`).
- `--answer` waits on your latest question: your latest `decision` entry that reads as one `Q:` question in the Q&A convention. It ends with `answered by <who> at <when>`, the entry's body and, when the answer records `User chose:`, `chosen: <choice>` — even when the answer landed before the wait started. If the user answers you in chat instead, stop the wait and log the answer as `Q: … / User chose: …` yourself: that closes the question. With no unanswered question of yours it exits 1 (`no-question`).
- Only a **person** ends a wait: entries by agent handles (`@claude`, `@codex`, `@copilot`, `@cursor`, `@gemini`, `@gpt`, `@pi`, `@agent`, `@bot`, `…-bot`) and by `@manatomic` (the hub's own lines) never do, nor do `plan` or `progress` entries.
- `--timeout <seconds>` (positive whole number) gives up with exit `3` and one stderr line (`--json`: code `timeout`). Neither or both of `--plan-approved` and `--answer`, or a bad `--timeout`, exit 2.
- `--json` prints `{ id, event, by, at, body?, chosen? }`, `event` one of `approved`, `reply`, `answered`, `off` (`by` and `at` `null` for `off`).

## Seen marker

Frontmatter keys `seen_by` + `seen_at` record that a person has seen a task's latest log entry — the web UI's Agents → Needs you writes them with **Mark as seen**, and the task stays out of Needs you until a log entry newer than `seen_at` arrives. Writing them does not touch `updated`. `task view --json` reports it as `seen: { by, at } | null`. Agents leave them alone; to bring a task back to someone's attention, append a new log entry.

## Fingerprints and write conflicts

Every read returns a `fingerprint` of the file's exact bytes (`task view` prints it as a field) and every mutation prints the new one (`<id>  <fingerprint>`). Writes are **last write wins** — the CLI never blocks a write — but the task-mutating commands (`task edit`, `task verify`) take `--if-match <fingerprint>`: pass the fingerprint from your last `task view` or mutation, and when the file changed under you the CLI still writes and tells you — a `conflict:` warning on stderr in plain mode, a `"conflict": true` field in the `--json` payload (stderr stays reserved for errors there). Without `--if-match` there is no check and no warning. When other writers may be active (the web UI, an editor, another agent), always pass it, and re-read before editing further when it flags a conflict; the web UI gets the same signal over HTTP (`If-Match` header). Hand-editing task files is forbidden for the same reason: it races the CLI/UI writers and skips validation.

## Known gaps and workarounds

- **Repeated `--remove-ac` numbers all refer to the pre-removal numbering** (`--remove-ac 1 --remove-ac 3` removes the original #1 and #3), removal runs after `--check-ac`/`--uncheck-ac` in the same call, and one out-of-range number fails the call before anything is removed.
- **No `doc update`** — deliberate: edit doc bodies as files (see the rule split above).

## If `manatomic` is not installed

```sh
curl -fsSL https://github.com/manatomic/md-tasks-releases/releases/latest/download/install.sh | bash
```

Installs a single-file binary as `~/.local/bin/manatomic` (`MANATOMIC_VERSION=v1.2.3` pins a tag, `MANATOMIC_INSTALL_DIR` another directory). The file format spec ships in the same repo under `docs/manatomic-file-format.md`.
