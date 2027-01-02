# md-tasks

Releases of **md-tasks** by manatomic — a markdown task system where plain
files in your repo are the single source of truth. Tasks, docs and decision
records live as markdown in a data root you commit alongside your code, and
the `manatomic` CLI works with them from the terminal or a local web UI.

## Install

### The Mac app

On a Mac with Apple silicon and macOS 14 or later, the app is the quickest way
to the web UI: download `Manatomic-Hub-<version>-arm64.dmg` from the
[latest release](https://github.com/manatomic/md-tasks-releases/releases/latest),
open it and drag **manatomic hub** to Applications. The app is notarized by
Apple. Opening it is enough: it runs the hub with every project you added, and
you are signed in. See [The Mac app](#the-mac-app-1) for what it does.

You still need the command line, below, to set up a project, for `manatomic
tasks …` in a terminal, and for your agents: their skill and hooks call
`manatomic`, which the app doesn't put on your `PATH`. The two update apart.

### The command line

Each release ships single-file binaries with the Bun runtime included — nothing
else to install:

```sh
curl -fsSL https://github.com/manatomic/md-tasks-releases/releases/latest/download/install.sh | bash
```

The script detects your OS and architecture, downloads the matching binary from
the latest release and installs it as `~/.local/bin/manatomic`. Environment
variables:

| Variable | Effect |
| --- | --- |
| `MANATOMIC_VERSION=v1.2.3` | install that tag instead of the latest release |
| `MANATOMIC_INSTALL_DIR=...` | install somewhere other than `~/.local/bin` |

**Windows:** download `manatomic-windows-x64.exe` from the
[releases page](https://github.com/manatomic/md-tasks-releases/releases) directly.

Check the installed version with `manatomic --version`.

**Updates.** When `install.sh` replaces a binary that a hub started by `hub
autostart on` runs, it restarts that hub (`manatomic tasks hub autostart
restart`) so it serves the new version; a failed restart only warns. After that
the hub keeps itself up to date: with **Update automatically** on (the default,
a switch in the hub's App settings), a minute after it starts and then once
a day it asks this repo for its latest release — one request to
`https://github.com/manatomic/md-tasks-releases/releases/latest`. Besides that
the hub only reads the boards you link (see below) and syncs projects with a
[shared task folder](#one-task-folder-for-every-branch-and-worktree) with their
[sync server](#share-through-a-sync-server), when they have one, on its own.
It downloads a newer release's binary, checks it
against the release's `SHA256SUMS.txt` and its `--version`, puts it in place of
the binary it runs from, and restarts on it in place: same process and port, so
a login hub stays a login hub and a hub in a terminal keeps the terminal. While
an agent chat the hub started is working, the update waits and tries again
every 10 minutes; after the restart, the hub's chats go on by themselves. A chat of a
project that the hub can't open then, for example since its tasks still have to
[move off the tasks branch](#move-a-project-from-the-tasks-branch), waits until it can. A failed download or check leaves the binary as it was. Switch it off and the hub
only reads linked boards and syncs shared task folders on its own; **Check now** and **Update now** still work. A hub
run from source, or on Windows, only shows the latest release and the command
that updates it.

The macOS binaries are signed (ad hoc) when they are built, so macOS runs them
as installed. Releases up to v0.3.0 shipped them with an invalid signature,
which makes macOS kill them at launch — `manatomic --version` prints nothing.
Re-sign such an install once, or install a newer release:

```sh
cp ~/.local/bin/manatomic /tmp/manatomic && codesign --force --sign - /tmp/manatomic && mv /tmp/manatomic ~/.local/bin/manatomic
```

## Usage

Scaffold a data root in your project (default directory `./manatomic`; the
prefix is used for task ids like `MAN-1`):

```sh
manatomic tasks init --prefix MAN
```

This creates `config.yml` plus `tasks/`, `docs/` and `decisions/` — all plain
markdown, meant to be committed with your code.

Work with tasks:

```sh
manatomic tasks task create "Add login page"   # create a task, prints its id
manatomic tasks task list                      # one line per task, filters AND-combine
manatomic tasks task view MAN-1                # fields, subtasks, acceptance criteria, attachments, decision log
manatomic tasks task edit MAN-1                # change a task
manatomic tasks task verify MAN-1 --by @me     # run AC verify commands, record evidence
manatomic tasks task wait MAN-1 --plan-approved # block until a person approves the plan (or --answer: answers the agent's question)
manatomic tasks task archive MAN-1 --by @me    # move it to tasks/archive/, read-only
manatomic tasks task restore MAN-1             # bring it back
manatomic tasks task renumber MAN-1 --dry-run  # what a new id would change
```

Acceptance criteria travel with the task: `task create` takes repeatable
`--ac "criterion"` / `--ac-verify "cmd"` pairs (each `--ac-verify` attaches to
the nearest preceding `--ac`), and `task edit` adds (`--ac-add`, the same
repeatable pairing with `--ac-verify`), checks (`--check-ac`), unchecks
(`--uncheck-ac`), removes (`--remove-ac`, the rest renumber), rewords
(`--edit-ac <n>=<text>`), moves (`--move-ac <from>:<to>`) and sets or removes
their verify command (`--set-ac-verify <n>=<cmd>`, `--set-ac-verify <n>=` —
either clears that criterion's evidence) later. After a person walks a manual
criterion, `task verify MAN-1 --ac 3 --manual --by @me` ticks it, records who
checked it and when, and logs the pass, even with verify switched off. Add
`--failed "what went wrong"` to record that the check failed instead: the
criterion is unticked and keeps the failure until the next answer.
An `--ac` / `--ac-add` value may span lines: the first line is the criterion
and the rest are its steps, written indented under it in the file and shown
under it by `task view` and the web UI. A task's Summary — its short PR-ready completion note —
is replaced with `task edit --summary` or extended with repeatable
`--append-summary` flags (one paragraph per use), so progress notes can be
added without resending the existing text. The decision log grows with
`task edit --log <plan|decision|progress> --author @me --message "text"`; the
group is repeatable, and each `--log` writes its own entry, in flag order, with
the `--author` and `--message` that follow it. A task's deadline is the day it is
due, a date-only key: `task edit MAN-1 --set deadline=2026-11-02` sets it, an
impossible date such as `2026-02-31` is refused, `--set deadline=` removes it,
and `task view` shows it. A task can also name the ticket on a shared board it
stands for: `task edit MAN-1 --set external=jira:APP-1423` (or
`external=azure:20417`) sets it, a malformed value such as `APP-1423` is
refused, `--set external=` removes it, and `task view` and the web UI show it.
The task keeps its own id, and the command asks no tracker. In a project linked
to a board of that tracker, the hub then reads the ticket and its new comments.
Each command's `--help` lists every flag.

A task's attachments are the files beside it in `docs/` that are not
markdown — a manual criterion's clip, a screenshot, a log: every file in a
folder named after the task's id, anywhere under `docs/`
(`docs/verifications/MAN-1/ac-2.mp4`), where `ac-<n>.<ext>` and
`ac-<n>-<slug>.<ext>` (`ac-2-before.png`) belong to criterion `<n>`, so one
criterion can have several. `task view` lists them in an `Attachments` block (path, type,
size, criterion) and prints `clip: <path>` under each criterion walked in the
task's verification doc — a doc with `type: verification` that the task links
by its doc key (`--set related="verifications/MAN-1 verification"`), one
`## AC <n> — <criterion>` section per walked criterion with its steps and their
times in the clip. `--json` carries `attachments` and each criterion's `walk`.
The web UI plays a walked criterion's clip beside its steps, with the steps as
chapters, and records your Passed, Failed or Not run yet there.

Archive finished work instead of deleting it: `task archive <id>... --by @me`
moves tasks to `tasks/archive/`, `task archive --done-before 30 --by @me`
takes every Done task last updated more than 30 days ago, and `task archive
--stale --by @me` does the same with `archive.after_days` from `config.yml`
(default 30). An archived task keeps its id and its links, still counts toward
its epic, and is read-only until `task restore <id>`; `task list` and `search`
leave it out unless you pass `--include-archived` (`task list --archived` lists
only archived tasks). Nothing archives on its own.

`task renumber <id>` gives a task a new id and takes along its file name, its
attachments, its verification doc and the links and mentions in your other
tasks, docs and decisions; its log says what the old id was. It prints the new
id and the mentions it left alone, such as ids in code or in a verify command.
When two tasks have the same id, for example after a merge, say which one moves
with `--file "<file name>"`; a mention that could mean either task is then
listed for you instead of changed. `--to <id>` picks the new id, `--dry-run`
shows the change first, and a renumber that was stopped is finished by running
it again. `decision renumber` does the same for a decision.

Docs and decision records follow the same pattern: `manatomic tasks doc
create|list|view` and `manatomic tasks decision create|list|view`. Search
spans all three — a case-insensitive substring match over ids, titles and
body text:

```sh
manatomic tasks search "login"
```

Browse and edit everything in a local web UI (served until interrupted, at
`http://127.0.0.1:4400`):

```sh
manatomic tasks serve
```

Keep a list of the manatomic projects on your machine — the hub registry, a
`hub.yml` file in your user config folder: `$XDG_CONFIG_HOME/manatomic/` when
that is set (an absolute path), else `~/.config/manatomic/` on macOS and Linux,
and `%APPDATA%\manatomic\` on Windows:

```sh
manatomic tasks hub add                     # register ./manatomic (or --root <dir>)
manatomic tasks hub add ../api --name API   # a repo folder or a data root
manatomic tasks hub list                    # id, name and root per project
manatomic tasks hub remove api              # unregister by id
manatomic tasks hub rename api "API service"   # a new display name; the id stays
manatomic tasks hub set-path api ../api-v2     # point it at another data root
```

A project's id is its repo folder name as a slug (`-2`, `-3`, … when taken),
and its name is the folder name unless `--name` is given. `hub list` marks a
project `unavailable` when its folder no longer has a `config.yml`. A project
with [one shared task folder](#one-task-folder-for-every-branch-and-worktree) is
added once, from any of its worktrees; `hub list --json` also says where its
tasks are (`dataRoot`) and where its agents start (`repo`). Once
`hub.yml` exists, `manatomic tasks init` adds each new data root to it
automatically; `init` never creates the file itself.

Serve every registered project from one process, at one fixed address —
`http://127.0.0.1:4500`, each project under `/p/<id>/`:

```sh
manatomic tasks hub                         # until interrupted; --port <n> moves it
```

The hub always binds `127.0.0.1`, creates an empty `hub.yml` if there is none,
and picks up `hub add` and `hub remove` while it runs; a project whose folder
is missing is shown as unavailable without affecting the others. So is one whose
folder didn't answer within 3 seconds: after an update macOS may ask again
whether manatomic may read a folder such as `~/Documents`. Allow it, and the
project opens by itself.

In the browser, the hub's web UI has a project rail on the left: click a
project to switch to it, or press ⌘1–⌘9 (Ctrl+1–Ctrl+9 on Windows and Linux)
for the first nine. Drag a project up or down in the rail to put them in your
own order. `http://127.0.0.1:4500` itself is the Projects page: one row per
project, in the same order, with its folder, the agents that need you or work
there, and its open tasks. Drag a row by its handle to move the project; its
menu renames it, changes its avatar or removes it from the hub (its files
stay). A project that can't be opened says why, and **Change folder** points it
at its new place. **Add project** and the rail's `+` take a path you type or
paste (absolute or `~/…`). Install the hub as an app (Chrome or Edge:
Install app; Safari: File › Add to Dock) for its own window and Dock icon: one
install covers every project, and your settings, such as the current user and
the theme (Light, Dark or Automatic), carry across them. The ⌘1–⌘9 shortcuts
work in the app window; browser tabs keep those keys for switching tabs.

Give a project an avatar you recognize in the rail — 1–4 characters (an emoji
counts as one), a color, or a logo image. It is a project setting, saved under
`avatar:` in `config.yml`, so it is committed with the project and every hub
shows it. Set it in the web UI under Settings → General → Edit avatar (text, color, and
Upload image / Remove image — png, jpg, gif, webp or svg, up to 512 KiB, saved
into the data root), or pick **Change avatar** in a project's menu on the Projects
page to get there. Or from the CLI:

```sh
manatomic tasks config avatar MA --color "#e11d48"   # text and color
manatomic tasks config avatar --image assets/logo.svg # an image already in the repo
manatomic tasks config avatar --color ""              # remove one part
manatomic tasks config avatar --clear                 # back to the task-id prefix
```

`--image` takes a file inside the repo folder (the folder holding `manatomic/`)
and stores its path relative to that folder. A running hub shows the change
without a restart.

### The Mac app

**manatomic hub** shows a hub that runs already, and starts the one inside it
when none does. Closing the window keeps it running; the Dock icon brings it
back. Quit stops the hub that the app started, and asks first while an agent
chat works in it.

- **At login.** When a login service runs the hub (`hub autostart on`, below),
  the app asks once whether it may run it instead. After a yes it removes that
  service, starts its own hub, which stops agent sessions in the old one, and
  opens at login from then on. After a no it uses the service's hub, and
  App settings (⌘,) offer it again. **Open at login** is there too.
- **Needs you** is in the menu bar with a count, and something new that needs
  you sends a notification while the window isn't in front.
- **The panel** opens with a click on that icon: answer a question, reply to an
  agent in the hub, approve a plan, or allow or reject one command, and go on
  with what you did. Anything else has a button to the place that settles it.
  A click on a task's id opens the task in the hub, and a right click on the
  icon opens a short menu.
- **⌃⌥N** (Control+Option+N) opens the panel from any app on what has waited
  longest, and goes to the next one each time that you press it again.
- **⌃⌥Space** (Control+Option+Space) searches every project from any app.
- **Choose…** picks a project's folder in Finder when you add it, and **Record
  screen** records with macOS (15 or later). macOS asks once to allow that.
- Designs on claude.ai open in a window of their own, where you sign in once
  with your email.

**Updates.** The app looks for a new version once a day, with one request to
this repo's latest release, and never installs one by itself: App settings
show it with **Install and restart**. Agent sessions in the hub stop while it
installs. The panel shows it too, and while such a session works it offers
**Install when agents finish**: the app then waits for them, and until you are
done in the hub. The hub inside comes with the app and doesn't update by itself. If an
update fails, App settings say why, and the version you have goes on.

If you installed the hub from the browser before, remove that one: they look
alike in the Dock. To go back to the command line's hub, turn off **Open at
login** in App settings, quit the app and run `manatomic tasks hub
autostart on`.

### Start the hub at login without the app

So the hub in the browser is always running (macOS and Linux):

```sh
manatomic tasks hub autostart on            # now and at every login; --port <n> moves it
manatomic tasks hub autostart off           # stop it and remove the login entry
manatomic tasks hub autostart restart       # run the binary now at its path (install.sh does this)
```

On macOS this is a LaunchAgent, `~/Library/LaunchAgents/com.manatomic.hub.plist`,
logging to `~/Library/Logs/manatomic-hub.log`; macOS shows a "Background Items
Added" notice and lists it under System Settings → General → Login Items, where
you can switch it off. On Linux it is a `systemd --user` unit,
`~/.config/systemd/user/manatomic-hub.service` (under `$XDG_CONFIG_HOME` when
set), with logs in `journalctl --user -u manatomic-hub`. The hub restarts if it
crashes. It runs with the `PATH` of the shell where you ran `on`, so `task
verify` finds your tools — re-run `hub autostart on` after changing your `PATH`
or moving the binary. Run it from the installed `manatomic`, not a source
checkout. Windows is not supported yet.

Both `serve` and `hub` only answer requests addressed to this machine
(`127.0.0.1`, `localhost` or `[::1]` on their port) and refuse writes and
WebSocket connections from other websites (an `Origin` check), so a page you
visit cannot reach your tasks. `serve --host 0.0.0.0` (or `::`) skips the
address check and exposes the data root to your network, with no auth.

The hub also starts agents, so every write to it needs its token. On its first
start it writes `token` beside `hub.yml`, readable by you only, and keeps it
across restarts; your own programs, such as the agent hooks, send it. A browser
signs in once:

```sh
manatomic tasks hub login                   # opens a one-time sign-in link in your browser
manatomic tasks hub login --print           # prints it instead, to paste into the hub
```

A link works once, for 2 minutes, and leaves a sign-in cookie that lasts 400
days. Until a browser has signed in, a change there shows a banner with the
command to copy and a field to paste a link into: an installed hub app keeps
its own cookies, so sign it in by pasting a link from `hub login --print`. A
cookie belongs to the address you opened, so `127.0.0.1` and `localhost` each
sign in once. Reading needs no sign-in, nor does approving a plan or answering
a question from the OpenCode panel. A program without the token gets `401
hub-login-required`. To sign every browser out, delete `browser-secret` beside
`hub.yml` and restart the hub; delete `token` to make a new one. `serve` needs
no token.

After updating from a release without sign-in, restart the hub (`install.sh`
does it for a login hub) and run `manatomic tasks hub login` once.

Link a project to a Jira Cloud or Azure Boards query in the hub's web UI: open
the project's Settings → Linked board, pick the tracker, fill in the site and the
query, and save. Then paste your own token there; the section shows who you are
signed in as, and Test connection checks the token and the query again.

From then on the hub reads the board five seconds after it starts and then every
five minutes. Its tickets show on the project's Board, beside your local tasks,
and under Linked boards in the hub's rail, and ⌘K finds them by key and title.
The Board opens on **Mine and unassigned**. Linked boards opens on **Everyone**.
On either page, **Only mine** shows tickets assigned to your tracker account.
The project Board also keeps tickets that have a local task under every choice.
**Start working** copies a ticket into a new local task. That task has a Ticket
tab with the ticket's sharing and drafts. A ticket is Local only until you
switch it to Shared; then the hub drafts a comment when the task's plan is
approved, its Summary is written or it is done.

On the Board, **Start** on a ticket's card makes its task in the column the ticket
stands in, and dragging the ticket to another column makes the task there. The
task gets the ticket's tags as labels, and you as its assignee when the hub's
settings say who you are. The ticket itself doesn't change. **Undo** removes the
task again, as long as nobody has touched it.

Reading writes nothing to the tracker: the hub only writes to a ticket when you
post a comment, with the evidence files you tick, move the ticket with one, or
click **Assign to me** on an open ticket nobody has, which assigns it to you.
Jira can't tell the hub that a colleague took the ticket in that same moment, and
then you replace them.
Files you posted stay on the ticket, also when you discard the draft.

You can also add `tracker` to the project's entry in `hub.yml`; a running hub
picks it up:

```yaml
projects:
  - id: shop
    name: Shop
    root: /Users/me/shop/manatomic
    tracker:
      type: jira
      url: https://acme.atlassian.net
      account: me@example.com
      query: assignee = currentUser() AND sprint in openSprints()
```

For Azure Boards use `type: azure`, `url: https://dev.azure.com/<organisation>/<project>`
and a WIQL `query`, without `account`. To store your token from a terminal:

```sh
manatomic tasks hub board login shop        # asks for the token without showing it
```

The hub checks the token and the query with the tracker, then keeps the token in
the macOS Keychain, never in a file. Jira needs an API token without scopes;
Azure needs a personal access token for one organisation with Work Items read
and write. Projects on the same Jira site and account, or in the same Azure
organisation, share one token; unlinking or removing the last of them while the
hub runs deletes it. Storing tokens needs macOS for now. A `manatomic` from
before board links drops `tracker` when it writes `hub.yml`, so update every copy
you have installed first.

A project can switch off what it does not use — sprints, epics, the roadmap,
the archive, docs, the agents feed or plan approval — in the web UI's Settings
→ Features, saved under `features:` in `config.yml`:

```yaml
features:
  sprints: false
  plan_approval: false
```

The web UI then hides that screen, its fields, filters and keys; your files
are untouched and the CLI works the same either way, except that `task wait
--plan-approved` returns at once while plan approval is off.

Every command takes `--root <dir>` to point at a different data root and
`--json` for JSON output (plain text is the default). `manatomic tasks --help`
lists all commands; each command has its own `--help`.

`task verify` runs the commands, and reads the evidence's commit sha and branch,
in the folder holding the data root (`<repo>/manatomic` → `<repo>`). When the data root
lives outside the repo (e.g. a shared `--root ~/Documents/tasks`), pass
`--cwd <repo root>` — or `--cwd .` from the clone's root — so commands, sha and
branch come from that repo. The web UI's Run buttons run in the folder holding the
data root, and in a project with a shared folder in the checkout of the session that
works on the task. `task view` prints each command's last run, for example
`evidence: pass by @me at 2026-12-24T10:30:00Z (abc1234 on feat/login)`, and
`branch:`, the branch of the newest one: where the task's code is. If your task
has its own `branch` field, that one keeps the name and the other line is
`evidence branch:`.

Several agents can create and edit tasks at once: the commands that write, and
the hub, take turns, so ids stay unique and no edit is lost. Two errors tell you
about other writers (exit code 1, the code is in the `--json` error):

- `locked`: another program kept the data root for 10 seconds. Nothing was
  written; run the command again. (`task verify` writes after each command, so
  evidence it already recorded stays.) A program that crashed never blocks others.
  When it says that a sync was stopped halfway, a sandbox kept the command from
  finishing it: run `manatomic tasks sync` in a normal terminal.
- `duplicate-id`: two files have the same task id, for example after a merge, or
  the name of a new doc is taken. The message names the files. `task list`,
  `task view`, `search` and the web UI warn about a doubled id, and nothing
  writes to it until each file has its own (`task renumber`) or the leftover
  copies are deleted.
  Conflict copies from Dropbox, Syncthing and manatomic notes only get the
  warning; the original stays writable.

Windows has no such lock: don't let several programs write at the same moment
there. Editors and Obsidian don't take it either.

### Two versions of a text

When two machines change the same plan, description or doc, a merge can't know
which one is right, so it keeps two versions: the later one stays, and the other
one is a doc in `docs/conflicts/`. The task, doc or decision is then in **Needs
you** in the web UI until you pick one, also when the task is done. Its page
shows both texts with the lines that differ marked: **Keep this one** or **Use
the other** settles it, and a task's decision log says who picked what. A plan
that both machines changed needs your approval again. When a text changed since
the page showed it, nothing is overwritten: you see the new one and pick again.

`task view` says that a second version exists and where it is, so agents know
that they should wait for your pick.

### One task folder for every branch and worktree

Task files that travel with the code have a copy in every branch and worktree,
and the copies drift apart. In a git repo, a project can keep them in one shared
folder on each machine instead. There are two ways, also for a
[project that already has tasks](#share-a-project-that-already-has-tasks), and in a
terminal `manatomic tasks init --shared` asks which one you want:

- **[With a sync server](#share-through-a-sync-server)**, which is recommended: all your
  machines have the same tasks, and the server has a second copy. You need a server
  that you or somebody you trust runs, since it can read the tasks.
- **[On this machine only](#on-this-machine-only)**: nothing to run and no login, but
  nothing else has a copy. You can add a server later.

This is how the folder works, both ways:

- The folder is `~/manatomic-hub/<repo>`, in no git repository. Every command
  uses it, from any worktree or subfolder, and `manatomic tasks config show` prints
  where it is. You and your agents never commit task files in a shared project.
- Before v0.22 the folders were in the hidden `~/.manatomic/projects`. The hub moves
  them when it starts, and so does the next `init --shared`; until then every command
  finds them there. Nothing is copied or written over, and running programs go on. A
  link stays at the old place for older versions and open sessions. After the move, start a
  running `task wait` or `serve` again, let your backup save `~/manatomic-hub`, since
  the old path is only a link now, and run `manatomic agents access` again if your
  agents had access there.
- Each checkout gets a link, `manatomic`, to the folder, which git ignores. **Take it
  away only with `rm manatomic`**, without a slash at the end: `rm -rf manatomic/`
  deletes the tasks in the shared folder.
- A real `manatomic/` folder on an old branch stays, but no command uses it. Nothing
  brings in what only such a folder has: copy over by hand what you still need, then
  take it out of the branch with `git rm -r manatomic` and commit that. A command
  that would write to an id that is another task in your checkout's old folder is
  refused.
- `task verify` runs in the checkout you are in.
- A repo has one shared folder. Another project in it, such as `apps/web/manatomic`,
  stays as it is, and commands in `apps/web` use it. Give it a prefix of its own.
- When the folder can't be used, or the repo's git folder can't be read, for
  example in an agent's sandbox, commands fail and say what to do. They never
  fall back to a checkout's copy.
- The hub shows this folder whichever worktree an agent works in, and your answers
  reach that agent. **Run** on a task runs in the checkout of the session that
  works on it, and says which one.
- It needs git 2.31 or later.

The folder is outside the checkout your agents work in, so Claude Code and
Copilot ask at every task edit, and Codex's sandbox refuses it. Agents that you
start from the hub get access to their own project's folder. For sessions you
start yourself, one command shows what each installed agent needs, and adds it
after your yes:

```sh
manatomic agents access            # what each agent may do, and the exact entries it needs
manatomic agents access --apply    # shows them, asks, adds them and keeps a backup
```

- **Claude Code** (`~/.claude/settings.json`) gets `~/manatomic-hub` in
  `permissions.additionalDirectories` and an `Edit(…)` rule for it, and **Codex**
  (`~/.codex/config.toml`) gets it in `writable_roots`. Neither has a setting per
  project, so every session of theirs may then write every shared project's
  tasks, not only this one's.
- With that entry, new Codex chats in the hub start in **Workspace access**, which
  asks you, and not in **Auto review**. You can still pick Auto review in each
  chat. The hub's own chats don't need the entry.
- **Copilot** (`~/.copilot/permissions-config.json`) gets this project's folder,
  for sessions in this repo: run the command in each shared project. Copilot also
  loads skills and agents from a `.github` folder in there.
- **OpenCode** may write there by default. The command prints an entry only when
  one of your own rules asks.

### On this machine only

This starts a shared project without a sync server, in a repo that has no tasks yet.
In one that [has some](#share-a-project-that-already-has-tasks), leave out `--prefix`:

```sh
manatomic tasks init --shared --server none --prefix MAN
```

It makes the task folder and the file `.manatomic.yml`, with `server: none` in place
of an address. **Commit that file, and push it before you use another clone**: `init`
in a clone that doesn't have it yet starts a second project. What the
[next section](#share-through-a-sync-server) says of worktrees and clones is true here
too.

- **Nothing else has a copy.** A lost disk loses the tasks, and what is deleted or
  overwritten by mistake is gone. So back up the whole folder yourself, with its
  `.manatomic/`, but not into `~/manatomic-hub`. A deleted folder comes back only
  from that backup: copy it to where it was.
- **Nothing leaves this machine.** There is no login, and `sync` says that there is
  nothing to sync.
- **Another machine that has the code has no tasks.** Commands there fail, say where
  the tasks are, and start no empty folder.
- **To add a server later**, run
  `manatomic tasks init --shared --server https://sync.example.com` in a checkout of the
  project. The folder and the ids stay. Then commit the changed file, log in and sync,
  as in the next section. The other clones on this machine that have used the folder
  know the server at once.
- **A server goes away only by hand.** `server: none` never replaces an address that a
  clone knows, or an old branch could end the sync.
  [`sync logout`](#log-a-machine-in-to-the-sync-server) is what stops it, for all
  projects on that server. When you added a server by mistake, write `server: none` into
  the file on every branch in use, the default branch first. Then delete what each clone
  remembers: `rm "$(git rev-parse --git-common-dir)/manatomic-project.json"`.
- **It needs a newer version than v0.20.0.** That one refuses `--server`, and its
  `init --shared` alone puts the tasks on a git branch that is pushed.

### Share through a sync server

This starts a shared project, in a repo that has no tasks yet. One that has some
[takes them along](#share-a-project-that-already-has-tasks):

```sh
manatomic tasks init --shared --server https://sync.example.com --prefix MAN
```

It makes the task folder, `~/manatomic-hub/<repo>`, and the file
`.manatomic.yml` at the top of your checkout. **Commit that file**: it tells your
other clones and machines that the tasks are shared, and where. manatomic makes no
commit itself. The file holds no secret:

```yaml
# This project's manatomic tasks are in a shared folder. Commit this file: it holds no secret.
id: "2gB-IwpNDo3uQK-YZ5A8iA"
server: "https://sync.example.com"
```

Then [log this machine in](#log-a-machine-in-to-the-sync-server), once, and
[sync](#sync-with-the-server). From then on a running hub carries the tasks between
your machines by itself, within a few seconds. **Without a hub nothing leaves this
machine until somebody runs `manatomic tasks sync`.** To stop the sync, log the
machine out.

What to know about such a project:

- Every worktree of a clone finds the folder, also one on a branch from before
  `.manatomic.yml`: the clone remembers the project in its git folder. A branch of
  somebody else that adds the file makes your whole clone a shared one when you
  check it out.
- All clones of the repo on this machine use one folder, and the hub shows them as
  one project. Settings › Task storage and `manatomic tasks config show` name the
  folder, the server and the project file. The Settings also have the last sync,
  what waits to be sent, what stays on this machine, and **Sync now**.
- On another machine a clone knows that the project is shared but doesn't have its
  tasks until the [first sync](#sync-with-the-server) there. Before that commands
  fail and say to run `manatomic tasks sync`. They never use an old copy or start
  an empty folder.
- An older version of manatomic doesn't know the file and sees a project without
  tasks. Update the CLI and the hub wherever you work on the project.
- When the folder was deleted, `manatomic tasks sync` makes it again with all that
  was synced; git never had it. [Without a server](#on-this-machine-only) it comes back
  only from a backup of your own. A sync carries deletes too, so it doesn't
  replace such a backup: keep one outside `~/manatomic-hub`. Leave the
  folder's `.manatomic/` alone, but for the copies in its `kept/`, unless a message
  says to move a file of it: it says which project the folder is and has what the last
  sync left.
- When the server gets another address, change `server` in `.manatomic.yml` on the
  default branch: the file in the main checkout counts, but `none` there
  [ends no sync](#on-this-machine-only). Never change `id`. A file
  with a missing or wrong key makes commands fail, and they name the file and the
  key.

To stop sharing, put the tasks into the code again. Stop the hub (`manatomic tasks hub
autostart off` when it starts at login), and let no agent work on the project
until you are done: as long as one checkout of a clone has `.manatomic.yml`, any
command in that clone shares the project again. A project
[on this machine only](#on-this-machine-only) goes back in the same way, without the
syncs. Run `manatomic tasks sync` on each machine that has the tasks, so that the
server has all of them. Then choose one machine and run it there once more. On that
one, in the main checkout, on the default branch, with its latest commits and with
`.manatomic.yml` committed:

```sh
tasks=$(cd manatomic && pwd -P) &&
rm manatomic &&
cp -R "$tasks" manatomic &&
rm -r manatomic/.manatomic &&
git rm --quiet .manatomic.yml &&
git add manatomic &&
git commit --quiet -m "chore: move the tasks back" -- .manatomic.yml manatomic &&
git push origin HEAD
```

A line that fails stops the rest: solve what it says, and go on from that line.
Without a remote, leave out the last one. Then delete `shared:` from the
`config.yml` in the checkout, and commit that.

In every other checkout (`git worktree list` names them) and every other clone, on
every machine, delete the link with `rm manatomic`, without a slash at the end,
and get the default branch, which takes `.manatomic.yml` away there too. Once none
of a clone's checkouts has the file, delete what the clone remembers:

```sh
rm "$(git rev-parse --git-common-dir)/manatomic-project.json"
```

`manatomic tasks config show` then prints no `shared: yes` in any checkout. When
it still does, look for a checkout that has the file or the link, delete it there,
and delete the clone's note again. At the end, on each machine, move the task
folder out of `~/manatomic-hub`, keep it as a backup, and start the hub
again. The copy on the server stays there. When you later check out a branch that
still has `.manatomic.yml`, commands fail in the whole clone and say to run
`manatomic tasks sync`, or without a server to put the folder back from a backup.
Don't: that brings the old tasks back. Delete the file on that branch, and the
clone's note once more.

### Share a project that already has tasks

Go to the checkout whose tasks are the right ones, usually the main one with the
latest commits of the default branch, and leave out `--prefix`: the tasks have one.

```sh
manatomic tasks init --shared --server https://sync.example.com
manatomic tasks init --shared --server https://sync.example.com --root backlog    # when the folder isn't called manatomic
```

For a folder [on this machine only](#on-this-machine-only), write `none` in place of
the address.

The copy in that checkout becomes the shared folder, with every edit that isn't
committed yet. A folder that `--root` names has to be right at the top of the
checkout, and the link in each checkout then has its name.

**Nothing in the repo is deleted, staged or committed.** The files are copied, and
`.manatomic.yml` is the only new one. From then on every command in every worktree
uses the shared folder. A command that began before that and writes after it, such
as a long `task verify`, writes nothing and fails with `locked`: run it again. When
`init` fails or is stopped, the project stays as it was.

- **What is copied** is what git tracks in the folder, and new files that git
  doesn't ignore. `init` names each file that it leaves behind, with the reason:
  git ignores it, a name starts with a dot or can't be used on every machine
  (`a\b.png`), it is a symbolic link or a git repo of its own, it is larger than
  50 MB, or this disk has only one file for two names that git knows (`A.md` and
  `a.md`). These stay in the old folder.
- **Other branches and worktrees are not merged.** `init` names each one, also of
  `origin` as last fetched, that has a version of a file which this checkout never
  had, with its tasks. A branch that is only behind isn't named. They stay as they
  are; `git show <branch>:manatomic/<file>` shows a file of one. A version that is
  only staged is named as that: the steps below drop it. Stashes aren't looked at,
  nor a branch from before the folder got its name. A worktree that isn't where git
  has it, or can't be read, gets a warning: look there yourself.
- It changes nothing and says why when git ignores the whole folder, a sparse
  checkout leaves out a part of it, a merge isn't finished there, a folder in it
  can't be opened, its `config.yml` can't be read, or two files have one id. When the
  tasks are in a folder with another name, it asks for `--root`.

What is left to do comes last, with the commands for your project:

1. Log this machine in, and run `manatomic tasks sync`. A running hub that has the
   project does the sync by itself. Until then only this machine has the tasks as
   they are now. Without a server this step isn't there: back up the shared folder
   instead.
2. Take the old folder out of the code: move it to
   `~/.manatomic/backups/<repo>-<time>/`, commit that with `.manatomic.yml` on the
   default branch, and push it. Your other clones and machines go on to use their old
   folder until they get `.manatomic.yml`, and without a server the other machines have
   no tasks from then on. Don't run `git rm --cached` before that
   commit: a running hub would put the link in the folder's place, and the commit
   would take every file in again. The folder is moved and not deleted, since what `init` left behind is
   nowhere else. Look through it before you delete it.
3. Do the same on each other branch when you work on it again, before you merge or
   rebase it, but without `.manatomic.yml`, which comes from the default branch. Until
   then its old folder stays, and no command uses it.

- **Before you commit step 2**, look for code, tests and CI steps that read files in
  the old folder. They don't find them any more: a fresh checkout has neither the
  folder nor the link.
- **Restart the agent sessions that were running.** They can still write to the old
  folder by its path, and then only the backup has it.
- **A rebase of a branch that has commits of tasks** stops at each commit that changed
  one, with `CONFLICT (modify/delete)`. After step 3 the backup has what the branch had
  there, so solve what is in conflict in the code and run
  `[ ! -L manatomic ] && git rm -r -f manatomic && git rebase --continue`. Only
  at such a stop use `-f`, and never on the link: that deletes the tasks in the shared
  folder. When the rebase is done, `git ls-tree -r --name-only HEAD manatomic` has to print nothing: a
  branch that only added tasks is rebased without a stop, and would bring them back into
  the code. If it prints files, do step 3 there again. A merge of the default branch
  needs none of this.
- **A folder whose name starts with a dot**, such as `.tasks`, can't move under that
  name, since the link would have it. Rename it on the default branch first, with
  `git mv .tasks manatomic`, and commit that.

### Move a project from the tasks branch

Versions 0.18 to 0.20 could share a project's tasks through the git branch
`manatomic-tasks`. This version can't: in such a project every command that uses
tasks fails with `tasks-branch`, the hub shows the project as not available, and
nothing is changed. All the tasks are still there. These steps take them to a
[sync server](#share-through-a-sync-server). It also works
[without one](#on-this-machine-only), as the end of this section says.

- Somebody may have done it on another machine. Get the latest commits of the
  default branch first: when `.manatomic.yml` is among its files, only step 5 is
  left for you.
- Update manatomic and its hub on every machine. An older hub would push the branch
  again.
- Nobody, and no agent, may work on the tasks until step 3 is done: stop the
  sessions, and close the editors that have a task open.
- A line that fails stops the rest of its block, and nothing is lost. Solve what it
  says, and go on from that line, in the same terminal. Without a git remote, leave
  out the lines with `fetch`, `pull` and `push`. When your remote isn't called
  `origin`, write its name.

**1. When more than one clone or machine has the tasks**, send what each of them
has, with the last version that knows the branch. A `git fetch` isn't enough: it
brings nothing into the task folder, and sends nothing from it. Run this in each
clone, last in the one that you go on in:

```sh
bin=$(mktemp -d) &&
curl -fsSL https://github.com/manatomic/md-tasks-releases/releases/download/v0.20.0/install.sh |
  MANATOMIC_VERSION=v0.20.0 MANATOMIC_INSTALL_DIR="$bin" bash &&
"$bin/manatomic" tasks sync
```

The old version is only in that new folder. Your own `manatomic` and the hub stay as
they are, so ignore what it says about your `PATH`.

**2. In one clone**, in its main checkout and on the default branch, take the tasks
off the branch. When the link to them has another name than `manatomic`
(`shared.link` in the task folder's `config.yml`), change it in the first line, and
only there. A link in a subfolder, such as `apps/web/manatomic`, can't stay there:
`init` takes a folder only from the top of the checkout, so the tasks go there under
the last part of the name.

```sh
link=manatomic
folder=${link##*/}
old=manatomic-tasks-old-$(date +%Y%m%d-%H%M%S)
tasks=$(git for-each-ref --format='%(worktreepath)' refs/heads/manatomic-tasks)
cd "$(git rev-parse --show-toplevel)" &&
git pull --ff-only &&
! ls .manatomic.yml 2>/dev/null &&
ls "$tasks/config.yml" &&
git -C "$tasks" -c core.sparseCheckout=false pull --ff-only origin manatomic-tasks &&
for one in manatomic "$link" "$folder"; do [ ! -L "$one" ] || rm "$one"; done &&
mkdir "$folder" &&
cp -Rp "$tasks/." "$folder" &&
rm "$folder/.git" &&
diff -r -x .git "$tasks" "$folder" &&
git push origin --delete manatomic-tasks &&
git update-ref -d refs/remotes/origin/manatomic-tasks &&
git branch -m manatomic-tasks "$old" &&
git worktree remove --force "$tasks"
```

The tasks are then in a plain folder in the checkout, with every edit that wasn't
committed, and the branch is still there under another name. Until the last line the
task folder has everything too, so a block that stopped can be pasted again, also in
a new terminal. When it stops at

- **`.manatomic.yml`**, which it prints: the project has moved already. Go to step
  5.
- **`/config.yml`: No such file**: no folder is on the branch here.
  `git worktree list` and `git branch` say why:
  - `git branch` has a `manatomic-tasks-old-…`, and the tasks are in a folder in the
    checkout: an earlier paste got this far. When a folder is still on that branch,
    run the last line for it, `git worktree remove --force <that folder>`. Go on
    with step 3.
  - A folder in `~/manatomic-hub` is on another branch, or on none: that is
    the task folder, and it can have edits that the branch lacks. Run
    `git -C <that folder> switch manatomic-tasks`, merge what was committed on the
    other branch, and paste the whole block again.
  - Neither: this clone has only the branch, here or on the remote. Check it out as
    below, and paste the whole block again.
- **the second `pull`**: the remote has something that this folder doesn't. Do step
  1 here, also when this is the only clone, and go on. When it can't find the branch
  there, there are three reasons:
  - The tasks are in a folder in the checkout already: an earlier paste here deleted
    the branch there. Delete the copy with `rm -r "$folder"`, and go on from
    `mkdir`, without the line with `push`.
  - Somebody is taking these steps in another clone: ask, wait for their
    `.manatomic.yml`, and go to step 5.
  - The branch was never pushed: leave out this line and the one with `push`.
- **`mkdir`**: a folder with this name is in the way: the copy that an earlier paste
  made, or old tasks in the code. Look what only it has with
  `diff -r "$tasks" "$folder"`. Take it out with `rm -r "$folder"`, or with
  `git rm -r "$folder"` and a commit when git has it, and go on.
- **`diff`**: somebody wrote in the task folder just now. Delete the copy with
  `rm -r "$folder"`, and go on from `mkdir`.

A clone without a task folder checks the branch out first:

```sh
git fetch origin manatomic-tasks:refs/remotes/origin/manatomic-tasks &&
git worktree prune &&
{ git show-ref --quiet --verify refs/heads/manatomic-tasks ||
  git branch --no-track manatomic-tasks refs/remotes/origin/manatomic-tasks; } &&
git -c core.autocrlf=false -c core.sparseCheckout=false worktree add "$(mktemp -d)/tasks" manatomic-tasks
```

**3. Share the project** through your server. In a new terminal, first set `folder`
to the name of the folder with the tasks, and for step 4 `old` to the branch that
`git branch` has as `manatomic-tasks-old-…`:

```sh
manatomic tasks init --shared --server https://sync.example.com --root "$folder"
```

This is
[the move of a project that has its tasks in the checkout](#share-a-project-that-already-has-tasks).
Do what it prints, in that order: log in, sync, and take the folder out of the
checkout with the commit of `.manatomic.yml`. Look at the files that it names as not
copied. The code's own ignore rules count now, so a `*.log` or `docs/` in its
`.gitignore` leaves such files of the tasks behind, where the branch had them. The
folder's own `.gitignore` always stays behind: a sync server's project doesn't use
one. Push the commit, so that the other clones get the file.

**4. Only after that sync** can the branch that you renamed go. Until then nothing
but this disk has your tasks. It also has their history: keep it if you want that.

```sh
manatomic tasks sync &&
git branch -D "$old"
```

**5. In every other clone**, on every machine, once `.manatomic.yml` is on the
default branch. Log the machine in first
(`manatomic tasks sync login --server https://sync.example.com`):

```sh
tasks=$(git for-each-ref --format='%(worktreepath)' refs/heads/manatomic-tasks)
git pull --ff-only &&
ls .manatomic.yml &&
git update-ref -d refs/remotes/origin/manatomic-tasks &&
ls "$tasks/config.yml" &&
! git -C "$tasks" ls-files --others --exclude-per-directory=.gitignore | grep . &&
git worktree remove "$tasks" &&
git branch -m manatomic-tasks "manatomic-tasks-old-$(date +%Y%m%d-%H%M%S)" &&
manatomic tasks sync
```

Never do step 2 or 3 there: that would make a second project. A clone that never had
a task folder leaves out the lines with `$tasks` and the one with `branch -m`. When
it stops at

- **`/config.yml`: No such file**, although there is a task folder: that one is on
  another branch, or on none. Put it back as in step 2, and paste the whole block
  again.
- **names of files**, or **`git worktree remove`**: the folder has files or edits
  that step 1 didn't send. The names can be of files that your own ignore rules
  hide, or that were too large for step 1. Copy what you need to another place, add
  `--force`, go on from `git worktree remove`, and put it into the task folder again
  after the sync.

What was written there after step 1 and committed is on the branch that was renamed,
and not on the server.

**Without a sync server** there are two ways. For a folder
[on this machine only](#on-this-machine-only), write `none` in place of the address in
step 3. There is no login and no sync then, so in step 4 run only
`git branch -D "$old"`, once you have a backup. In another clone on this machine, the
last line of step 5 then says that there is nothing to sync, which is right. Other
machines have no tasks after step 5.

Or the tasks can travel with the code again. After step 2,
delete `shared:` from the `config.yml` in the new folder, commit the folder and push
it, in place of steps 3 and 4:
`git add manatomic && git commit -m "chore: move the tasks back"`. Once it is on the
default branch, do step 5 in the other clones without `ls .manatomic.yml &&`; its
last line then says `not-shared`, which is right. Delete the link in each checkout
that still has one, with `rm manatomic`, without a slash at the end.

### Log a machine in to the sync server

All your projects on one server have their task files in one place there, your
tasks vault, and a login key opens it. You make both once, and give the key once
to each further machine. The login itself moves no tasks. A running hub
[syncs](#sync-with-the-server) its projects on that server right after it, and
`manatomic tasks sync` does it without a hub.

Make the vault once per server, in a terminal. It asks for a setup code, which
the server's owner makes with `manatomic-notes-server setup-code`; a code works
once and for a short time:

```
$ manatomic tasks sync setup --server https://sync.example.com
manatomic tasks: a new tasks vault needs a setup code from the server's owner; `manatomic-notes-server setup-code` on the server prints one, which works once
Setup code for https://sync.example.com:
The tasks vault on https://sync.example.com is ready. This is its login key:

manatomic-key-1.<YOUR LOGIN KEY>

Keep it in your password manager; this is the only time it is shown. Whoever has it can read and change all your tasks, and a lost key can't be made again. On each further machine, run `manatomic tasks sync login --server https://sync.example.com` and paste it there.
This machine is logged in to https://sync.example.com.
```

On each further machine, paste the login key once:

```
$ manatomic tasks sync login --server https://sync.example.com
Login key for https://sync.example.com:
logged in to https://sync.example.com
```

And later:

```sh
manatomic tasks sync logins                                      # the servers this machine is logged in to
manatomic tasks sync logout --server https://sync.example.com    # deletes the key on this machine
```

- **Keep the key safe.** This version can't replace one that is lost or that
  somebody else has seen. The code and the key don't show while you paste them.
  Never write the key into a command or give it to an agent: `sync login` asks for
  it, or reads it from a pipe, such as your password manager's own command. Only
  `sync setup` prints a key; every other command prints `<login key>` in its place.
- `--server` can be left out in a checkout of a project that is on a server. The
  address is the one that the server's owner gives out: under another name for the
  same server the login is refused.
- The key is kept in `sync-logins.json` beside `hub.yml` (`~/.config/manatomic/` on
  macOS and Linux), which only you can open. On Windows it is as private as your
  profile folder. Programs that run as you can read it, agents too.
- A setup that was cut off, say by a broken connection, isn't lost: run `sync
  setup` again, which goes on from there and shows the key.
- After `sync logout` the task files stay, and the key still works on other
  machines. You need it to log in here again, so check first that your password
  manager has it. The hub stops syncing all projects on that server until the next
  login.
- An `http` address of another machine gets a warning: everybody on the way there
  can read the session token and the task files.

### Sync with the server

```
$ manatomic tasks sync
synced with https://sync.example.com: 2 files sent, 3 brought
renumbered: MAN-2 is now MAN-3: Dark mode (another machine had used MAN-2 for Export as CSV)
  docs/notes.md:3 still says MAN-2, look if it means MAN-3
```

This sends what changed in the task folder and brings what your other machines
sent.

**While a hub runs, nobody has to run it.** The hub syncs its projects by itself:

- It sends a change 5 seconds after the last one, and after a minute at the latest.
  The server tells it when another machine sent something, so a change shows on your
  other machines within a few seconds, also on a page that is open there.
- It catches up when it starts, when a lost connection is back and when the Mac
  wakes up. Behind a proxy that has to be used it finds what others sent every 15
  minutes.
- When it can't sync, the project's card and a banner say so. The banner also says
  what to do, and Settings › Task storage has all of it: why, how many files wait and
  what to do. It goes on by itself after that, also once you have logged in from a
  terminal, within half a minute. A login key that the server refuses is tried again
  every 15 minutes, and soon after a change. With the key of another vault it waits
  for another login, or, when the server was set up anew, for the command in the
  message.
- `sync` still works meanwhile: the two take turns. The hub's log names new ids, the
  values that lost, the files that are left out and where the copies of deleted ones
  are, as `sync` does. It also says when the syncs of a project fail, and when they
  work again.
- A page that is open on a task when a sync gives that task a new id shows a line with
  the new one.

**Without a hub nothing leaves this machine until somebody runs the command**: the
other commands only write in the folder here. So run it when you stop working, and
again before you go on at another machine. The same goes for a project that the hub
doesn't have, which `manatomic tasks hub add` changes.

**On a new machine**, clone the code, log in, and run it in the clone, also with a
hub. This first sync makes the task folder and gets the tasks, and `manatomic tasks
hub add` puts the project in the hub:

```
$ manatomic tasks sync
manatomic tasks: set up this project's shared task folder: /Users/ana/manatomic-hub/app
synced with https://sync.example.com: 0 files sent, 2 brought
```

No command uses the folder before it is whole. When the first sync was stopped, run
it again, and it goes on. When it says that your tasks vault doesn't have the
project, sync first on the machine that has the tasks, or look whether this one has
the login key of another vault.

- When two machines changed the same text, both versions are kept and you pick one
  in the hub. When both made a task with the same id, the one that was synced first
  keeps it. The other one gets a new id, `sync` or the hub's log lists the lines that
  still say the old one, and for a day a command that uses the old id, also for an epic,
  a parent or a related task, is refused and names each task that had it. A further machine that had the task under its old id gets the new
  one with its next sync, with the files and mentions that it hadn't sent yet for that
  task, and refuses the old id for a day too. Where a text can mean either task,
  `sync` or the hub's log names the line. A text that names a decision by its old id
  stays as it is, and `sync` names the line. `sync` also names a recording over 50 MB of
  a task that got a new id: no sync carries that, so it stays in the folder of the old
  id until you move it.
- The id of a deleted task or decision goes to no new one, for a week after the sync
  that took it away: another machine, or an agent on it, can still be at work with it.
  When another machine's task has that id anyway, `sync` says so, `MAN-8 is Import now:
  Export, which had it, was deleted`, and the old id is refused for a day too. A new task
  also gets another id when a deleted one has left evidence or docs under its id on the
  server and this machine hadn't got those yet. Where they are in the folder already, the
  new task keeps the id, and they count as its own.
- When two machines moved one doc or picture to different places, it is in both
  afterwards, and `sync` says so.
- An editor that still has a task open when that is archived or gets another id saves
  under the old name. No sync knows how old that text is, so it becomes a new task, for
  everyone. While another file has the old id, each later save becomes one more. So
  close the old file first.
- When two machines changed the same setting, or the same field of a doc or decision,
  the later value counts. `sync` or the hub's log names the one that lost, for example
  `decided: config.yml: name: kept "Shop", not "Store"`. A task has that in its log.
- `brought` counts every file that the sync wrote or deleted here, so also your own
  ones that got a new id or were merged.
- **These stay on this machine**: files and folders whose name starts with a dot,
  links, git repos in the folder and files over 50 MB. `sync` names each one, with
  the reason. A `.gitignore` in the folder does nothing: the files that it names
  are sent too. The other way round, a file of the server that can't be written here,
  such as a locked one, is named too, and the next sync tries again.
- The server has the files readable, not encrypted: whoever runs it can read your
  tasks.
- **To get back what a sync took away**, look in `.manatomic/kept/` of the task folder.
  Before a sync replaces or deletes a file here, it puts a copy of it there, in a folder
  named after the time of the sync (UTC). When it deleted files, it says so: `deleted
  here: 1 file; copies for 30 days in <folder>`. In the task folder,
  `cp ".manatomic/kept/<time>/tasks/MAN-8 - Login form.md" tasks/` brings one back, and the
  next sync sends it to your other machines. A folder goes with its last file: when the
  one that the file was in is gone, make it first with `mkdir -p`.
  - When the task is still there under another name, since it was archived, moved or got
    another title, copy it over that file. Under its old name it becomes a second task
    with a new id. When it got a new id, also set the `id:` line in it to that one, and
    the id in its links to its own files, such as `docs/shots/MAN-8/`.
  - Use `cp` and not `mv`: a moved file keeps its old time, so a later edit of it wins.
  - What you, an editor or a command deleted or wrote over has no copy on this machine.
    Look on another one that had the file: its next sync makes one.
  - The copies are only on the machine where a sync took the file away. They go after 30
    days, or before that when those of a project take more than 1 GB. A sync that only
    replaced files, or that failed, doesn't tell of its copies: look in the newest
    folders.
  - **A secret that you delete stays in the copies** of each sync that replaced or
    deleted the file, on every machine that had it. To get rid of it, sync each
    machine first, since the sync that brings the delete makes one more copy. Then delete
    there each file that `grep -rlF -- '<the secret>' .manatomic/kept/` names, or all of
    `.manatomic/kept/`. The sync server keeps old versions too, for a year.
- **When the server was put back to an older backup**, the next sync on each machine
  sends again what it lost, and says so. Each text that changed since the backup may
  have two versions to pick from then: the later one is in place, which is mostly this
  machine's, and the other one is mostly the older one of the backup. One that is from
  a machine can be the newest, so look at both. What was deleted, moved or given
  another id since the backup can be there again, also beside the new one. A doc that
  was only moved is back in its old place and not in the new one. A project that is
  newer than the backup isn't sent again by itself: `sync` and the hub name the
  commands that do it, and one machine is enough.
- You and your agents can go on while a sync runs. One that was stopped halfway is
  finished by the next command that writes, or by the next sync.

`manatomic tasks sync --status` asks no server. It shows how many files wait to be
sent, what stays here, the last sync and the last error:

```
$ manatomic tasks sync --status
server: https://sync.example.com
folder: /Users/ana/manatomic-hub/app
logged in: yes
waiting to be sent: 1 file
left out: .gitignore (files whose name starts with a dot stay on this machine)
left out: docs/link.md (a symbolic link)
left out: docs/walk.mov (larger than 50 MB)
a .gitignore does nothing here: a sync also sends the files that it names
last sync: 2026-12-26T18:11:31.332Z
last error: none
```

A login that the server refused, the key of another vault, or a folder that another
program keeps locked isn't in `last error`. When files go on waiting, run `sync`, which
says why.

When a sync fails, no file is lost, and the next one goes on. The message says what
to do, and with `--json` the error has one of these codes (exit code 1):

- `not-logged-in`: this machine has no login key for the server, or its `sync
  setup` isn't finished.
- `login-refused`: the server doesn't accept this machine's key. Run `sync logout`,
  then `sync login` with the right one.
- `offline`: the server gave no answer. The next sync sends what you wrote.
- `locked`: another program writes in the folder, or syncs it. Run it again.
- `read-only`: a sandbox. Run it in a normal terminal.
- `sync-failed`: anything else. When it says that this machine has the key of another
  vault, nothing was changed on either side: run `sync logout`, then `sync login` with
  the right one. When a clone's first sync says that your vault doesn't have the
  project, it can be the wrong key too, or no machine has sent the project yet.

## Agent skills and hooks (Claude Code and Copilot plugin)

This repo is also a [Claude Code](https://claude.com/claude-code) plugin
marketplace. The `md-tasks` plugin ships agent skills for the CLI and hooks
that report each agent session to the hub, versioned with the release that
published them:

```sh
claude plugin marketplace add manatomic/md-tasks-releases
claude plugin install md-tasks@manatomic
```

(Or run `/plugin install md-tasks@manatomic` from inside a Claude Code
session after adding the marketplace.) GitHub Copilot installs the same
plugin:

```sh
copilot plugin marketplace add manatomic/md-tasks-releases
copilot plugin install md-tasks@manatomic
```

Skills:

- `md-tasks:cli` — full CLI reference: every command, field semantics, verify
  evidence, plan approval, fingerprints/conflicts, and known gaps with
  workarounds. Also auto-triggers when an agent works in a repo with a
  manatomic data root.
- `md-tasks:migrate-from-backlog` — one-shot, verified migration of a
  [backlog.md](https://backlog.md) data root (`backlog/`) into a manatomic
  data root: ids, epics, acceptance criteria, comments-to-decision-log and
  docs, with `backlog/` removed only after the result checks out.

Hooks: the plugin's Claude Code and Copilot hooks tell `manatomic tasks hub`
when a session starts, works, waits on a permission, stops and ends — in
Claude desktop, a terminal, the Copilot app, the Copilot CLI or a Herdr tab —
and which task it works on (the last `/flow:<phase> <ID>` in a prompt, unless
it is inside a closed fenced code block, else a task id in the branch). Inside a [Herdr](https://herdr.dev) terminal the hook
also sends that terminal's address (`HC_TERMINAL_ID`), so the hub can show
its attach command and paste notes from the web UI into it. Each hook runs `manatomic agents hook`, which posts a few
fields of the hook's JSON to the hub (found through `hub.json` in your hub
folder, else port 4500) with a 1 s timeout, prints nothing and always exits
0, so the agent never waits on manatomic or sees an error when the hub is
down. A missing `manatomic`, or one older than the hooks, makes them do
nothing. Install the plugin with a `manatomic` release that has the `agents`
tool.

Without the plugin, install the hooks for your user instead (not both:
every event would be reported twice):

```sh
manatomic agents hooks install --agent claude     # merged into ~/.claude/settings.json
manatomic agents hooks install --agent copilot    # ~/.copilot/hooks/manatomic.json
manatomic agents hooks status                     # installed? and the hub's last hook per agent
manatomic agents hooks uninstall --agent claude   # removes only these hooks
```

`install` keeps every other setting and hook, is safe to repeat, and refuses
a `settings.json` it cannot read. Run it from the installed `manatomic`: the
hooks name it by its full path. The Copilot app runs only plugin and
repository hooks, so it needs the plugin.

The `docs/` folder carries the published documentation:
[manatomic file format](docs/manatomic-file-format.md), the spec for the
markdown/YAML files under a data root.

## Release assets

| Asset | Description |
| --- | --- |
| `manatomic-darwin-arm64` | macOS, Apple Silicon |
| `manatomic-darwin-x64` | macOS, Intel |
| `manatomic-linux-arm64` | Linux, ARM64 |
| `manatomic-linux-x64` | Linux, x86-64 |
| `manatomic-windows-x64.exe` | Windows, x86-64 |
| `SHA256SUMS.txt` | checksums for the binaries above |
| `Manatomic-Hub-<version>-arm64.dmg` | the Mac app, Apple Silicon |
| `Manatomic-Hub-<version>-arm64.app.tar.gz`, its `.sig` and `latest.json` | what the app updates itself from |
| `install.sh` | the install script, pinned to that release |

To verify a download against the checksums:

```sh
curl -fsSLO https://github.com/manatomic/md-tasks-releases/releases/latest/download/SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
```

## Issues

Bug reports and feature requests are welcome in
[Issues](https://github.com/manatomic/md-tasks-releases/issues).
