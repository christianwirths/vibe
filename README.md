# vibe

A one-command tmux session manager for a multi-login-node HPC cluster (UBELIX),
plus `vibe mon`: a live terminal dashboard for your Claude Code agents and SLURM jobs.

Built for the workflow where you run several long-lived Claude Code (or other) sessions
on a cluster whose login nodes share `$HOME` but are separate machines.

## The problem it solves

UBELIX has several login nodes (`submit01` .. `submit04`, ...) that share `/storage/homefs`
but are distinct hosts. A tmux session started on one node is invisible from another, and
which node you land on at login is not under your control. `vibe` pins all your sessions to a
single **home node** and transparently SSH-hops there for every command, so `vibe`,
`vibe --ls`, `vibe --kill`, etc. behave identically from any login node. One node holds the
truth; the wrapper hides the hop.

## Install

```bash
git clone https://github.com/christianwirths/vibe.git ~/vibe
ln -sfn ~/vibe/vibe   ~/.local/bin/vibe      # must be on your PATH
# ~/.local/bin is on PATH by default on UBELIX; otherwise add it in ~/.bashrc
```

Requirements: `bash`, `tmux`, `ssh` with passwordless keys **between the login nodes**,
and `python3` (only for `vibe mon`; standard library only, no pip installs).

## Configure

Edit the top of `vibe`:

```bash
HOME_SHORT="submit03"     # the node that holds all sessions; "" = current node, no hopping
```

The full hostname is built from `HOME_SHORT` plus the domain the cluster currently
advertises (`hostname -f`), so a login-node domain rename does not strand your sessions.

## Usage

```
vibe [tool] [label] [args...]
```

- `vibe`                     pick/create a `work` session (plain shell)
- `vibe claude myproject`    attach or create `claude-myproject`, running `claude`
- `vibe claude Paper -R id`  pass extra args to the tool (here `claude -R id`)
- `vibe --ls`   / `-l`       list sessions on the home node
- `vibe --kill NAME` / `-k`  kill a session
- `vibe --rename OLD LBL`/`-r` rename (keeps the `tool-` prefix)
- `vibe --revive NAME`       reopen the tool in a pane where it died (see below)
- `vibe --restore`           rebuild sessions lost with the tmux server, reopen ended Claude panes (see below)
- `vibe mon`                 live agent + job monitor (see below)

Sessions are named `<tool>-<label>` (or `<tool>-<n>` when unnamed). Attaching uses
`tmux attach -d` so you never get two differently-sized clients garbling the redraw.

## When the tool crashes

If the shared filesystem drops out under a login node, every program run from
`/storage` (the Claude Code binary included) dies with `Bus error` (SIGBUS), and the
pane is left with the tty in raw mode, the cursor hidden and mouse reporting on. It looks
dead even though the shell behind it still runs.

A pane started by `vibe` catches this: when the tool is killed by a signal it resets the
terminal modes, prints which signal, and waits. Press Enter to reopen it in the same
folder: Claude with the conversation the pane ran last (from the session record, below),
else the resume picker (`claude --resume`, `codex resume`; other tools are rerun as they
were); or `s` + Enter for a plain shell. A normal exit (or Ctrl-C) drops to a shell as
before. It never uses `--continue`, because several sessions often share one project
folder and "the most recent conversation" may belong to another.

For a pane started before this existed, or after choosing the plain shell, run
`vibe --revive claude-myproj`: it replaces the idle pane with the same recovery loop in
the pane's folder and attaches. It refuses a pane that still has something running.

## When the node reboots or the tmux server dies

tmux keeps its sessions in the node's memory, so a reboot (or a dead tmux server) ends all
of them at once. vibe keeps a record of what ran where, in
`~/.local/state/vibe/sessions.json` on the home filesystem, which survives the reboot: for
every pane its session name, folder, tool and the Claude conversation running in it.
`vibe-state` keeps it current from three places: every `vibe` command, `vibe mon` (every
10 s), and a Claude Code `SessionStart` hook, which records the conversation whenever
Claude starts, resumes or clears (`/clear` starts a new conversation):

```json
"hooks": { "SessionStart": [ { "hooks": [ { "type": "command", "timeout": 10,
  "command": "python3 ~/vibe/vibe-state hook 2>/dev/null || true" } ] } ] }
```

(in `~/.claude/settings.json`; use the absolute path of your clone). The hook prints
nothing and always exits 0; it does nothing outside tmux or off the home node.

After such a loss, the next `vibe` command lists the lost sessions once and asks:

```
vibe: sessions lost when the tmux server stopped (noticed 12-08 16:01):
   1 claude-model              ~/projects/model           3f2a9c1e  last active 12-08 15:30
   2 claude-paper              ~/projects/paper           a71d04b2  last active 12-08 15:12
   - claude-model-2            ~/projects/model           3f2a9c1e  same conversation as claude-model
Restore? [Enter/y = all, n = not now, numbers = only these, x = forget the lost ones] (later: vibe --restore):
```

