# Hangar

Claude Code chats, tickets, epics and PR reviews in the editor's sidebar, each with its own Claude, and every git worktree under the root folder grouped by ticket, with its branch, PR and CI. One window switches between them, and diffs open in the editor's multi-file diff with the working side live: everything on the branch against its base branch, or, with *Compare with…* (the highlighted item in the status bar while the diff is in front, or the button on the diff in VS Code and VSCodium), only what isn't committed yet or what the last commit changed.

![Hangar in VSCodium: chats and tickets in the sidebar with each Claude's status, worktrees, PRs and CI, and a ticket's Claude open beside them](media/screenshot.png)

- **Chats**: Claude in a folder with no ticket or branch. When a chat grows into real work, *Turn it into a ticket thread* keeps the conversation and gives it worktrees. If the chat's Claude made a branch anyway, its worktree shows under the chat and goes with it. A chat that ran in a folder inside its project has its conversation moved to the project's history, where the ticket's Claude runs.
- **Tickets**: Claude at the root plus a worktree per repo it touches, all on one branch. Worktrees are found from git itself, wherever they live, and filed under the ticket their branch names (`bug/abc-123-…` → ABC-123), the ticket that was started with that branch, or the ticket whose Claude reported making it. One filed under the wrong ticket can be moved with *Move to ticket…* (right-click its branch; a worktree's actions are all on its branch row). A ticket can hold more than one branch; several worktrees of one repo share its row in the panel, with a branch row for each.
- **Epics**: several tickets small enough for one Claude, like an epic's or a story's. *New epic…* (the + on Epics) takes the epic's ID or a name, then the IDs of its tickets, and starts one Claude for all of them. Each ticket still gets its own branch, worktrees and PR, shown under it in the epic instead of under Tickets, and the epic's row says how many are merged. *Diff* shows one ticket's changes or the whole epic's. Tickets can be added and taken out later; a ticket that already has worktrees brings them along. Removing the epic only closes its Claude: its tickets go back under Tickets.
- **Reviews**: someone's pull request, reviewed by a Claude of its own. *New review…* (the + on Reviews) takes the PR's link, which finds its repo in any project, or its number, which asks which repo, checks it out with `gh pr checkout` in a worktree next to its repo (a link to a repo the project doesn't have yet offers to clone it first) (`<repo>.worktrees/review-pr-<number>`, on a branch named after the PR's title, like `review/fix-login-redirect`; forks too), and starts Claude there in the background: the window stays where it is, and you're told when Claude has finished. Click the review to switch to it and read what it found. Its Claude is told to report its findings to you and not to edit, push, or comment on the PR on GitHub unless you ask. Once the PR is merged or closed, the review gets a remove button; *Remove review* (right-click) takes it out any time, with its worktree and branch; if its worktree has changes (a review's test run can leave some), it lists them and asks before discarding them.

