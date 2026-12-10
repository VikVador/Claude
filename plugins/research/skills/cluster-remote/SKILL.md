---
name: cluster-remote
description: "Use to start, check, list, reattach, restart, stop or repair my Claude Code sessions kept alive in tmux on a cluster login node or any machine and reached through Remote Control (claude.ai/code, the Claude app), also when one is unreachable or says 'not running' because it runs on another node; after a plugin update, to load it in every session; to install the setup on a new machine. Gives the commands and the checks. Not for git remotes or plain SSH work."
---

```text
     ┌───────┐
     │ ◉   ◉ │       C   L   A   U   D   E
     │   ▿   │
     └─┬───┬─┘       Cluster remote: keep Claude Code running on a
     ┌─┴───┴─┐       remote machine, driven from anywhere.
     │ ▓▓▓▓▓ │
     └─┘   └─┘
```

# CLUSTER REMOTE

Claude Code runs on a distant machine (the login node of a cluster, or any machine with tmux) inside tmux, and stays
reachable through its **Remote Control** from https://claude.ai/code or the Claude app, on a computer or a phone. The
principle: **one session per project folder, on one node**, started by me in my own terminal, checked and restarted
by you. Nothing in the script is tied to a cluster: the node is its hostname, the rest is in `$HOME`.

| File                          | Use                                                                 | When                         |
| ----------------------------- | ------------------------------------------------------------------- | ---------------------------- |
| `scripts/claude-remote`       | installed as `~/bin/claude-remote`: **Run** all but `start`, `resume` | check, restart, update (§ 1) |
| `references/install.md`       | **Read**                                                            | only to install, or a script changed |

Related: the `cluster-lucia` and `cluster-torch` skills for the rules of their login nodes.

**Contents**

0. In short
1. What you do
2. Commands
3. How it works
4. How long it stays open
5. Requirements

---

## 0. IN SHORT

1. **Never `start` or `resume` yourself**: both end with `tmux attach`, which fails in your Bash. Give me
   `cd <project folder> && claude-remote` to paste in my own terminal on the login node (§ 1). `restart`, `list` and
   `update` attach to nothing: you run them, never in a folder where your own session works.
2. **Check with `claude-remote status`** from the project folder, or `claude-remote list` for every session of the
   node: they change nothing.
3. **One session per project folder**: run `claude-remote` from each folder to work on several projects at once,
   but never give work to the remote session of a folder and to a local one in the same folder.
4. **tmux is per node**: check, attach or stop a session only on the node where it runs, which `claude-remote status`
   names; starting on another node makes a **second** session.
5. **Ask me before `stop`, `restart` or `update`**: they cut the conversations in progress (`restart` and `update`
   reopen them, § 2).
6. **After a plugin update**, every running session keeps the old version: on each node where sessions run,
   `claude-remote update` (after my yes) updates the plugin, installs its new `claude-remote`, and restarts every
   session of the node, each reopening its conversation (§ 1).

---

## 1. WHAT YOU DO

| Request                   | You                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------- |
| Start a session           | check first, then give me the command for my terminal ("Start" below)                 |
| Is it running?            | run `claude-remote status` from the folder, tell me the node                          |
| Which sessions run?       | `claude-remote list`, then on each other node it names (§ 2)                          |
| Restart one, or all       | ask me, then `claude-remote restart` from the folder, or `restart --all` on the node  |
| Load a plugin update      | ask me, then "Update" below                                                           |
| Reopen a conversation     | give me `cd <project folder> && claude-remote resume <session_...>`                   |
| Reattach (watch it live)  | give me `cd <project folder> && claude-remote`, on the node of the session            |
| Stop                      | status first, ask me, then `claude-remote stop` on that node ("Stop" below)           |
| Unreachable, broken       | status, then "Repair" below                                                           |

### Start

1. Find the project folder (the one I name, otherwise the current one) and run `claude-remote status` from it.
   Running already: tell me where, nothing to start. Started on another node: see "Repair".
2. Give me, for my own terminal on the login node, `cd <project folder> && claude-remote`, and how to leave it
   running without stopping it: **Ctrl+B**, then **D**.
3. Tell me where to connect: claude.ai/code or the Claude app → **Code** → the session named after the project folder.
4. If your own session works in that folder, tell me to close it once the remote one runs (one session per folder).

### Stop

1. Run `claude-remote status` from the project folder.
2. Running on this node: ask me, then run `claude-remote stop` from the folder. If `CLAUDE_REMOTE` is `1` in your
   environment and the folder is yours, you are that session: give me the command for my terminal instead.
3. Running on another node: give me `ssh <node>`, then `cd <project folder> && claude-remote stop`.

### Update

1. Run `claude-remote list`: it names the sessions of this node and the other nodes where sessions may run.
2. Ask me, naming them, then run `claude-remote update` on this node. It runs `claude plugin marketplace update` and
   `claude plugin update` (the plugin is in `~/.claude`, shared by every node of a shared home), copies the new
   `claude-remote` of the plugin over `~/bin/claude-remote`, then `restart --all`.
3. On every other node listed: `ssh <node> "bash -lc 'claude-remote restart --all'"`.
4. About 20 s later, `claude-remote list` again, and tell me which sessions run, and the plugin version
   (`claude plugin list`).

When run from inside a remote session, `restart` and `update` go on in the background (log in
`~/.tmux/claude-remote-<node>.log`), and restart that session last: its conversation stops, then reopens.

### Repair