Each chosen session is rebuilt under its old name, in its folder, with
`claude --resume <its conversation>`, 4 s apart (the login node's task cap), without
switching your terminal. A conversation already open elsewhere, or listed twice, is not
reopened a second time. `vibe --restore` shows the same list any time, plus living Claude
panes whose Claude has ended (reopened in place). `vibe mon` shows `N lost sessions: vibe
--restore` in its title line while there are any. A session closed while its tmux server
keeps running is dropped from the record, so it is never offered.

## vibe mon

A compact, always-on dashboard meant to sit in a corner terminal:

- **LIMITS**  - live usage bars for Claude, the same numbers `/usage` shows: one bar per active
  limit window - 5h session, weekly (all models), and any model-scoped weekly such as `wk:Fable`
  - each with utilization and a reset countdown. Read from the `limits` array of the
  authenticated `GET /api/oauth/usage` endpoint using your OAuth token in
  `~/.claude/.credentials.json` (sent only to Anthropic's own API; `skip_spend=1`, so the read is
  free), refreshed by a background thread (default every 120s, `VIBE_USAGE_EVERY`; the endpoint
  is itself rate-limited, so poll gently) so the UI never blocks. All monitors share one cache,
  `~/.cache/vibe/usage.json` (lock-guarded), so several `vibe mon` windows on any node cost one
  request per interval between them and a new window shows bars at once. A bar turns yellow
  past 70% and red past 90%. On a transient failure it keeps the last-known bars with a `stale`
  note and backs off before retrying (honouring the server's `Retry-After` on HTTP 429, else
  300s; the countdown is shown), rather than blanking. Delete the cache file to force a
  refetch. If it never succeeds (offline, token expired - open a Claude session to refresh it -
  or the *undocumented* endpoint changes in a future CLI release) it falls back to throttle
  state parsed from the transcripts. Override with
  `VIBE_USAGE_URL`. A `codex` row is stubbed for a future Codex CLI.
- **AGENTS**  - every live Claude Code session on the home node: its label, idle time, what it
  is doing right now (tool call / thinking / writing), git branch, and its **context-window
  fill** (`ctx`: the prompt size of the last turn and the % of the window it fills). The window
  is chosen adaptively per session (200k, or 1M once a session exceeds 200k); set
  `VIBE_CTX_WINDOW` to pin it. The fill turns yellow past 70% and red past 85%. The idle timer is
  coloured by proximity to the prompt-cache TTL (`VIBE_CACHE_TTL`, default 3600s): green `*`
  active, grey fresh, yellow past 60%, red past 85% and `!` once idle exceeds the TTL (context is
  then likely decached, so the next turn pays a full cache miss). A session without a recorded
  tmux name is labelled by the tmux pane it runs in, else by its project folder.
- **TASKS**   - the per-user cap of the node's cgroup (`user-<uid>.slice`; on UBELIX submit nodes
  750 tasks and 25 GiB) and who uses it. **Every thread counts as a task.** At the cap no thread
  can start, and every Claude session on the node aborts at once ("Aborted (core dumped)"). Your
  processes are grouped by name: a Claude session together with its tool shells and background
  monitors (named like AGENTS), a tmux pane, or a top-level process tree named after its heaviest
  program (`train.py`, `vscode-server`) or its script (`watch_jobs.sh`), with the
  folder it runs in. Each group shows tasks and RSS. **Orphaned bg** are Claude background shells
  whose session died, which still hold tasks; the panel prints the `kill -- -PID` that removes
  each whole tree. The bar turns yellow past 65% and red past 85%, and a cap hit or OOM kill
  since the monitor started is shown in red.
- **THROUGHPUT** - recent output-token rate, a *relative* activity signal (see LIMITS for why
  it is not the official rate-limit percentage).
- **SLURM**   - your running and pending jobs (`squeue`), with node and elapsed time; jobs in
  other states (completing, configuring, ...) are listed too. If `squeue` fails, the panel shows
  its error instead of an empty list.
- **NODES**   - reachability of the login nodes and whether the home-node anchor resolves.

```bash
vibe mon              # default 3s refresh
vibe mon 5            # 5s refresh
VIBE_NODES="submit01 submit02 submit03 submit04" vibe mon   # override the node list
```

The panels auto-arrange into 1-3 equal-width columns to fill the terminal width (balanced,
shortest-column first); make the window wider and they reflow into more columns, narrower and
they stack. When the dashboard is taller than the window it scrolls: arrows or `j`/`k` by a
row, PgUp/PgDn or Space by a page, `g`/`G` to the top/bottom, or the mouse wheel; the title
line stays put and the bottom row shows the position. The wheel needs mouse reporting (tmux
would otherwise take it for its copy mode), so hold Shift to select text, or press `m` to
toggle the mouse off (`VIBE_MON_MOUSE=0` starts with it off). Quit with `q` or `Ctrl-C`.

## How the home-node model works

Every invocation checks `hostname -f` against the home node. If they differ and the home
node is reachable, `vibe` re-`exec`s itself there over `ssh` (a tty for interactive flows,
quiet for read-only subcommands). All `tmux` operations then run on the home node. If the
home node is unreachable it falls back to the local node with a warning (which is also the
signal that a domain rename or outage has broken the anchor).

## License

MIT