*Add selection to Claude* (⌘L, right-click, or the lightbulb's quick fix) puts `@path#L5-12` for the selected lines in the prompt of the Claude the file belongs to: the chat, ticket, epic or review whose worktree it's in, else the one the window is on. It works in Hangar's diffs too, where a selection from the old side is marked with its commit (`(as of 1a2b3c4)`). The editor's own *Add to Chat* goes to its built-in chat, not to Hangar's Claudes.

Works in VSCodium, Cursor and VS Code, **on macOS**. Other systems aren't supported yet.

## Install

Download the `.vsix` for your Mac (`darwin-arm64` for Apple silicon, `darwin-x64` for Intel) from [Releases](https://github.com/panopticonism/hangar-plugin/releases) and use *Extensions: Install from VSIX…* in VSCodium, Cursor or VS Code. Hangar doesn't start in Restricted Mode: trust the window's folder first.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`claude` on your PATH): each chat and ticket runs one in an editor terminal.
- `git`.
- Optional: [`gh`](https://cli.github.com), signed in, for PR, review and CI status, and for Reviews. Without it, the PR rows say *No PR*. When it can't reach GitHub (signed out, offline, rate limited), a PR keeps its last status, marked *not up to date*, and one not seen yet says *PR status unavailable*. A check that ran more than once counts by its latest run, so a run that a newer one cancelled doesn't fail CI.
- Optional: `git gtr` creates and removes worktrees when it's installed; without it, worktrees go next to the repo as `<repo>.worktrees/<branch>`.
- Optional: [SwiftBar](https://swiftbar.app), for the menu bar.

## Settings

| Setting | |
| --- | --- |
| `hangar.root` | The root folder: a repo, a folder of repos, or a meta-repo. Empty: the window's first folder. |
| `hangar.roots` | More projects besides the root. Projects added with *Add project…* are kept separately. |
| `hangar.showOnStartup` | Show Hangar when the Hangar window opens. |
| `hangar.menuBar` | Show Hangar in the Mac menu bar (off by default; needs SwiftBar). |

## Agent status

On first start Hangar asks to add Claude Code hooks to `~/.claude/settings.json` (*Turn on agent status* asks again later). They run `agent-hook.js`, which only acts for Claudes Hangar started (those have `HANGAR_TICKET` set) and records working, waiting on you (a permission or a question; not Claude's idle reminder), idle or stopped, with the session ID so a stopped one resumes. When one of those Claudes makes a worktree (`git worktree add`, `git gtr new`), the hook also reports its branch, so it's filed under that chat or ticket even if Claude forgets to say so. An idle Claude that still has a check running in the background and will wake it when it ends (a Monitor, or a command it ran in the background: tests, a build, a loop waiting on a PR's CI; not one that doesn't end by itself, like a server listening on a port or `tail -f`) shows as *watching · 1 check*, with what it watches in the tooltip: Hangar reads that from the conversation in `~/.claude/projects/`, and asks macOS for the Claude's processes only when one there is still open, to make sure it's running. Once they're on, Hangar keeps them pointing at the current Node and hook script without asking again; your other hooks are left as they are.

## Menu bar

Off by default: the Hangar window asks once whether to turn it on (after the agent status question), and after that it's the `hangar.menuBar` setting. With it on and [SwiftBar](https://swiftbar.app) installed (open it once to choose its plugin folder), Hangar puts `hangar.5s.js` in SwiftBar's plugin folder and keeps it up to date; turning the setting off takes it out again. The script runs with the Node the editor found, since SwiftBar's PATH has neither nvm nor Homebrew.

The menu bar shows Hangar's icon, how many Claudes are waiting on you or working, and failing CI. Each chat, ticket, epic and review in the menu says when its CI is failing or still running (a review's failing CI isn't counted in the menu bar). The menu lists every chat, ticket and review by what its Claude is doing, with each ticket's PRs; clicking one opens it in the Hangar window of the editor it runs in. It reads `~/.cache/hangar/status.json`, which the Hangar window writes with each scan (every 10 seconds, or every 60 while it's in the background and no Claude is working), and the hooks' files, which show what each Claude is doing straight away; when the window is closed, everything shows as not running.

## Links

`<scheme>://panopticonism.hangar/open?ticket=…` opens a chat or ticket in the Hangar window, `…/diff?ticket=…` shows a ticket's changes, and `…/added?ticket=…&branch=…` files a branch under a ticket: Claude uses the last two to show you its work and report the worktrees it makes, and the menu bar the first. Since any web page or app can open such a link, Hangar's own links carry a key kept in `~/.local/share/hangar/link-key` (readable only by you); a link without it asks before it switches the window or starts a Claude, and an `added` link without it is ignored. The commands Claude is given read the key from that file, so it's in neither its prompt nor its transcript. A link to open or show something that waited more than five minutes for a Hangar window is dropped.

## What Claude is told

Each Claude starts with a short note on its chat or ticket, appended to its system prompt. The names and paths in it come from git and the file system, which whoever made a repo you cloned controls, so they're given as a JSON block marked as data and never written into the instructions; commands it's told to run use placeholders it fills in, shell-quoted.

## What it touches outside the editor

| Where | What |
| --- | --- |
| `~/.claude/settings.json` | The agent status hooks, after you say yes. |
| `~/.cache/hangar/chats/<id>.json` | One per chat: `id`, `title`, `root` (the project it's listed under), `cwd` (where its Claude runs, if not `root`), `session` (the conversation to resume), `at`. |
| `~/.cache/hangar/reviews/<repo>#<number>.json` | One per review: `id`, `root`, `repo`, `repoDir`, `number`, `title`, `url`, `base`, `author`, `branch`, `dir` (its worktree), `at`. |
| `~/.cache/hangar/epics/<id>.json` | One per epic: `id`, `name`, `title`, `root`, `tickets`, `done` (the merged ones), `at`. |
| `~/.cache/hangar/drafts/` | Tickets that have no worktrees yet, and the branches a ticket or chat holds that don't carry its name. |
| `~/.cache/hangar/agents/` | What each Claude is doing, written by the hook. |
| `~/.cache/hangar/requests/` | Links (`<scheme>://panopticonism.hangar/{open,diff}?ticket=…`) handed to the Hangar window. |
| `~/.cache/hangar/prompts/` | What each Claude is told when it starts. |
| `~/.cache/hangar/status.json` | What the menu bar shows (only with `hangar.menuBar` on). |
| `~/.local/share/hangar/` | The hook script, the menu bar icon and `link-key` (see Links). |
| `<root>/.hangar/` | The Hangar window's workspace for that root folder (one per root, so changing the root never overwrites another's; inside the root so it's trusted whenever the root is), with a `.gitignore` so git never sees it. Hidden in the Hangar window's Explorer and search. |
| `~/.claude/projects/` | Read for each conversation's title; a chat's conversation is moved within it when the chat becomes a ticket. |
| SwiftBar's plugin folder | `hangar.5s.js` (only with `hangar.menuBar` on). |
| Your repos | Worktrees, created and removed only when you ask (*Add repo to ticket…*, *Remove worktree*, *New review…*, *Remove review*) or by Claude for its ticket. |

It sends nothing anywhere itself: network access is `git fetch` and `gh`, with your own credentials.

## Credits

The menu bar draws the chat and ticket icons from [Codicons](https://github.com/microsoft/vscode-codicons) by Microsoft, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
