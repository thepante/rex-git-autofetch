# Rex Git Autofetch

A Rex plugin that fetches the Git repositories open in your Rex panes in the background, so your
branch status reflects the remote without you running `git fetch`.

This is the Rex counterpart of
[tmux-git-autofetch](https://github.com/thepante/tmux-git-autofetch). It keeps the same idea and
drops what tmux needed: no cron entry, no shell hook. The Rex server starts a Lua watcher that
reads the directory of every terminal pane and fetches each repository at most once every few
minutes.

![A Rex pane where the git status goes from clean to behind 1 after an automatic fetch](demo.gif)

## Requirements

- Rex with the Lua script API. Run `rex do -e 'return type(rex.every)'` and expect `"function"`.
- `git` in the server's `PATH`, or the `git` option set to its absolute path.
- For private repositories, SSH credentials the Rex server can reach. The watcher runs as the
  server, not as the shell you type in.

## Install

Clone the repository beside the rest of your Rex configuration:

```sh
git clone https://github.com/thepante/rex-git-autofetch ~/.config/rex/rex-git-autofetch
```

When `XDG_CONFIG_HOME` is set, clone it under `$XDG_CONFIG_HOME/rex/rex-git-autofetch` instead.

Add the plugin to `~/.config/rex/init.lua`:

```lua
require("rex-git-autofetch").setup()
```

Reload and check that the watcher started:

```sh
rex config reload
rex do git_autofetch_status
```

The status reports `running: true`, the watcher's PID, and the repositories it tracks. It fetches
them on the first scan; open tabs keep updating from then on.

## Configuration

Pass a table to `setup`. Every option is optional.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Set to `false` to stop the watcher. |
| `frequency` | `3` | Minutes between fetches of the same repository. `0` fetches on every scan. |
| `scan_interval` | `60` | Seconds between scans of the open terminals. |
| `timeout` | `10` | Seconds a `git fetch` may run before Rex stops it. |
| `git` | `"git"` | Name or absolute path of the git program. |
| `ssh_command` | none | Value for `GIT_SSH_COMMAND`, such as `"ssh -o BatchMode=yes"`. |
| `scan_paths` | none | Only fetch panes whose directory matches one of these patterns. |
| `skip_paths` | none | Never fetch panes whose directory matches one of these patterns. |
| `log` | `false` | Write fetches, errors, and scan summaries to `git-autofetch.log` in the state directory. |
| `state_dir` | `~/.local/state/rex-git-autofetch` | Where the watcher keeps its PID, state, and log. |

For example:

```lua
require("rex-git-autofetch").setup({
  frequency = 5,
  scan_paths = { "^~/Projects/", "/probandoski/" },
  skip_paths = "/vendor/",
  log = true,
})
```

### Path matching

Patterns match the working directory of the pane, not the root of the repository that directory
belongs to, and they are plain text, not regular expressions:

- A `^` or `$` anchors the match to the start or the end of the path.
- A `~` at the start expands to your home directory.
- A pattern that ends in `/` matches that directory and everything under it. `"^~/Projects/"`
  matches `~/Projects` and every path under it, and nothing else.
- `skip_paths` wins over `scan_paths`: a path allowed by one pattern is still skipped when another
  pattern in `skip_paths` matches it.

A path that matches no `scan_paths` entry is ignored; when `scan_paths` is unset, every pane is
eligible.

**Caution:** set `scan_paths` to the directories you trust. `git fetch` runs the commands that a
repository's own configuration names, such as `core.sshCommand`, and with `scan_paths` unset the
watcher runs them for every repository you enter, including one unpacked from an archive.

## Actions

| Action | Description |
| --- | --- |
| `git_autofetch_status` | Report whether the watcher runs, its PID, and the repositories it fetched. |
| `git_autofetch_start` | Start the watcher when it is not running. |
| `git_autofetch_stop` | Stop the watcher until the next start or configuration reload. |
| `git_autofetch_fetch` | Fetch the repository of the active pane right away, ignoring `scan_paths`. |

Run them from the command line, or bind them in `init.lua`:

```sh
rex do git_autofetch_status
```

```lua
rex.bind("prefix/g", "git_autofetch_status")
```

The status reports `stale: true` when the watcher runs but its last scan is older than three scan
intervals.

## How it works

`setup` starts `rex do --all` with this file as a detached process. The watcher runs a timer every
`scan_interval` seconds:

1. Lists every session and its terminal blocks.
2. Reads the foreground directory of each local terminal.
3. Resolves each directory to its git common directory, so a repository and all its worktrees
   count as one.
4. Runs `git fetch --quiet --all` once per repository, at most every `frequency` minutes.

It also listens for `terminal.pwd_changed`, which schedules a scan two seconds later, but the timer
is the reliable path: that event only fires for shells that report their working directory.

A repository whose fetch fails waits twice as long after each failure in a row, up to eight times
`frequency`; the next fetch that works resets the wait. Only local blocks are scanned: a block that
runs on another Rex host has paths the local server cannot see.

The plugin only fetches: it does not pull, and it does not display the result. Use your shell
prompt or a status tool to show the branch state.

## Troubleshooting

**No repositories in the status.** The watcher only scans terminals that exist when a scan runs. A
`repos` list that is empty means no pane matches `scan_paths`.

**The watcher does not start.** Run `rex config check` and look for an error from
`rex-git-autofetch`. If the module is not found, the clone is not in the configuration directory
that Rex reads.

**Authentication fails.** Make sure the server can reach the same SSH agent and keys as your
shell. On macOS the server usually inherits `SSH_AUTH_SOCK`; when it does not, set `ssh_command`
to a command that uses the key you want, or use an HTTPS remote with a credential helper.

**A fetch times out.** A fetch that Rex stops starts over on the next try. Raise `timeout` when a
repository needs longer than ten seconds.

**`git` is not found.** Set `git` to the absolute path, such as `"/opt/homebrew/bin/git"`. This
helps when the server starts with a minimal `PATH`.

**See what the watcher did.** Set `log = true`, reload, and read
`~/.local/state/rex-git-autofetch/git-autofetch.log`. The status also reports the last error for
each repository.

## Update

```sh
git -C ~/.config/rex/rex-git-autofetch pull
rex config reload
```

The reload restarts the watcher when the plugin's version or your options changed. To restart it
on the same version, run `git_autofetch_stop` and then `git_autofetch_start`.

## Uninstall

1. Set `enabled = false` and run `rex config reload`, or kill the PID that `git_autofetch_status`
   reports.
2. Remove the `require("rex-git-autofetch").setup(...)` call from `init.lua`.
3. Run `rex config reload` again.
4. Delete `~/.config/rex/rex-git-autofetch` and `~/.local/state/rex-git-autofetch`.

## Contributions

Issues and pull requests are welcome.

For a fetch problem, include what the watcher reported: the status (`rex do git_autofetch_status`)
and, with `log = true`, `git-autofetch.log` in the state directory show what it tried and why it
failed.

When you change the plugin, run the tests from the clone:

```sh
rex do tests/run.lua
```

They cover option validation and path matching, and print the number of checks that passed, or
the names of the checks that failed.
