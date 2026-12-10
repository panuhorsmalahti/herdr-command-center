# herdr-command-center

> herdr plugin: a pane listing the work you have in flight. For now, your open
> pull requests and the ones merged in the last three hours, marked the way
> [herdr-space-topic](https://github.com/panuhorsmalahti/herdr-space-topic)
> marks a Space.

![Command Center pane listing pull requests from four repositories, each marked with its checks, review state, conflicts and open threads](docs/screenshot.png?v=e3b3202)

<sub>Demo mode: the repositories and PRs are made up.</sub>

herdr plugins cannot draw into herdr's own UI, but they can own a terminal
pane, so this one draws its list there. It opens as a normal split pane that
you can move, resize or zoom like any other, and it follows you from Space to
Space.

## Install

```bash
herdr plugin install panuhorsmalahti/herdr-command-center
```

Requires herdr >= 0.9.0, `node` >= 18 on your `PATH`, and the GitHub CLI,
[`gh`](https://cli.github.com), logged in. No npm dependencies, no build step.

## Open it

```bash
herdr plugin action invoke phorsmalahti.command-center.open
```

The `open` action puts the list at the right edge of the tab you are in, at
the width you last gave it. If the pane is already open, it focuses that one
rather than opening another. Bind
it to a key in your herdr `config.toml`:

```toml
[[keys.command]]
key = "prefix+t"
type = "plugin_action"
command = "phorsmalahti.command-center.open"
description = "command center"
```

In the pane:

| key | does |
| --- | --- |
| `↑` `↓` / `k` `j` | move |
| click a PR | select it, and switch to [its Space](#prs-and-their-spaces), if one is working on it |
| double-click a PR | open it in your browser |
| mouse wheel | move |
| `PgUp` `PgDn`, `g` `G` | page, top, bottom |
| `⏎` / `o` | open the PR in your browser (through `gh`, so `GH_BROWSER` applies) |
| `r` | refresh now |
| `q` / `Esc` | close the pane (herdr would otherwise leave a shell in it) |

## It follows you

A herdr pane belongs to one tab of one Space; herdr has no pane that shows in
all of them. So when you switch Space or tab, the plugin moves the pane to the
right edge of the tab you switched to, at the width it had. Resize it once and
it keeps that width everywhere. The list keeps running through the move, so
nothing reloads.

When the last of your panes in a tab exits, as when you quit the agent of a
Space, the list doesn't hold the tab open on its own. It takes you to another
tab of that Space, or else back to the Space you were in before, and the tab
it leaves empty closes, along with its Space when that was its only tab: what
herdr would have done without the list there.

After herdr restarts (a reboot, say), it brings your panes back, but this one
as a plain shell, still titled Command Center. On your next switch of Space or
tab, the plugin replaces that shell with a working list, beside you. A list
you closed leaves no such shell, so it stays closed.

Set `follow = false` to leave the pane where you opened it. Then the `open`
action is what replaces the shell left after a restart.

Following needs a herdr **server** of 0.9.1 or newer. A 0.9.0 server only
fires focus events for switches made through its API, not for the ones you
make yourself (fixed in 0.9.1, #4077). After a client-only update the old
server keeps running: `herdr status` shows `server_binary_stale: yes`. Restart
it onto the new binary with `herdr update --handoff`.

## PRs and their Spaces

Click a PR and you switch to the Space working on it: a Space with a pane
whose checkout has the PR's branch, in a clone of its repository. With
[herdr-space-topic](https://github.com/panuhorsmalahti/herdr-space-topic),
that's the Space named after the PR. When no Space is working on it, the click
just selects the PR, and so does a click on the PR of the Space you're in.

It works the other way too. Switch to a Space that is working on a PR, however
you get there, and the list selects that PR and scrolls to it. When the pane
opens, it starts on the PR of the Space you're in. A Space working on no PR
leaves the selection where it was.

A branch counts under its own name and under the one it was pushed as, so a
worktree's `worktree/fix-login` pushed as `fix/login` finds that PR. A Claude
Code session that moved into a worktree is found there, from its transcript,
rather than in the directory herdr saw it start in. When several Spaces have
the branch, one where an agent has it wins. When one Space has the branches of
several PRs, its focused pane's PR wins, then an agent's.

## The marks

The same as herdr-space-topic's, so a PR reads the same in the sidebar and
here. Each kind of mark has its own column, so they line up down the list. A
column no PR uses is left out.

| mark | means |
| --- | --- |
| 📝 | approved |
| ✅ | every check passed |
| ❌ | a check failed, even while others still run |
| 🟡 | checks still running |
| 🔀 | merge conflicts, shown instead of the CI mark |
| 💬 | review threads nobody has resolved |
| 🟣 | merged in the last three hours, or as long as `merged_hours` says |

Draft PRs are dimmed, or left out with `show_drafts = false`. The column on the right is how long ago each PR was last
updated.

A merged PR stays in the list for three hours, so the Space that worked on it
still finds it there. `merged_hours = 0` lists only open PRs.

PRs are grouped by repository. The repository with the most recently updated
PR comes first, and each group runs newest first.

## Configuration

Optional. Every key has a default; see
[`examples/default-config.toml`](examples/default-config.toml).

```bash
cp examples/default-config.toml "$(herdr plugin config-dir phorsmalahti.command-center)/config.toml"
```

| key | default | what it does |
| --- | --- | --- |
| `query` | `"is:pr is:open author:@me archived:false"` | the GitHub search that picks the PRs |
| `exclude_repos` | `[]` | repositories (`"owner/name"`) whose PRs are never listed |
| `show_drafts` | `true` | list draft PRs (dimmed); `false` leaves them out |
| `merged_hours` | `3` | also list PRs merged in the last this many hours (🟣); `0` leaves them out |
| `refresh_seconds` | `120` | how often the list refreshes by itself (at least 30) |
| `follow` | `true` | move the pane to the tab you switch to; `false` leaves it put |

`query` takes anything GitHub's search box does:

```toml
query = "is:pr is:open author:@me org:acme"             # one organisation
query = "is:pr is:open review-requested:@me"            # waiting on your review
query = "is:pr author:@me merged:>=2026-10-01"          # merged since October, 🟣
```

The merged PRs come from the same `query`, with `is:open` swapped for merged
in the last `merged_hours`. With `review-requested:@me`, say, they are the PRs
you were asked to review that have since merged.

To hide a few repositories without rewriting the query, list them in
`exclude_repos`:

```toml
exclude_repos = [
  "acme/website",
  "acme/marketing-site",
]
```

They are added to the search as `-repo:` qualifiers, so excluded PRs don't use
up any of the 50 slots. A name that matches no repository is ignored.

The config is re-read on every refresh, so an edit shows up without reopening
the pane.

## Notes

- **One call per refresh.** A single GraphQL request through `gh api graphql`
  runs two searches, the open PRs and the recently merged ones, and fetches
  every PR together with its checks, review decision, mergeability and review
  threads. The first 50 PRs of each search are shown, and up to 100 checks and
  100 review threads are counted per PR.
- **Offline or logged out**, the pane keeps the last list it had and shows the
  error in its header.
- **Pane bookkeeping.** The pane records its terminal and process id in
  `HERDR_PLUGIN_STATE_DIR`, so `open` and the focus hooks can find it again.
  The terminal, because a pane gets a new id each time it moves to another tab
  but keeps its terminal. The record is removed when the pane closes.
- **Following** runs on herdr's `workspace.focused` and `tab.focused` events.
  Both fire on a Space switch, so runs take turns through a lock file, and each
  one reads where you are when its turn comes. Moving the pane changes no
  focus, so it cannot trigger itself.
- **Space switches** reach the list through herdr's socket API
  (`HERDR_SOCKET_PATH`): the pane subscribes to `workspace.focused` while it
  runs, and subscribes again if herdr restarts.
- **Intel tools on Apple Silicon.** Without Rosetta (gone in macOS 27), an
  Intel build of `gh` or `git` cannot run. One that fails that way is tried
  from native Homebrew, `/opt/homebrew/bin`, instead. herdr hands its panes the
  `PATH` its server started with, so this keeps the list working after you
  move to native Homebrew, until the server next restarts.
- **Resizing.** herdr resizes a pane it moves or opens, but not the pane that
  pane split, so the program there would keep drawing at its old width, over
  the list, until you focused it. After each move or open the plugin nudges the
  new split out and back, which makes herdr resize both sides.
- **Demo mode.** With `COMMAND_CENTER_DEMO=1` the pane lists made-up PRs in
  made-up repositories, for screenshots that must not show your own:

  ```bash
  herdr plugin pane open --plugin phorsmalahti.command-center --entrypoint tasks \
    --placement tab --env COMMAND_CENTER_DEMO=1
  ```

- **Verified** against herdr 0.9.0 on macOS.

## License

MIT