| Symptom                               | Cause                                   | Fix                                                    |
| ------------------------------------- | --------------------------------------- | ------------------------------------------------------ |
| "not running", another node named     | the editor reconnected to another node  | me: `ssh <node>`, then status, attach or stop there    |
| gone from the app for a few minutes   | network outage, Claude exited           | wait: the loop reattaches every 30 s                   |
| "gave up after 480 failures"          | outage longer than about 4 h            | ask me, then `claude-remote restart`                   |
| "not running", no other node named    | reboot of the node, or processes killed | ask me, then `claude-remote restart` from the folder   |
| "Claude Code CLI not found"           | no CLI in `PATH` nor in VSCode          | install the CLI (§ 5)                                  |
| Remote Control refused                | the account blocks it                   | check `~/.claude/policy-limits.json` (§ 5)             |

---

## 2. COMMANDS

| Command                | Effect                                                                                         |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| `claude-remote`        | Starts the tmux session `claude-<folder>` if needed, then attaches to it (same as `start`)     |
| `resume <session_...>` | Same, but reopens that conversation instead of a new one                                       |
| `restart [--all]`      | Restarts the session of the folder (all of the node), reopening its Remote Control; no attach  |
| `list`                 | Lists the sessions of the node with their folder and mode, and names the other nodes           |
| `status`               | Tells whether the session of the folder runs **on the current node**, or names the other nodes |
| `stop`                 | Kills the tmux session of the current folder (and Claude with it)                              |
| `update`               | Updates the plugin, installs its `claude-remote`, then `restart --all` (§ 1)                   |

| Option (environment variable) | Effect                                         | Default             |
| ----------------------------- | ---------------------------------------------- | ------------------- |
| `CLAUDE_REMOTE_MODE`          | permission mode (`default`, `plan`, `auto`, …) | `acceptEdits`       |
| `CLAUDE_REMOTE_DIR`           | working directory, its name names the session  | the current folder  |
| `CLAUDE_REMOTE_PLUGIN`        | plugin `update` installs (and its marketplace) | `research@research` |

- **The folder is the one the command runs from.** `CLAUDE_REMOTE_DIR` is for one call only
  (`CLAUDE_REMOTE_DIR=<project folder> claude-remote status`): never export it nor edit its default in the script,
  otherwise every project would share one session.
- **On another node**, through a login shell so that `PATH` finds `claude`:
  `ssh <node> "bash -lc 'claude-remote list'"` (same for `restart --all`).

---

## 3. HOW IT WORKS

| Piece          | Details                                                                                                  |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| Script         | `~/bin/claude-remote` (in `PATH`, outside any repository)                                                |
| Claude binary  | `claude` from `PATH` (standalone CLI in `~/.local/bin`), otherwise the latest one bundled with VSCode    |
| Command        | `claude remote-control` in a detached tmux session, from the project folder                              |
| tmux socket    | `~/.tmux/claude-remote-<node>.sock`, not `/tmp`, which some nodes clean (the session became unreachable) |
| Shared nodes   | `nice -n 10`, `OMP_NUM_THREADS`, `MKL_NUM_THREADS` and `OPENBLAS_NUM_THREADS` set to 4                   |
| Environment    | `CLAUDE_REMOTE=1` in the tmux session: a session can tell that it is the remote one                     |
| Network        | outbound HTTPS to Anthropic only: the client needs neither the VPN nor the 2FA of the cluster            |

**Restart loop**

- The first run opens a new session (`--name`, from `start`), the conversation given (`--session-id`, from `resume`)
  or the Remote Control last recorded for the folder (`-c`, from `restart`; a new one if nothing was recorded).
  The next ones reattach with `-c`.
- The folder and the mode are kept on the tmux session (`@dir`, `@mode`): `restart --all` starts each one again as
  it was.
- After a failure, it restarts 30 s later.
- It stops on exit code 0 or 130 (Ctrl+C); Ctrl+C during the 30 s wait also stops it.

---

## 4. HOW LONG IT STAYS OPEN

| Event                                        | Consequence                                                     |
| -------------------------------------------- | --------------------------------------------------------------- |
| Network outage of about 10 minutes           | Claude exits, the loop reattaches with `-c` every 30 s          |
| `-c` only reattaches within about **4 h**    | After 480 failed retries the loop gives up: `restart`           |
| Reboot of the node                           | The sessions are gone: `restart` from each folder               |
| Long processes killed by the cluster admins  | Same, run `claude-remote` again                                 |
| `claude-remote stop`, or exit in the session | Ends normally                                                   |

**Good to know**

- **tmux is per node.** An editor can reconnect to another login node: `claude-remote status` then says "not running"
  and names the node where the session was started. Go there with `ssh <node>` before stopping or attaching,
  otherwise you start a **second** session.
- **Login nodes are for light work.** Claude itself is light (250 to 350 MB), but heavy work (training, analysis,
  transfers) goes through the scheduler or the transfer nodes. Check the rules of the cluster (its own skill).

---

## 5. REQUIREMENTS

| Requirement     | Details                                                                        |
| --------------- | ------------------------------------------------------------------------------ |
| Claude Code CLI | ≥ 2.1, standalone install (command below the table)                            |
| Login           | a **claude.ai account** (`/login`), API keys are not supported                 |
| Remote Control  | allowed by the account: some managed (institution) accounts block it           |
| Client          | logged in with the **same account** as the CLI                                 |
| tmux, python3   | installed on the machine (python3 only for `update`)                           |
| One session     | **one active session per folder**: never the remote session and a local one    |

Install the CLI: `curl -fsSL https://claude.ai/install.sh | bash`.

A blocked account shows it in `~/.claude/policy-limits.json` (`allow_remote_control: false`).

Prefer the **standalone CLI** to the binary bundled with an editor (VSCode): an editor update removes the old binary,
which breaks a running session at its next restart.
