# Hangar

Run several Claude Code sessions at once without losing track of them. Hangar is a sidebar for VS Code, Cursor and VSCodium that gives every ticket its own Claude, git worktrees, pull requests and CI status, and switches between them in one window.

![Hangar in VSCodium: chats and tickets in the sidebar with each Claude's status, worktrees, PRs and CI, and a ticket's Claude open beside them](media/screenshot.png)

## Why

Claude Code is easy to run in one folder. With three tickets across four repos, you end up with a pile of terminals and worktrees, and no quick way to see which Claude is waiting for an answer or which PR has failing CI. Hangar puts all of that in one list.

## What it does

- **Tickets:** one Claude per ticket, with a worktree in each repo it touches, all on one branch.
- **Chats:** a Claude with no ticket. If it turns into real work, make it a ticket and keep the conversation.
- **Epics:** several small tickets handled by one Claude, each with its own branch and PR.
- **Reviews:** paste a PR link, and a Claude checks it out in its own worktree and reports what it finds. It's told not to edit, push or comment unless you ask.
- **Live diffs:** everything on a branch, only what isn't committed, or just the last commit, in the editor's own multi-file diff. The working side stays editable.
- **Status at a glance:** which Claudes are working, idle or waiting for you, in the sidebar and, if you like, the Mac menu bar (with [SwiftBar](https://swiftbar.app)).

## Install

Hangar runs on **macOS** only for now. You need `git` and [Claude Code](https://docs.anthropic.com/en/docs/claude-code), plus [`gh`](https://cli.github.com) for PRs, CI and reviews.

1. Download the `.vsix` for your Mac from [Releases](https://github.com/panopticonism/hangar-plugin/releases): `darwin-arm64` for Apple silicon, `darwin-x64` for Intel.
2. In the editor, run **Extensions: Install from VSIX…** and pick the file.
3. Open a repo, or a folder of repos, and trust it when asked.
4. Press **⌘⌥O** to open Hangar, then **+** to start a ticket or chat.

| Shortcut | |
| --- | --- |
| ⌘⌥O | Open Hangar |
| ⌘⌥R | Diff the current ticket |
| ⌘L | Add the selected lines to the right Claude's prompt |

## How it's built

Plain JavaScript on the VS Code extension API, with no dependencies and no build step. A few decisions shaped it:

- **Git is the source of truth.** Hangar finds worktrees by asking git, and reads the ticket from the branch name (`bug/abc-123-…` belongs to ABC-123). Worktrees made in a terminal, or by Claude itself, show up without being registered.
- **Switching tickets doesn't reload the window.** The root folder stays first in the workspace and only the worktrees after it are swapped, so other extensions keep running.
- **Names from a repo are never treated as instructions.** Whoever made a repo you cloned chose its branch names and paths, so Claude gets them as marked JSON data. Links that can start a Claude carry a private key, and ask first without it.
- **It stays quiet in the background.** Hangar scans every 10 seconds, and every 60 when the window isn't in front and no Claude is working.

## Privacy

Hangar sends nothing anywhere itself. Its only network access is `git` and `gh`, with your own credentials. [What it writes on your Mac](docs/reference.md#what-it-touches-outside-the-editor) is listed file by file.

## More

- [Reference](docs/reference.md): every feature in detail, settings, agent status, the menu bar and links
- [Changelog](CHANGELOG.md)

## License

[MIT](LICENSE). The menu bar's chat and ticket icons are from Microsoft's [Codicons](https://github.com/microsoft/vscode-codicons), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
