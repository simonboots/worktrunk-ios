# wttest

Gives each [Worktrunk](https://worktrunk.dev) worktree its own iOS simulator, so worktrees can build and run in parallel without sharing simulator state.

## How it works

Worktrunk hooks in [`.config/wt.toml`](.config/wt.toml) call the scripts in [`scripts/wt/`](scripts/wt):

| Hook | Script | What it does |
| --- | --- | --- |
| `post-start` | `scripts/wt/post-start` | Gives the new worktree a simulator named after the branch |
| `pre-remove` | `scripts/wt/pre-remove` | Deletes the worktree's simulator before the worktree is removed |

Each worktree records its simulator's UDID in a `.simudid` file at its root. The file is gitignored, so every worktree has its own.

### Creating a worktree

`wt switch --create <branch>` runs `post-start` in the background with the sanitized branch name and the worktree you came from (`{{ base_worktree_path }}`):

- If the worktree you came from has a `.simudid`, its simulator is **cloned**. The new worktree starts with the same apps and data.
- Otherwise, a fresh simulator is **created**.

`simctl` can't clone a simulator that's running, so shut down the source simulator first. `post-start` runs in the background, so its output and any errors go to the hook log (`wt config state logs`).

### Removing a worktree

`wt remove` (or `wt merge`) runs `pre-remove` in the worktree being removed. The hook deletes the simulator listed in `.simudid`. If that simulator no longer exists, the hook only removes the file.

## `simman`

[`scripts/wt/simman`](scripts/wt/simman) manages the simulator for the current directory. The hooks use it, and you can also run it yourself:

```sh
scripts/wt/simman create <name>        # create a simulator, store its UDID in .simudid
scripts/wt/simman clone <dir> <name>   # clone the simulator in <dir>/.simudid, store the new UDID in .simudid
scripts/wt/simman delete               # delete the simulator in .simudid
scripts/wt/simman <command> [args...]  # run 'xcrun simctl <command> <udid> [args...]'
```

`create` and `clone` refuse to run if `.simudid` already exists. Any other command is forwarded to `simctl` with this directory's UDID, for example:

```sh
scripts/wt/simman boot
scripts/wt/simman install path/to/App.app
scripts/wt/simman launch com.example.App
scripts/wt/simman shutdown
```

### Environment

| Variable | Default | Used by |
| --- | --- | --- |
| `SIMMAN_DEVICE_TYPE` | Newest iPhone device type | `create` |
| `SIMMAN_RUNTIME` | Newest compatible runtime | `create` |

## Requirements

- macOS with Xcode (for `xcrun simctl`)
- [Worktrunk](https://worktrunk.dev) (`wt`)

The first time a hook runs, and again whenever its command changes, Worktrunk asks you to approve the project hooks.
