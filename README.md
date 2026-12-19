# Chat Session Agent Mk.5 - Claude Code & Codex

Mission control for your AI chats. Every Claude Code chat sits on one
always-on-top board — and on your phone — with its project, title and newest
prompt, and your usage live at the top. Prompts you queue while the usage
limit is hit run at the reset, even with VS Code closed, and your phone says
how they went. Find or delete any Claude Code, Codex or Copilot chat from
PowerShell.

[![marketplace](https://vsmarketplacebadges.dev/version-short/redaechan.chat-session-agent-mk5.svg)](https://marketplace.visualstudio.com/items?itemName=redaechan.chat-session-agent-mk5)
[![release](https://img.shields.io/github/v/release/phal40lax78/Chat-Session-Agent-Mk5)](https://github.com/phal40lax78/Chat-Session-Agent-Mk5/releases)
[![licence](https://img.shields.io/github/license/phal40lax78/Chat-Session-Agent-Mk5)](LICENSE)
[![PowerShell 5.1 | 7](https://img.shields.io/badge/PowerShell-5.1%20%7C%207-5391FE?logo=powershell&logoColor=white)](#requirements)
[![sponsor: coming soon](https://img.shields.io/badge/sponsor-coming%20soon-lightgrey?logo=githubsponsors)](#sponsorship)
<a href="https://slint.dev"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" alt="Made with Slint" height="20"></a>

![chatq queueing a prompt for a chat picked by its title, to be sent a minute after the five-hour limit resets](docs/demo-queue.svg)

![chatqlist: two queued prompts, a long one folded to its first line, the usage and when the limit resets](docs/demo-list.svg)

- **Find any chat by part of its title** and Tab-complete it: `chatfind`, `chatrm`, `chatq`.
- **Delete one chat** and everything it leaves on disk - its VS Code tab closes too - or **archive** it (`chatarchive`) and bring it back later.
- **Queue prompts while the usage limit is hit.** At the reset each chat is resumed in turn, sent its prompt, and run to the end. A chat open in a VS Code tab has the run [take the tab's place](#a-queued-run-takes-the-tabs-place), live, and comes back up to date as it ends.
- **Picks up what the limit cut off:** once it is over, the panel asks and continues those chats on a click - or, chosen, [continues each by itself](#auto-continue) a minute after the reset.
- **Waits out `API Error: 529 Overloaded`** by watching status.claude.com, and resumes as soon as Claude Code is back.
- **Tells you how it went:** a desktop toast, your phone through Join or ntfy, or a command of your own.
- **Shows every running chat at a glance:** `chatoverlay` keeps a small panel on top — each open chat's project, title and whether it waits on you, on Windows by a tile in its state's colour whose big clock says how long it has worked, waited or sat idle, with usage live at the top. On Windows it starts by itself, and a click on a chat opens it as a tab in VS Code.
- **Does all of it in the panel's place:** `chatconsole` turns the panel into a console — pick a chat, write to it, drop files on it, send it next or queue it; continue the chats the limit cut off; start new ones; run the queue.

One script and the `src/` folder it loads, no modules, nothing to build. It was two tools — chatrm and chatq — and is now one, with one index and one install.

## Install

**From VS Code:** install **Chat Session Agent Mk.5 - Claude Code & Codex** from the
[Marketplace](https://marketplace.visualstudio.com/items?itemName=redaechan.chat-session-agent-mk5) -
search the Extensions view, or:

```powershell
code --install-extension redaechan.chat-session-agent-mk5
```

On its first start it puts the scripts in `~/Tools/Chat-Session-Agent-Mk5`,
asks once before adding the line that loads them to your PowerShell profile,
and from then on VS Code's own extension updates keep the scripts up to date
too. [What it does, step by step](extension/README.md). Then open a new
terminal and type `chat`.

**Had it before 0.11.20?** Its ID was `redaechan.charlie-and-the-chat-factory`,
a Marketplace listing that gets no more updates. Install the one above; while
the old one is still installed the new one does nothing and offers to
uninstall it. Settings, the tool folder and `data/` carry over.

**Terminal only**, without the extension:

```powershell
iex (irm https://raw.githubusercontent.com/phal40lax78/Chat-Session-Agent-Mk5/main/install.ps1)
```

Then type `chat`. The commands are live in the shell you ran that in, and the
line the installer writes into `$PROFILE` brings them back in every new one. It
downloads the repo as one zip and copies `Chat-Session-Agent-Mk5.ps1` and `src/`
to `~/Tools/Chat-Session-Agent-Mk5`; set `$env:CHAT_MANAGER_DIR` first to put it
somewhere else. The first install builds the search index, about 30 seconds.

Already have the files? Load the script and install. It loads its parts from
`src/` beside it, so copy the two together; without them it says which are
missing and loads nothing.

```powershell
. "$HOME\Tools\Chat-Session-Agent-Mk5\Chat-Session-Agent-Mk5.ps1"
chatinstall
```

The leading dot matters: `. file.ps1` loads the commands into this shell, while
`& file.ps1` runs them into a scope that is thrown away. The script notices and
prints the line you meant - though a double-clicked window closes too fast to
read it.

- **No typing the path:** type a dot and a space, then drag the `.ps1` out of
  Explorer onto the window - or shift+right-click it, **Copy as path**, and
  paste. Quotes matter only once the path has a space, and Copy as path adds
  them.
- **The `.ps1`, never its folder.** A folder gives `The term '...' is not
  recognized`: a folder is not a command.
- **That first line will not run?** The execution policy is Restricted. Run
  `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once (Windows only).
- **A folder of its own.** Not `.claude`, `.codex` or `.vscode`: those tools
  rewrite them on update and clear them on reinstall, index and all. Not a
  folder shared with other scripts, where a second `data/` lands on this one.
- **Moving it** is fine: move `src/` and `data/` with it and re-run
  `chatinstall`, which repoints the profile line instead of leaving a dead one.
- **`$PROFILE` is per host:** `Documents\WindowsPowerShell` for 5.1,
  `Documents\PowerShell` for pwsh, and a redirected Documents moves both. Install
  once in each shell you use.
- **Another machine:** do not copy `data/chat-index.csv`. It holds absolute
  paths from the old one, and rebuilds itself on the first search.

**Coming from chatrm or chatq?** `chatinstall` replaces their profile lines with
this one — both define the same commands. The commands keep their names.

**Updating:** with the extension, VS Code does it. VS Code fetches a new
version by itself, and a window starts running it once you click **Restart
Extensions** or reload. Either ends the Claude chats of that window, so the
version still running says the new one is there and which chats a reload
would stop, and can wait until they are idle
([When chatq itself updates](#chats-open-in-vs-code-and-the-extension)).
The first window to do so puts the new scripts in place. An extension installed from a `.vsix` file is pinned and never
updates by itself: right-click it in the Extensions view and turn on **Auto
Update**. Without the extension, run the one-liner again. It says `updated 0.2.0 -> 0.3.0` or `unchanged`; an
`unchanged` right after a push is GitHub serving the old copy for a few
minutes. Either way a background watcher that is running switches to the new
copy after its current job, and a running overlay restarts on it at once. The
extension never writes into a folder that is a git checkout; it says when the
scripts there are another version than itself.

### Checking the install

```powershell
chatdoctor
```

One line per check, `ok`, `warn` or `fail`: the profile line, the
watcher, the native watcher, the overlay, the `claude` and `codex` CLIs,
a saved Claude login, the phone channel, `data/`, the chat index, the
queue and the VS Code extension. Under each warn or fail is the command
that mends it. It only looks: no network, no CLI is run, and no phone
topic, key or login is printed, only whether it is there
([Get-ChatDoctorChecks](src/discoverability.ps1)).

## Contents

- [Commands](#commands)
- [Find and delete](#find-and-delete)
- [Archive and restore](#archive-and-restore)
- [Queue prompts for when the limit resets](#queue-prompts-for-when-the-limit-resets)
- [Runs](#runs)
- [Alerts](#alerts)
- [The overlay](#the-overlay)
- [The console](#the-console)
- [Chats open in VS Code, and the extension](#chats-open-in-vs-code-and-the-extension)
- [Codex](#codex)
- [chatq in Claude Desktop](#chatq-in-claude-desktop)
- [Where it looks, and what it writes](#where-it-looks-and-what-it-writes)
- [How it compares](#how-it-compares)
- [Things to know](#things-to-know)
- [Uninstall](#uninstall) · [Requirements](#requirements) · [Sponsorship](#sponsorship)

## Commands

| | |
|---|---|
| `chatfind "text"` | find chats by title or message; emits objects |
| `chatdigest [-Since 12h] [-AllProjects]` | what each chat did since then: working, waiting, idle, the last prompt, the queue's jobs ([a digest of the day](#a-digest-of-the-day)) |
| `chatusage [-Days 7] [-ByProject] [-AllProjects]` | the tokens spent per day or per project, from the Claude transcripts ([usage by day](#usage-by-day)) |
| `chatchanges ["title"] [-Turns 5] [-Since 09:00]` | the files each turn of a chat changed, newest last: the prompt, then each file with its edits ([the files a turn changed](#the-files-a-turn-changed)) |
| `chatcache [-AllProjects]` | which chats' prompt cache is still warm, the time left and the tokens in it ([the prompt cache's clock](#the-prompt-caches-clock)) |
| `chatdoctor` | check the install, one line per check, and the command that mends each warn or fail ([checking the install](#checking-the-install)) |
| `chatprompts [-Save <name> [text]] [-Remove <name>] [<name>]` | keep prompts by name: list them, print one, save one (no text: the editor), drop one ([saved prompts](#saved-prompts)) |
| `chatrm <id>` / `chatrm "title"` | delete a chat, permanently |
| `chatarchive <id>` / `chatarchive "title"` / `chatrestore [<title>]` | put a chat away / list the archive, bring one back |
| `chatarchive -OlderThan <days> [-WhatIf]` | put away the Claude chats idle that long, before Claude Code's own cleanup deletes them |
| `chatclean [-Provider claude\|copilot\|codex] [-Force]` | delete ghost chats left behind by the VS Code list (`-Force`: no checkbox list, delete every ghost found); list again chats Claude Code hid |
| `chatq <title\|id> [-Prompt s]` | queue a prompt for that chat; without `-Prompt` an editor tab opens |
| `chatq <title> -Continue` | queue *"Continue from where you left off."* for a chat the limit cut off |
| `chatq -New <folder> [<name>] [-Prompt s]` | queue a prompt for a [new chat](#a-new-chat) in that folder |
| `chatq -New <folder> [<name>] -Worktree [-Prompt s]` | the new chat works in a git worktree of its own, on a branch of its own, beside the repo ([a chat in a worktree](#a-chat-in-a-worktree)) |
| `chatq -AutoContinue ask\|on\|off` | once the limit is over, ask to continue what it cut off (the default); [continue each by itself](#auto-continue); or only mark them |
| `chatq -Reserve '5h=20,week=15'` / `off` | keep that much of each usage window free: queued jobs wait past it ([a usage reserve](#a-usage-reserve)) |
| `chatq -Checkpoint 90` / `off` | near the usage limit, chats at work write a handoff note that the continue after the reset quotes ([a checkpoint before the limit](#a-checkpoint-before-the-limit)) |
| `chatq <title> -Prompt s -WhenSpare [30]` | run it only in the last 30 minutes (5 to 120) of the 5h window, while quota is left ([jobs for spare quota](#jobs-for-spare-quota)) |
| `chatq <title> -Prompt s -Every 'weekdays 09:00'` | send the prompt again on a schedule: `2h`, `daily 09:00`, `mon,thu 09:00` ([a prompt that repeats](#a-prompt-that-repeats)) |
| `chatq <title> -Use <name>` | queue a [saved prompt](#saved-prompts) by name, where `-Prompt` would go: `-New`, `-Every`, `-In` and `-At` too |
| `chatq <title> -AutoContinue always\|never\|default` | one chat's own [auto-continue](#auto-continue) |
| `chatq <title> -Attach a.png, b.pdf` / `-Paste` | send files, a screenshot or the clipboard with the prompt |
| `chatq <n>` | open queued prompt *n* in the editor — edits count until it is sent |
| `chatqlist [-Board] [-All]` | what is queued, when it sends, what ran, the usage |
| `chatqlist -Worktrees` | the worktrees chatq made: branch, what each holds, its job's state |
| `chatqrm <n> [-Force]` / `chatqrm -Finished` | drop a job; `-Force` cancels a running one / drop every job that is done, skipped, failed or needs input |
| `chatqrm -Worktrees` | remove the clean worktrees of finished jobs; a branch with commits stays |
| `chatqrun [<n>] [-Now] [-First] [-Foreground] [-Stop] [-Mode <m>] [-Sandbox <s>]` | requeue *n* (in a mode, or in a sandbox for a Codex job), move it up, stop waiting and try now, run the watcher in this console to watch, stop the watcher (a run under way ends cancelled, with no alert) |
| `chatqlog <n> [-Raw]` | what a run did |
| `chatrun "<command>" [-Name <n>] [-Cwd <dir>]` | run a long command in the background, hidden, past this chat and this shell; not `chatqrun`, which starts the queue ([runs](#runs)) |
| `chatrun -Wait <ref>` / `-Stop <ref>` | say nothing until a run ends, then how it ended, with its own exit code / end it and the processes it started |
| `chatruns [-All] [-Json]` | the runs that are open and those that ended in the last day; `-All` every one still kept |
| `chatnotify [-Setup] [-Pair] [-Test]` | desktop, phone and command alerts, and replies from the phone; `-Setup` has all of it in a window (Windows) |
| `chatoverlay [-Stop] [-Collapse] [-Refresh] [-Console] [-Theme dark\|light\|system] [-Print]` | every open chat, the queue and live usage in a panel that stays on top; `-Console` opens the console; every other flag (`-Unlock`/`-Lock`, `-Reset`, `-AutoStart`, `-Opacity`, `-Rows`, `-Recent` ...) is in [The overlay](#the-overlay); `charlie`, its name from 0.10.11 to 0.11.10, still works |
| `chatconsole` | all of the above in the panel, grown into a console: write, send next or queue, continue, new chats; Esc for the panel again (Windows) |
| `chatproviders` / `chatindex [-Provider claude\|copilot\|codex\|gemini\|antigravity] [-Force]` | which tools were found, and the `claude` / `codex` / `agy` each runs with: its path, version, and whether it came off PATH or is the VS Code extension's copy / rebuild the index; `-Force` discards the cache and re-reads every transcript |
| `chatinstall [-Force] [-NoRestart]` / `chatuninstall [-All [-Force]]` | add to, or drop from, your profile; `-Force` rewrites the line anyway / with `-All`, deletes the archive too; `-NoRestart` leaves a running watcher and overlay alone |
| `chat` | cheat sheet |

`chatrm` and `chatarchive` flags: `-Force` `-AllProjects` `-NoWait`
`-DropJobs` `-Provider claude|copilot|codex|gemini|antigravity`. `chatrm` has no `-Archive`
any more: it stops and points at `chatarchive`. `chatrm` and `chatarchive`
wait by default until the project's chats are quiet; `-NoWait` returns at
once, and `-WaitForIdle` is still accepted, doing nothing more, for old
scripts. `chatfind` takes `-Provider`, `-AllProjects`, `-Deep` (match
anywhere in the transcript) and `-All` (include subagent transcripts).

Verb-noun names work too, for `Get-Command` and Tab: `Find-Chat` =
`chatfind`, `Remove-Chat` = `chatrm`, `Get-ChatProvider` =
`chatproviders`, `Update-ChatIndex` = `chatindex`.

`chatq` flags: `-WhatIf` (show the pick only), `-Mode auto|acceptEdits|…`
(a Claude chat), `-Sandbox read-only|workspace-write|danger-full-access`
(a Codex chat), `-Model <name>`, `-First`, `-At 13:00` / `-In 2h`, `-AllProjects`,
`-Provider claude|codex`, `-Attach <files>`, `-Paste`, `-New <folder>`, and
`-AutoContinue on|ask|off|always|never|default`, which goes alone.
A `-Model` holding a space, `"` or `%` is refused as it is queued: no
model's name has one, and npm's `claude.cmd` runs through cmd.exe, which
cannot pass a `"` or a
`%name%` at all. Anything else cmd would act on - `& | < > ^ ( )` - is
quoted for it. A job queued with such a model before this check, or one
whose data folder path holds a `"` or a `%name%`, fails with the reason
when its turn comes; the jobs behind it go on.

```powershell
chatfind commit | Select-Object Provider, Title, Id, Age
```

## Find and delete

Claude Code, Copilot Chat, Codex, Gemini CLI and Antigravity's CLI keep every chat on disk, and none offers a
per-chat delete: `claude project purge` works a whole project at a time, and
archiving in VS Code only hides a chat. `chatrm` deletes one chat, whichever
tool wrote it.

Type any part of a title — no quotes, no id, no exact spelling — then press Tab:

![The prompt reading "chatrm upload", with the Tab key drawn under it, beside the chat panel's session list, which holds a chat named "Flaky upload test"](docs/demo-1-type.svg)

Tab fills in the whole argument, quoted for you, with the chat's age and which
match it is: `(1d)` since it was last touched, `#1/1` the only chat that matched.
Then Enter:

![The same prompt, now reading "chatrm 'Flaky upload test' (1d) #1/1", with the Enter key drawn under it](docs/demo-2-tab.svg)

![The chat reported deleted, followed by a note that the session list is cached and needs a window reload, while the panel still lists the chat](docs/demo-3-deleted.svg)

The panel still lists it until the window reloads — VS Code caches the session
list (**Ctrl+Shift+P → Developer: Reload Window**, or the
[extension](#chats-open-in-vs-code-and-the-extension) offers a button). A tab
the chat had open closes at once, with the extension
([A deleted chat's tab](#a-deleted-chats-tab)). After the reload it is gone
from the list too:

![The panel's session list after a window reload, no longer listing the deleted chat](docs/demo-4-reloaded.svg)

### Tab

Tab fills in the **whole argument**, not the word under the cursor — for
`chatrm`, `chatarchive`, `chatfind` and `chatq` alike:

```
chatrm gitign<Tab>     chatrm 'Gitignore file' (21d) #1/2
(down)                 chatrm 'Gitignore rules' (5d) #2/2
```

Tab/down for the next match, Shift+Tab/up for the previous, Enter runs it,
Ctrl+Space opens the full list. Hex matches ids. Subagent chats are left out
unless `-All`, and `chatq` is never offered a Copilot chat. Opt out with
`$ChatNoKeyBindings = $true` before the dot-source.

### Deleting is permanent

Titles match on **substring**, so part of a title is a search, not a choice —
`chatrm Haiku` matches *Haiku ChatGPT Opus Astra*. So a fragment never deletes
on its own:

- **Part of a title:** Enter fills the match in, the way Tab would, and has to be
  pressed again on the full title. Where no key handler reaches — a script,
  `-NoProfile`, no VT — it asks `delete permanently? y / Enter = yes`.
- **A whole title** deletes. Typing all of it is the decision.
- **An id** deletes. An id is exact.
- **`-Force`** skips all of the above.

Esc backs out. Two chats sharing a title and an age are the one case where the
line adds the project and size, since nothing else tells them apart. With no VT
it falls back to a numbered list and a typed y/N.

There is no recycle bin. `chatrm` removes the transcript and everything it
leaves behind — for Claude the sidecar folder (subagents, tool results),
`file-history`, `session-env`, `tasks`, `debug`, the security, telemetry and todo
files, a background job's folder, and its plan file when no other chat in the
project shares it; for Copilot `chatEditingSessions`. The inventory follows
[claude-chats-delete](https://github.com/ataleckij/claude-chats-delete)'s. The
leftovers go only once the transcript is really gone: on Windows a chat a live
window still holds open fails as `LOCKED`, and keeps all of it. Only Windows
holds a file against deletion: elsewhere the delete succeeds, and that window
goes on writing to a file no longer on disk.

A chat with a prompt queued for it by `chatq` is kept, and the job named;
`-DropJobs` drops the jobs first.

### Scope

Titles match chats of the directory you are standing in — Claude by its project
slug, Codex, Gemini CLI and Antigravity by the whole folder the chat ran in, Copilot by the
folder name — so a sibling repo never answers for this one, not even `D:\b\app`
for `D:\a\app` with Codex. `-AllProjects` widens it. Ids skip scoping: one id is one chat. A
Codex chat indexed before the index kept its folder goes by the folder name
until the next search reads it again, which it does once.

### Gemini CLI chats

Gemini CLI's chats (`~/.gemini/tmp/<project>/chats/session-*.jsonl`, from its
v0.39 on) are found by `chatfind`, listed by `chatproviders` and `chatdigest`,
and deleted by `chatrm`, with `-Provider gemini` to narrow any of them. A
chat's title is the summary Gemini CLI wrote for it, else its first message;
its folder is the project's, read from `~/.gemini/projects.json` or the
`.project_root` file in its tmp folder. `GEMINI_CLI_HOME` is the folder that
holds `.gemini`, as it is for the CLI. Only the files at the top of `chats/`
count: a subagent's, a half-written one and the older `.json` sessions are
left out, as is a project folder named by a hash, which has no path to
show (it is listed with `-AllProjects`, under the group `gemini`).

It is read-only so far. `chatrm` deletes the file and its index row, and leaves
what the project keeps beside it (`logs.json`, checkpoints, `shell_history`).
`chatarchive` keeps the chat and says so; `chatq` cannot queue a prompt into
one, and the overlay does not show it. A chat Gemini CLI is writing is not
checked for: delete one after its turn ends.

### Antigravity CLI chats

The chats of Antigravity's CLI, `agy` (`~/.gemini/antigravity-cli/brain/<id>/.system_generated/logs/transcript.jsonl`),
are found by `chatfind`, listed by `chatproviders` and `chatdigest`, with
`-Provider antigravity` to narrow any of them. `chatrm` deletes one through
agy, and `chatarchive` keeps one (an Antigravity chat is never archived).
`chatrm` runs `agy conversations clean --yes <id>`, which deletes the chat's
`.db` but leaves its `brain\<id>` folder, the one chatq lists the chat from;
chatq then deletes that folder too, and says `deleted`. It keeps the chat,
with its reason, where agy has it open (`open in agy - close it there
first`), where chatq cannot tell whether it does, where there is no `agy`,
where agy exits with an error (chatq says only the exit code, never agy's own
words, which can hold a path or a name), where agy answers but leaves the
`.db`, and where the folder is not exactly the one agy lays out
(`brain\<id>` with a GUID name, beside a `conversations` folder). A chat agy
has already cleaned ("not found") loses only its folder, so `chatrm` again
finishes one that said `LOCKED` because a process held its transcript. A
chat with a prompt queued for it is kept as any chat is (`-DropJobs`). A
chat's title is the one agy gave it, else its first prompt (a `--mode plan` chat's `/plan ` is left off);
its folder is the first one `conversation_summaries.db` names, else the one
`cache/last_conversations.json` says it was last in. That db is read through
Windows' own `winsqlite3.dll`, from a copy under `data/` that is deleted at
once, so agy's file is never opened; with no folder found the chat is listed
under the group `antigravity` (shown with `-AllProjects`), and a chat the db
marks killed is left out. `GEMINI_CLI_HOME` moves chatq's reads, as it does
for Gemini CLI; `agy` itself ignores it. The chats of the VS Code sidebar
(`~/.gemini/antigravity/`) are not read.

**Queueing into one.** `chatq <title|id> -Prompt <text>` queues into an Antigravity
CLI chat as into a Claude or Codex one. The watcher runs `agy -p <prompt>
--output-format stream-json --conversation <id>` in the chat's folder:

- **Which agy:** `CHATQ_ANTIGRAVITY`, else `~/.gemini/bin/agy.exe` - never
  one on PATH, nor the VS Code extension's copy, which keeps the sidebar's
  store. `chatinstall` and `chatproviders` name it.
- **Mode:** `default` passes no `--mode`, so your own agy preset decides;
  `plan` and `acceptEdits` pass `--mode plan` and `--mode accept-edits`.
  `bypassPermissions` and a Codex sandbox are refused. `-Model` passes
  `--model`.
- **Sign-in:** `GEMINI_API_KEY` and `GOOGLE_API_KEY` are cleared for the
  run, so it is agy's own login that runs, not a key the watcher's shell
  happened to have.
- **The prompt** rides on the command line (agy reads none on stdin): one
  past about 32,000 characters fails "prompt too long for one Windows
  command line". Windows only for now.
- **The outcome** is agy's `result` event: `SUCCESS` with exit 0 is done,
  unless agy refused an action itself (a write outside the folders it may
  touch): then the job needs input, "denied Edit" in agy's own word for
  the action, as a Claude run's denial does.
  Anything else fails with the result's `error`, else agy's `AGY_ERROR`
  line, else its first stderr line; a `--print-timeout` reads "timed out";
  a dropped connection is retried as a network failure. agy's limit and
  sign-in texts have not been seen yet, so no run is read as limited or
  signed out, and no probe turn is asked before one.
- **Never a chat agy has open.** agy lets a second process write into a
  chat beside the first. So before each run chatq tries to open the
  chat's `presence/<id>.lock`, which any agy holding the chat keeps open
  with no sharing. While that fails, the job waits (`open in another
  Antigravity session - close it there`), as told in [A queued run takes the tab's place](#a-queued-run-takes-the-tabs-place).
- **What it did:** the console's **Log** and the job's VS Code watch tab
  show the run as it goes: its start (`session <id> · <folder> ·
  Antigravity`), each reply, each tool with its command or file (a failed
  one with agy's error), and the end (`SUCCESS · 3 turns`, after
  `timed out`, the error, or what agy refused). Its run-start line names
  the chat's model, as a Codex one does.

**A new chat.** `chatq -New <folder> -Provider antigravity -Prompt <text>`
queues a prompt for an agy chat that does not exist yet. Its first run is
`agy -p` with no `--conversation`: agy makes the chat and names it in its
first line, and the job takes that id at once, so a run cut short later
is resumed into the chat it made, never started twice. The queued line
says so (`its first run makes the chat; agy --conversation <id> opens it
once chatq has the id`). As for a Claude one: the editor without
`-Prompt`, `-Mode` (`default`, `plan`, `acceptEdits`), `-Model`, `-At` /
`-In`, `-First`, `-Attach`, `-Paste`. Not `-Worktree`, which is Claude's
alone, and not one `-New` for two providers. The console's and the
phone's **+ New chat** stay Claude's.

**Usage and its limit.** The overlay asks `agy usage --json` for the
week's figure: no model turn, no chat, about 5 seconds. It shows as
`Antigravity week 10%` among the usage lines, and as a gauge with an `Ag`
mark while an Antigravity chat is open or its week was spent within the
last 5 hours, in the sidebar too ([the overlay](#the-overlay)). A
queued Antigravity job waits while that week is used up: `chatqlist` and
the board read `Antigravity limited until Thu 18:00 (weekly)`, and it goes
a minute after the reset. The [usage reserve](#a-usage-reserve) holds it
too, on the `week` share. This needs the overlay running and its figure
under 30 minutes old: with the overlay closed nothing is held, and a run
that hits agy's limit fails as before, with agy's own words. agy's limit,
sign-in and 429 texts have not been seen yet, so a run that ends that way
is not read as limited.

**Not yet:** the sidebar's own chats, which keep their conversations in the
hub store (`~/.gemini/antigravity/`) and are not listed, queued or
deleted (docs/antigravity-spec.md round R5, its
other half); the overlay's delete chip for an Antigravity chat; and
Antigravity in `chatqlist`'s, the phone's and the alerts' usage line (the
overlay's gauge and the block only). The phone lists no Antigravity chat to
open; a queued Antigravity job shows in its queue.

### Ghosts

A chat still listed in the panel is one the window is tracking, and the window
writes it back as an empty stub when it reloads. A `FileSystemWatcher` takes that
stub back the moment it lands, and `data/rewritten.txt` remembers the delete for
shells that were not open at the time, for 7 days. Either only removes a file
still a stub, so resuming that chat for real keeps it. Archived chats are
filtered out of that list and never tracked, so they stay deleted first time.
`chatclean` sweeps whatever slips past, in a checkbox list (space toggles, `a`
selects all) so the ghosts go in one pass; `-Force` skips the list and
deletes every ghost found.

### A deleted chat's tab

A Claude chat open in a VS Code tab kept that tab after `chatrm`, on a
chat no longer on disk. So before a Claude chat goes - by `chatrm`,
`chatclean` or the overlay's delete - the script reads every window's
`data/open-tabs/` file and names, in its reload request, each window that
has the chat as a tab. That window closes it, whatever its folder and
even when it is the tab in front, and its reload offer reads *Deleted "Old
chat" and closed its tab. Reload to refresh the chat list?* The reload is
still asked for: Claude Code's chat list is cached.

A tab is known only by its label, so the window closes one only when it
is sure, right before the close: one Claude tab there has that label, no
other chat of the folder would carry it, and the chat is not working or
waiting on you - `chatrm` does not ask that itself. Anything less sure
leaves the tab, and one notice names the chats whose tabs were left:
close them yourself.

**A label two chats share** is asked. When no window's file lists the chat
but a window's file lists its label, the delete asks that window to reveal
the chat's own panel and close the tab that comes forward. It waits up to
4 s, and only in this case. A chat that is working is never closed. If the
window cannot be sure, the delete still goes ahead and says so: its tab in
that window may still be open, close it there.

Left without a word:

- a tab the window's file never listed and whose label it does not list
  either - an untitled one, or a chat older than its folder's newest
  200 ([Tabs with no process](#chats-open-in-vs-code-and-the-extension));
- every tab, when the window only sees the request as it starts, or over
  2 minutes after it was written;
- a chat in the side bar, and Codex and Copilot tabs.

`chatarchive` closes nothing: it refuses a chat open in a window.

### Reloading safely

A reload restarts every extension in the window, so one taken mid-answer loses
that answer — and every workflow and background agent that chat started dies
with it. While a VS Code window is up, every delete ends by waiting for a safe
moment — nothing in the project's chats written for a minute — and then says
`all project chat is idle - safe to reload now`. The wait blocks the shell;
Ctrl+C stops it, and `-NoWait` only says whether now is safe and returns. The window's Reload offer says the same (see
[the extension](#chats-open-in-vs-code-and-the-extension)).
Showing a queued run's chat fresh is no reload: the chat opens in an editor
tab of its own, and nothing else in the window restarts. It still acts
without asking only on the same judgement.

What counts as a chat still working, in this project:
- **Claude says so.** `claude agents --json` lists every chat open in a window as
  `busy` or `waiting` (a permission prompt).
- **Work sent to the background.** The turn that starts a workflow or a
  background agent ends at once, so the chat can read as finished while the
  work goes on. Its transcript is searched for a start with no
  `<task-notification>` after it. Not every end sends one, so three more
  count as ends: a `TaskStop` of that task; for a workflow, its run record
  in `workflows/` beside the transcript, which Claude Code writes as the run
  ends - through Claude Code 2.1.283 an interrupt of the turn that started
  it killed it silently, while 2.1.291 lets it run on to its report; for an
  agent, its own transcript ending its turn. Only starts since the chat's
  process began count, because anything older died with an earlier process.
  A background shell does not count: it may be a server that never stops.
- **The transcript itself**, for Codex and for chats Claude does not list.
  A turn written in the last minute counts - by the time the record
  carries, not the file's date: a window reloading, or a chat's process
  starting or ending, writes records with no turn in them (its cost, its
  mode) to every chat it had open, which read as work for a minute after
  a delete. So does an unanswered `tool_use`, because a chat parked on a
  permission prompt writes nothing.

The extension asks the same of one window's chats, wherever their folders,
right before it reloads the window, for a queued run or for a new version
of itself ([When chatq itself
updates](#chats-open-in-vs-code-and-the-extension)).

### A digest of the day

```powershell
chatdigest                  # the chats that moved in the last day
chatdigest -Since 12h       # or 90m, or a time like 09:00
```

The chats that did anything since then, newest first: their project,
whether each is working, waits on you or is idle, the last prompt typed
and what the queue's jobs for it did (from `data/logs/jobs.log`). One
screen, eight chats; a count says how many more there were.
`-AllProjects` and `-Provider` work as `chatfind`'s do
([Get-ChatDigest](src/chatrm.ps1)).

## Archive and restore

```powershell
chatarchive 'Old experiment'         # out of the way, not gone
chatrestore                          # what is archived
chatrestore 'Old experiment'         # back where it was
chatarchive -OlderThan 25 -WhatIf    # which chats have sat idle over 25 days
chatarchive -OlderThan 25            # put those away, asked once
```

- **Before Claude Code's own cleanup:** Claude Code deletes a chat left
  idle longer than `cleanupPeriodDays` in its `settings.json`, 30 days
  unless set. `chatarchive -OlderThan <days>` puts away every Claude chat
  of this project (all projects with `-AllProjects`) whose transcript has
  not been written in that many days. Claude Code's cleanup never looks
  in `data/archive`. It says the cleanup's days first, lists the chats
  oldest first, and asks once for the whole list; `-Force` skips the
  question and `-WhatIf` only lists them. A title narrows the list. Each
  chat goes as `chatarchive` would put it away alone, so one open in a
  window or with a job queued is kept, saying why. Claude chats only.

- **Claude:** the transcript and its leftovers move into
  `data/archive/claude/<id>/`, with a manifest of where each came from.
  `chatrestore` moves them back — replacing the empty stub the window may have
  written there meanwhile, never a real chat — and the panel shows it after a
  window reload. A chat still open in a window is not archived: it would go on
  writing to the old path.
- **Codex:** through Codex's own `codex archive` / `codex unarchive`, since Codex
  keeps thread state in its own databases. `chatrestore` lists what
  chatarchive archived, and threads in Codex's `archived_sessions` folder when it has one.
  A thread at work is kept, as an open Claude chat is: one whose rollout got a
  record in the last minute ("Codex is writing to it"), or whose last turn
  started and has not ended — a turn waiting on an approval or inside a long
  command writes nothing for minutes. Codex keeps no list another process can
  read of which threads its panel has open, so a thread open there but idle
  is archived all the same. A turn left open by a codex that was killed - a
  job stopped, a window reloaded mid-turn - does not hold the thread: on
  Windows a rollout no codex holds open has no turn going, a later turn
  ends it, and anywhere a rollout untouched for 12 hours has none. `codex archive` runs on the
  Codex home the thread's rollout is under, and the archive keeps that home
  for `chatrestore` - not whatever `CODEX_HOME` says by then.
- **Copilot:** VS Code archives those itself, from its chat list. chatq never
  touches that list (`hiddenSessionIds`).

`chatuninstall -All` refuses while the archive holds anything — it is the only
copy — unless `-Force`.

## Queue prompts for when the limit resets

The VS Code panel queues a message you send while Claude is working. What it
won't do is hold one you send while the subscription limit is used up: that is
refused with *"You've hit your session limit"* and dropped. So you wait, and at
the reset you go round every chat typing again. `chatq` is the queue for that
moment:

```
PS> chatq 'Parser rewrite and plugin unification' -Prompt 'Also update the changelog'
  -> 'Parser rewrite and plugin unification' (2h)  claude · exact title
     auto (as the chat last ran) · D:\src\parser
  queued #1  sends 13:01 (five_hour limit resets 13:00)
```

### Long prompts, files and screenshots

- **Long text, quotes, anything:** leave `-Prompt` off. An editor tab opens on
  the prompt file; paste anything into it — quotes, newlines, `$`, Hangul — then
  save and close it. `chatq <n>` reopens it, and edits count until it sends.
- **Files:** `-Attach a.png, spec.pdf, notes.txt`, with commas — after a space
  the next name would be read as part of the title — or `-Attach .\shots\*.png`.
  They are copied into the job (`data/queue/<id>/`) at once, so the originals
  can move or change; one missing or locked queues nothing.
- **The clipboard:** `-Paste` takes what is on it now — a screenshot, files
  copied in Explorer, or text, which becomes the prompt or goes under the one
  given. Windows only.
- **In the editor tab,** Ctrl+V pastes a screenshot into the prompt. VS Code
  saves it beside the prompt file, in `data/queue/`, and chatq moves it into the
  job. A link to any other file is left as it is: it names that file where it
  is, for the chat to open — or change — there, not a copy of it. A screenshot
  pasted into a tab you then cancelled has no job to go to: the watcher removes
  it once it is a day old and no prompt links to it — never sooner, since
  another shell's tab may be taking one at that moment.
- **Forgot one?** `chatq <n> -Attach shot.png` (or `-Paste`) adds to job *n*
  while it waits.

| | images (png, jpg, gif, webp) | other files |
|---|---|---|
| Claude | named under the prompt; Claude Code opens each with its Read tool and sees the picture | named under the prompt; it reads text, code and PDF |
| Codex | attached with `-i`, as if pasted into the chat | named under the prompt |

What goes under the prompt reads `Attached files - read each one:`, then the
paths. A "continue" sends none — they went with the prompt. `chatqlist` counts
them (`+2 files`); delete one from the job's folder to drop it, and `chatqrm`
removes them with the job. Over 10 files or 20 MB draws a warning: each one
costs context, and usage.

### A new chat

`-New` queues the prompt for a Claude chat that does not exist yet, in that
folder — `.` for the one you are in; a relative one is taken from where
PowerShell is:

```
PS> chatq -New . 'Release notes' -Prompt 'Draft the release notes from CHANGELOG.md'
  -> a new chat 'Release notes'  claude
     default (as a new chat starts) · D:\src\parser
     anything that would ask is denied unattended - -Mode auto or acceptEdits lets it edit
  queued #4  sends 13:01 (five_hour limit resets 13:00)
     its first run makes the chat; then chatq 3f9c2a1b writes to it, and claude --resume 3f9c2a1b-... opens it in a terminal
```

With permissions from the phone on and ready, that line reads "anything
that would ask goes to your phone" instead; on but not ready, it says
"is denied unattended" and why.

The name is optional: without it the prompt's first line names the chat.
Everything else is as for any chat — the editor without `-Prompt`,
`-Paste`, `-Attach`, `-Mode`, `-Model`, `-At` / `-In`, `-First`, `-WhatIf`.
Not with `-Continue`, which has nothing to continue, and never a Codex
chat. The first run is `claude -p --session-id <id> --name <name>`, so the
id is known from the start; VS Code's chat list does not show a chat
started that way, which is why chatq names the id to reach it by. The
console's **+ New chat** and the phone's do the same.

`-Provider antigravity` makes it an Antigravity CLI chat instead
([a new one](#antigravity-cli-chats)), from the shell only.

### How it picks the chat

It picks when you queue, not when it sends — you are at the keyboard now and gone
later, so the pick is printed while a wrong one can still be undone
(`chatqrm <n>`).

1. **An id** (hex, at least 6 characters) is that chat.
2. **A title** is matched in this project first — *exact*, then *contains*, then
   *every word in any order* — and in every project only when this one has none.
3. **Nothing matches:** the candidates are this project's chats. It never guesses
   across projects, and standing in no project at all it refuses unless
   `-AllProjects`.
4. **Several candidates:** the newest wins, unless others were active within 5
   hours of it — one limit window — and then the most relevant one does: the
   cosine of character pairs between what you typed (and the prompt) and each
   chat's title and prompts. Pure PowerShell, no model call, Hangul and English
   alike. The runner-up and both scores are printed.

A Copilot chat is found but refused: no CLI can resume one.

### When it sends

- **The reset time** comes from the record Claude writes into the transcript it
  cut off, or from Codex's rate-limit snapshot.
- **A probe goes first:** a throwaway `ok` that saves no session, asked with the
  model the run will use. Sending the real prompt while still limited would
  plant it, and an error after it, in your chat. Codex's is asked at low
  effort, whatever `config.toml` sets - and only after the account's own
  figures, asked of `codex app-server` with no turn, leave it unclear: a
  window still full, or a limit the server says is reached, waits with no
  turn spent, and the watcher's log says `no turn spent`. Room left is
  never taken as a yes on its own: an overload, a refused login or one
  model's own limit shows only in a turn.
- **In queue order** — oldest first, `-First` starts next. Jobs of different
  chats go side by side, up to `parallel` at once (4 unless `data/config.json`
  says otherwise; `"parallel": 1` is one at a time), even in one folder: two
  runs in one repo can meet over git's lock or the same files, and `"parallel":
  1` is how to avoid that. Two jobs for one chat go one after the other. This
  is chatqd; the PowerShell watcher runs one job at a time.
  A continue - `-Continue`, the console's **Continue**, the reset ask,
  the phone, [auto-continue](#auto-continue) - goes ahead of the prompts
  waiting: it only picks up work the limit cut off, so it never waits
  behind prompts queued for other chats. Several go in the order they
  were queued, and a job put first still goes ahead of them.
  A Claude job never waits behind a Codex limit, nor one account behind another.
  The chats one limit cut off, continued at its reset, go side by side, up to
  `parallel` - each says `sends 13:01`; past that, or behind a job of the same
  chat, `after #n`.
- **In the permission mode the chat last used**, `-Mode` overriding it for one
  job, and on the chat's own model, `-Model` overriding that. Anything that would
  ask a question is denied, since nobody is there to answer. A Codex chat has
  a sandbox instead of a mode: `-Sandbox` picks one for the job, and `-Mode`
  on a Codex chat - or `-Sandbox` on a Claude one - is refused, nothing
  queued (see [Codex](#codex)).
- **With the chat's Ultracode and session-only effort.** Claude Code
  keeps Ultracode (workflows on every task), and an effort level set for
  the session only - max always, or a level `/effort` set `(this session
  only)` - in the running process alone, so a run started plain would
  drop them. chatq reads them from the chat's transcript and starts the
  run with them: Ultracode as `"ultracode": true` in the run's own
  settings, the level as `--effort`. Only on the chat's own model: never
  with `-Model`, never a new chat's first run, never Codex; and no level
  where `CLAUDE_CODE_EFFORT_LEVEL` is set - in the watcher's environment,
  or in the `env` of the user's or the project's settings - which outranks
  `--effort`. Ultracode only where nothing asks before a Workflow: auto or
  bypassPermissions mode, or a `Workflow` (or `Workflow(*)`) allow rule in
  the settings the run loads - the user's `settings.json` in the job's
  config dir, the project's `.claude/settings.json` and
  `.claude/settings.local.json`. Otherwise Claude Code asks before each
  Workflow and nobody can answer a run, so it goes without, and its
  history says why: `Ultracode left off (default mode asks before each
  Workflow)`, or `(the project settings deny Workflow)` for a deny or an
  ask rule, which hold it back in every mode. Plan mode leaves it off
  whatever allows it. The job's history, `watcher.log`, the console
  (`running since 12:04, with Ultracode, at effort max`) and the live
  view say what the run was started with; as it ends, chatq reads what it
  took from the run's own records - an `ultra_effort_exit` it wrote, the
  effort on its first turn - and puts the job right: its end in the
  history then says `Ultracode not taken`, or `ran at effort high, not
  max`. A level saved as the default needs nothing: it comes back by
  itself.
- **Background work runs in the foreground.** A queued Claude run is
  `claude -p`, and print mode kills a background shell 5 seconds after the
  turn ends (Claude Code 2.1.283): a test suite the run sent to the
  background died unseen. So each run gets, unless the watcher's own
  environment sets it already, `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` - no
  `run_in_background`; the command runs in the turn - `BASH_MAX_TIMEOUT_MS`
  an hour and `BASH_DEFAULT_TIMEOUT_MS` 30 minutes, so a long suite fits,
  and `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` an hour, how long print mode
  waits for a workflow or agent the run started (10 minutes by default).
  A run still waiting on such work at chatq's own 4-hour limit, after a
  turn that ended well, counts as done, its alert saying the background
  work was cut off at the deadline. Work print mode stopped waiting for
  at its own hour is cut off the same way, and the alert names it: `cut
  off as the run ended: workflow away-run (run wf_8bfbfccc-95e)` - the
  run id resumes it from its cache.
- **A hook's deny is no question.** A call one of your own PreToolUse
  hooks blocked - in the turn, or in an agent of a workflow it started -
  waits on nobody: the turn reads the hook's words and goes on. The run
  ends `done`, its alert saying `a hook blocked Workflow, Bash(...)`;
  only a permission rule's deny still makes it `needs input`.
- **Not while the chat's own work is out.** A chat whose own process - a
  VS Code tab, a terminal - still has an agent or a workflow it started
  waits, as a busy chat does: the work would wake the chat and write beside
  the run. So does one with a background command still running under its
  process, but 20 minutes from the command's start at most - a dev server
  never ends. Then the run goes in beside the chat, its tab left open,
  since closing it would end the server; a shell-only wait never counts
  toward the 24-hour give-up. `chatqlist`, the overlay, the console and the
  phone's board say `waits for a background command (since 14:02)`, in
  the same words everywhere. The job's history says each change of what
  it waits for - the command done and the chat busy with a turn instead
  too.
- **Needs input:** a denied tool, or plan mode stopping at a plan, parks the job
  and the queue moves on. `chatqrun <n> -Mode acceptEdits` sends it a "continue"
  in a mode that allows it; `chatqrun <n> -Sandbox <word>` runs a Codex job
  again in that sandbox. Or answer it in the chat itself: once anything is
  typed there after the job stopped - in VS Code, a terminal, or by a later
  job - the overlay skips the job, `answered in the chat`, as a reply from
  the phone skips one, and nothing says it needs you any more. With the
  overlay off, `chatqlist` and the phone's **Status** do the same as they
  list: a job whose chat you went on in is skipped before it is shown.
- **A limit hit again mid-run** puts the job back; if its prompt had reached the
  chat, the retry is a "continue", never the prompt twice.
- **`API Error: 529 Overloaded`** (any 5xx) is Anthropic's side. The job goes back
  and chatq watches <https://status.claude.com> every minute, resuming the moment
  Claude Code is `operational` again; one the page never shows is retried after
  1, 2, 5 and 10 minutes, then every 15. One alert, and a reminder at 6 hours.
- **A Codex overload** - a 5xx ("exceeded retry limit, last status: 503"),
  "high demand", a model "at capacity" - goes back the same way, but with no
  status page read it is only tried again: after 1, 2, 5 and 10 minutes, then
  every 15, saying "when Codex is back". Only what the turn failed with counts,
  never codex's own log noise on stderr; the wording is codex-cli 0.159.2's,
  and an overload worded otherwise still fails the job.
- **A dropped connection** is retried after 1, 2 and 5 minutes, then fails.
- **A refused login** — an expired login, or a subscription that ran out, which
  the API turns down the same way — holds that account's jobs, with one alert
  that quotes what Claude or Codex said: `Claude login refused: OAuth token has
  expired. (401)`. They go once the login works again; chatq looks every 15
  minutes.
- **A job that keeps breaking before any reply** gives up after `maxRetries` (5)
  tries in a row. A long task that gets through several limit windows moves on
  each time and is never stopped by this.

Chats you left cut off — by the limit or a 529 — show in `chatqlist`, and
`chatq <title> -Continue` queues one - or, once the limit is over, the
overlay [asks](#when-the-limit-is-over), or with
[auto-continue](#auto-continue) on it is done by itself. A continue chatq
queued itself is dropped if the chat moved on meanwhile, and so is a
`-Continue`; one you ask for again with `chatqrun <n>` is always sent.

### A usage reserve

```powershell
chatq -Reserve '5h=20,week=15'    # keep 20% of the 5h window and 15% of the week free
chatq -Reserve off
```

A reset can let several queued prompts and auto-continues go at once,
and they can spend a new window before you sit down. With a reserve,
queued jobs, auto-continues among them, wait while a window has used
its share: with `5h=20`, a job waits once the 5-hour window is at 80% or
more, until a minute after that window resets. `chatqlist` says why:
`17:01 (keeps 20% of 5h)`. Only the 5-hour and the weekly window count,
not a model's own week; for an Antigravity job, `week` is agy's weekly
bucket. A job sent now from the console or the panel
still goes; `chatqrun -Now` does not lift the reserve, but
`chatq -Reserve off` does.

The figure is the overlay's live usage. With the overlay closed, or its
figure stale or over 30 minutes old, nothing is held and the queue
works as without a reserve. The setting is `usage.reserve` in
`data/config.json`.

### Jobs for spare quota

```powershell
chatq 'Parser rewrite' -Prompt 'Run the full test suite and fix what fails' -WhenSpare
chatq 'Parser rewrite' -Prompt 'Update the changelog' -WhenSpare 45
```

A usage window that resets unused is quota thrown away. A job queued
with `-WhenSpare` stays queued until the last 30 minutes of the Claude
5-hour window (`-WhenSpare 45`: the last 45; 5 to 120), and goes then
only if that window still has quota left. `chatqlist` says
`waits for spare quota, from 14:20`. A window at or past 100 minus the
[reserve](#a-usage-reserve)'s 5h share is used up: the job waits for its
reset and a minute, then for the last minutes of the next window.
With `-Every`, each repeat waits for spare quota too.

The figure is the overlay's live usage, as the reserve's is, but a
reserve lets a job go with no figure and this does not: with the overlay
closed, or its figure stale or over 30 minutes old, or no 5-hour window
ahead, the job waits, `chatqlist` says why, and chatq looks again every
5 minutes. It never runs blind. Claude chats only: a Codex job is
refused, as Codex's limit is not read here, and so is an Antigravity one
(`-New -Provider antigravity -WhenSpare` says "nothing queued"; before
1.6.7 it ran at once instead). The minutes are read from
the line as typed, so a call from a splat or a wrapper has none to read
and gets 30, and says so. Both watchers hold it alike
([Get-ChatqSpareHold](src/queue.ps1),
spare::hold).

### The files a turn changed

```powershell
chatchanges                          # this project's newest Claude chat, its last 5 turns that changed files
chatchanges 'Parser rewrite' -Turns 10
chatchanges -Since 09:00
```

For each turn, newest last: the time and the first line of the prompt,
then each file it edited, by its path from the chat's folder, with the
number of edits and `created` where a Write made it. A file a subagent
changed is counted, in the turn that was current when it did, marked
`(2 by subagent)` ([Get-ChatTurnChanges](src/chatrm.ps1)). `-Since`
alone lists every turn since then. It reads the transcript's Edit,
MultiEdit, Write and NotebookEdit calls that the tool did not refuse, so
a file changed by a command - a Bash `sed`, a formatter, `git` - is not
on it, and a Codex chat is not read: the command says so.

### The prompt cache's clock

```powershell
chatcache                  # this project, the last 24 hours
chatcache -AllProjects
```

Claude keeps a chat's prompt cached for 5 minutes from the request that
brought its last reply, not from the reply, which a long answer writes
minutes later; 1 hour for a chat that writes the longer cache, and each
request that reads it starts the time again. Resumed while warm, the prompt comes back
cheap; once cold the whole of it is paid for again. The list is the
chats still warm, soonest to run out first: the time left, which cache
it is and the tokens in it, which a cold resume sends again; a chat at
work is shown as that, with no countdown, and the cold ones are
counted ([Get-ChatCacheState](src/chatrm.ps1)). Read from the
transcripts, so it is a good guess, not Claude's own clock. Claude only;
`-Provider codex` says so.

### A chat in a worktree

```powershell
chatq -New D:\src\site 'Fix the parser' -Prompt 'Make the failing parser tests pass' -Worktree
chatqlist -Worktrees
chatqrm -Worktrees
```

Two chats in one checkout edit each other's files. With `-Worktree` the
new chat's first run makes a git worktree beside the repo,
`D:\src\site.chatq-worktrees\12-fix-the-parser`, on a new branch
`chatq/12-fix-the-parser` from the HEAD of the folder's repository as it
is when the job runs, and the chat works there. Queueing says which
branch it starts from. The branch's name is the chat's title in
lowercase ASCII, cut to 30 characters; a title with none (a Korean one)
gives `chat`. The chat stays in the worktree: later prompts for it,
and an `-Every` series on it, run there too. A subfolder given to `-New`
is the chat's folder inside the worktree.

What a worktree holds is HEAD's files and nothing else. Uncommitted
changes in the checkout (queueing says how many stay out), untracked
and ignored files (`.env`, `node_modules`), submodules and LFS objects
are not set up or copied. Claude Code's own checks that keep a chat out
of the main checkout are not in force either: a prompt that names
absolute paths there can still edit it. VS Code lists each worktree in
Source Control.

When the job ends, its branch is named: under it in `chatqlist`, in
`jobs.log` (`its work: branch chatq/12-fix-the-parser - 2 commits, 1
uncommitted change`) and at the end of the done, failed and needs-input
alerts. A branch or folder name already taken gets `-2` up to `-9`. If
a retry comes before the chat exists, it reuses its worktree; if the
folder was deleted by hand meanwhile, a new one is made; if git cannot
make it, the job fails with `could not make its worktree: ...`.

Refused, with nothing queued: an existing chat (Claude Code files a
transcript under the folder it ran in, so a resumed chat cannot move to a
worktree and stay the same chat), git not on the PATH, a folder that is
not in a repository, a repository with no commit, one at a drive's root,
a subfolder that is not in HEAD, and `-Every` or `-Continue` with `-New`,
as without `-Worktree`.

Nothing is removed by itself. `chatqlist -Worktrees` has a row for each,
`#12 chatq/12-fix-the-parser  2 commits, clean  done  <path>`.
`chatqrm -Worktrees` removes those that are done with, run on its own, and
says what became of each branch: deleted if it never got a commit,
kept with its commits otherwise (they are yours to merge). One is kept
while its job, or any later job of its chat, is queued, running or needs
input, or failed before its chat was made (`chatqrun <n>` sends it again
there); while its chat is open; and while it holds an uncommitted change,
the line naming the folder. Ignored files are not changes: they go with
the folder, and the line says how many. A folder deleted by hand is
pruned. `chatqrm <n>` of a job that made one says its worktree stays.
Both watchers do it alike
([Initialize-ChatqWorktree](src/queue.ps1),
[Remove-ChatqWorktrees](src/commands.ps1)). The list is
`data/worktrees.json`.

### A checkpoint before the limit

```powershell
chatq -Checkpoint 90
chatq -Checkpoint off
```

A chat cut off by the usage limit in the middle of a tool call often
resumes badly from "Continue from where you left off." With a checkpoint,
once the 5-hour or the weekly window is 90% used (50 to 99), each Claude
chat at work is told once per window, in the middle of its turn, to
write a short note as a message of its own - the task, what is done,
what is half done, the next step, 15 lines at most, not in a file. If
the limit then cuts it off, the continue sent after the reset quotes
the note and the time it was written, and says the work after it may be
half done. The watcher log says `continue quotes its checkpoint note
from 13:41`. A note you answered with a prompt of your own is stale and
not quoted; a chat that never wrote one gets the plain continue, and so
does a continue sent a second time.

It goes through a PostToolUse hook in the Claude Code plugin chatq-ask,
there only while the checkpoint is on, so nothing is paid for it when
off. New chats have the hook; a VS Code window needs a reload for the
chats open in it. A small bash check in front takes about 100 ms and
starts PowerShell only to read the usage figure, at most every 5
minutes, or once for a chat in a window that is armed. The figure is the
overlay's: with the overlay closed, or its figure stale or over 30
minutes old, no chat is told. A subagent is never told, and nor is a
turn with no tool call, or one long call that runs into the limit. If a
chat ignores the request, or writes the note to a file, the plain
continue goes. Claude chats on Windows only; Codex is left alone. It
needs Git Bash, which Claude Code runs its hooks in: the command looks
at `CLAUDE_CODE_GIT_BASH_PATH`, then at the install folder of each git on
the PATH, and refuses, changing nothing, where none is found. It says
`checkpoint stays off` if the plugin cannot be installed. `-Checkpoint`
goes alone, as `-Reserve` does. The setting is `usage.checkpoint` in
`data/config.json`, its gate and told chats are under `data/checkpoint/`
([Get-ChatqCheckpointNote](src/queue.ps1),
[Start-ChatqCheckpointHook](src/ask.ps1)).

### Usage by day

```powershell
chatusage                          # this project, the last 7 days
chatusage -Days 30 -ByProject -AllProjects
```

The tokens spent each day: input, output, cache write, cache read and
turns, with a total line, read from the Claude transcripts, subagents
included, each message counted once
([Get-ChatUsageHistory](src/chatrm.ps1)). `-ByProject` gives a line per
project folder instead. Counts read compact (`1.3k`,
`2.4M`, [Format-ChatUsageCount](src/chatrm.ps1)). Tokens only, no cost:
prices change, so multiply by the one you pay. Codex chats are not
counted; `-Provider codex` says so.

### A prompt that repeats

```powershell
chatq 'card redesign' -Prompt 'weekly digest' -Every 'weekdays 09:00'
chatq 'card redesign' -Prompt 'check the build' -Every 2h -In 10m
```

The schedule is `2h` or `90m` (15 minutes or more), `daily 09:00`,
`weekdays 09:00` or `mon,thu 09:00`, on the local clock. `-In` or `-At`
set the first run. Each run that ends done or failed queues the next
copy, the same prompt for the same chat
([Add-ChatqRepeat](src/commands.ps1)). A run that came late (the PC
slept) queues one copy for the next slot, not one per slot missed.

Cancelling a run, `chatqrm` on the waiting copy, or the chat going away
ends the series. Each new copy is a line in `jobs.log`, and `chatqlist`
shows `repeats every 2h` under it. Not with `-New`, `-Continue`,
`-Attach` or `-Paste`.

### Saved prompts

```powershell
chatprompts -Save review 'Review the diff since the last commit'
chatprompts -Save standup            # no text: the editor opens
chatprompts                          # the list: name, first line, day saved
chatprompts review                   # one, whole
chatprompts -Remove review
chatq 'card redesign' -Use review    # queue it
```

A name is 1 to 40 letters, digits, `.`, `_` or `-`; case does not matter,
and saving a name again overwrites it. They live in `data/prompts.json`
([Get-ChatqSavedPrompts](src/commands.ps1)). `-Use` goes wherever
`-Prompt` does (`-New`, `-In`, `-At`, `-Every`), not with `-Prompt`
itself, and Tab completes the names. A queued job keeps the text it was
queued with, so saving the name again changes no job already waiting.
A `-Every` series is the one exception: each repeat takes the saved
prompt's current text while the name exists
([Add-ChatqRepeat](src/commands.ps1)).

### When the limit is over

The overlay asks, once, whether to continue the chats the limit cut off.
Five minutes after the reset - room for Claude Code to continue a chat open
in a VS Code panel itself, and for a fresh usage figure - it counts them,
and one prompt offers all of them:

- **a toast** on Windows, `Mk.5 - limit over at 13:00`, naming the first
  three. A click on it opens [the console](#the-console) with the chats
  listed; it never answers by itself, since a toast is often clicked just
  to be rid of it;
- **a line** in the strip above the panel, a warning triangle in the
  cut-off red; rest the pointer on it and its card says
  `limit over at 13:00 · 3 chats it cut off can continue` and names them,
  and its chip offers **continue 3** or **leave them**;
- **the tray's menu**, at its top: **Continue 3 cut-off chats** and
  **Leave them**;
- **the console's Cut off header**, with **Leave them** beside
  **Continue all**;
- **the phone**, when you are away: one `limited` alert, answered at the
  PC ([Alerts](#alerts));
- **macOS**: a notification, and the two items at the top of the `CQ`
  menu.

**Continue** queues *"Continue from where you left off."* for each chat,
the job `chatq <title> -Continue` makes, and starts the watcher, which
continues them side by side, up to `parallel` at once, ahead of the prompts waiting (see
[When it sends](#when-it-sends)). **Leave
them** leaves them as they are: their rows stay red, and **Continue
all** in the console, or `chatq <title> -Continue`, still continues one.
Either way that cut-off is not asked about again; the same chat cut off by
a later limit is a new one.

**Answered by itself, if you want it:** `"askAutoSeconds": 30` under
`overlay` in `data/config.json` continues the chats when the ask has
waited 30 s with no answer, as **Continue** would; overlay.log says
`ask: no answer in 30 s`. The wait starts when the overlay first has the
ask as it is, so a chat joining it, or the overlay starting again,
starts it over. An ask with a chat a VS Code restart cut off in it is
never answered this way. The native panel's Character view shows the
wait as a red timer bar over its picker. 0, the default, never answers.

Left out, and why:
- **a 529** - it has no reset to wait for. [Auto-continue](#auto-continue),
  switched on, continues one once Claude is back;
- **a chat a terminal's `claude` holds** - Claude Code waits for the reset
  there itself, and a run beside it would make two writers. The banner's
  tooltip names it;
- **a chat with a job queued or running** - it goes anyway;
- **a reset over 12 hours ago**, and **a limit record with no reset time**
  (from older Claude Code) - left to you; the red row stays;
- **everything, while a 5 h or weekly window is still at its limit** - the
  chats could not go yet. The ask waits for that reset.

**Turning it off:** the settings box's **Cut off** → **Leave**, or
`chatq -AutoContinue off` (`ask` turns it back on). Either writes
`"autoContinue": "off"` at the top of `data/config.json`. Off, a cut-off
chat is only marked red, as before 0.9.0. **Continue** there, or
`chatq -AutoContinue on`, is [auto-continue](#auto-continue): nothing is
asked, each is continued by itself. Nothing asks while no overlay runs,
and `chatoverlay -Print` shows the ask but never acts on it.

**What gets written:** one file per cut-off in `data/auto/` - named after
the chat's id and its limit record - holding the answer (`continue` or
`leave`), when, where it was given (`overlay`, `console`, `mac`), and the
job numbers; and an empty `.shown` beside it once the prompt was
announced, so a restarted overlay does not announce it again. Files over
8 days old are deleted. `overlay.log` gets a line for each ask and each
answer (`ask: continued 3 - #12 #13 #14`).

### When a reload cut chats off

A VS Code window that reloads while its chats work ends their `claude`
processes: an answer half written, a permission prompt gone, a workflow's
agents dead. So does one that runs out of memory or crashes, and once it
is open again nothing says which chats were stopped. Two looks leave a
note of the chats at work in `data/host-work/<window's host pid>.json`:
chatq's, right before a reload it offers - the update notice and its
**Reload now**, a reload after its **Later**, **Reload anyway** on
chatq's own reload - and the overlay's, which keeps one for every window
whose chats work, from what each pass reads anyway, so a window that goes
with no warning leaves one too. Within a minute of the window going the
overlay reads it and asks, as it asks when the limit is over:
`VS Code restarted · 2 chats it cut off can continue` - the same toast,
banner, tray items, console header and phone alert, and
`limit over at 13:00, and VS Code restarted` when there are both.

**Why it went** is read from VS Code's own log - `main.log` in its log
folders under `%APPDATA%\Code\logs`, and `Code - Insiders`' - and every
wording says it: the ask's `VS Code ran out of memory` or
`VS Code crashed`, the row's `cut off - VS Code ran out of memory`, and
the prompt that continues it. `VS Code restarted` is a reload, a window
closed, or a log that says neither. VS Code's line for a window out of
memory names no window and comes a few seconds before that window's
extension host goes, so chatq waits until 10 s after it, to see every
window that went then - and 5 s more, as VS Code writes its log later
still when it is short of memory itself. So a window's chats wait for
the log to be sure, 30 s at most, before they are offered: a window out
of memory is asked about some 15 s after it goes, a reload as soon as
the log has its exit. Two windows that go together may swap causes, and
a window closed within 10 s after another ran out of memory says
restarted for both: the log does not say which window's memory ran out.

Windows only: a window's chats are told apart by walking each `claude`
process up to the window's extension host, and off Windows chatq cannot
read a process's parent, so no note is written there. The overlay's notes
need it running before the window goes. The ask needs the overlay running
and `autoContinue` not `off`. With it off, the chats show only as red
rows (config `cutOff`, on by default), to continue from the console's
**Continue**. With no overlay running, nothing is offered.

A chat is offered when its last message still owed an answer - a tool
running, a prompt or a tool's result with no reply - or when a workflow or
background agent it started never reported back. Not one that had
finished its turn, one you had stopped yourself with Stop or Esc - even
with a workflow it started still running, which Claude Code 2.1.291 lets
go on past a Stop - one working again, one you wrote to since, one with a
job queued, or one whose process another window held all along. A chat
waiting on a question or a tool permission when the window went counts
as cut off, though Claude Code writes the same *interrupted* line a Stop
does: one written within 5 s before VS Code's own log says the window's
extension host exited (1 s after) is the restart's. A tab the
reload brought back counts as long as it sits idle. A window you closed
yourself while its chats worked is offered too, as restarted: chatq
cannot tell that close from a reload. A chat that had finished its turn
is still offered when a workflow or agent it started was running.

**Continue** queues a prompt that says what happened - *VS Code ran out
of memory while this chat worked, which ended its process mid-turn*; for
a crash, *VS Code crashed*; for a reload, *the VS Code window this chat
ran in restarted while it worked* - naming any workflow or agent that did
not finish, since `claude --resume` does not bring background work back -
and then Claude Code's own *Continue from where you left off*. It goes in
the chat's own mode, ahead of the prompts waiting, and is dropped if the
chat went on first. **Leave them** leaves them, and their rows go - unlike
a chat the limit cut off, which stays red. Either way the chat is not
asked about again. [Auto-continue](#auto-continue) never continues these
by itself, even switched on: the ask still comes for them, since a reload
may have stopped something you meant to stop. A note over 12 hours old is
dropped, by the overlay or by the extension's next look.

**Out of memory or crashed, continued by itself:** the tray's **Crashed
chats → Continue** - config `autoContinueCrash`, at the top
of `data/config.json`, off unless you turn it on - sends those chats
their prompt at once, with no ask, whatever the auto-continue switch says.
Only where VS Code's log said out of memory or crashed - never a reload's
or a window closed, which you may have meant - and only within 10 minutes
of the window going, to a chat with no job waiting that is not set to
never and not open in a terminal meanwhile: a run beside that `claude`
would make two writers, so it is left to you there. A chat it continued
in the last 2 hours is asked about instead: work that brings VS Code
down again would be sent back into it each time.
Each one is marked answered in `data/auto/`, given by `crash`, and
`overlay.log` says `crash: continued 2 - #12 #13`.

Not found: a window that went while no overlay ran, unless chatq looked
just before - **Developer: Reload Window**, the Extensions view's
**Restart Extensions**, another extension's update, VS Code updating
itself, VS Code running out of memory. Those leave no note.

### Auto-continue

With the switch **on** - chosen; the default asks, above - chatq queues
*"Continue from where you left off."* by itself for a Claude chat the
usage limit cuts off, and it goes a minute after the limit resets. A chat
`529 Overloaded` cut off gets one too, which goes once Claude is back.
Only what is cut off from the moment it is turned on: older cut-offs are
shown, never queued. Each chat can also be set to always or never, whatever
the switch says.

```powershell
chatq -AutoContinue on                       # every chat the limit cuts off, by itself
chatq -AutoContinue ask                      # the default: ask once the limit is over
chatq -AutoContinue off                      # none - they are only marked
chatq 'Parser rewrite' -AutoContinue never   # this chat: never by itself
chatq 'Parser rewrite' -AutoContinue always  # this chat: even with the switch on ask or off
chatq 'Parser rewrite' -AutoContinue default # this chat: follow the switch
chatq 12 -AutoContinue never                 # the chat of job 12
```

The same switch is the native panel's menu (**Settings > Cut-off chats**:
Continue, Ask or Leave), the Mac menu's item and **Chat Manager:
Auto-continue cut-off chats...** in VS Code: all of them set `autoContinue`
in `data/config.json`. A chat's own setting is in `data/auto-continue.json`,
which the console's **Auto-continue after a limit** chips set too. The
phone can do neither: turning it on would widen what runs unattended, and
turning it off from a phone that may not be yours would be a quiet way to
stop work.

| chat | auto-continued? |
|---|---|
| not open anywhere - its tab, window or terminal closed | **yes** |
| open in a VS Code panel, idle | **yes**, 5 minutes after the reset: the panel may continue it itself, and then chatq's finds it moved on and is skipped |
| open in a terminal's `claude`, or held by any other process (a background session, a `claude -p`) | **no** while that holds it - Claude Code's own wait is there. Once that exits, the next look queues it |
| a side chat, a chat under another `CLAUDE_CONFIG_DIR`, a Codex or Copilot chat | no |
| cut off by a 529 | **yes**, once Claude is back - status.claude.com says Claude Code is operational, or 15 minutes after the 529 |
| cut off by its VS Code window's reload, crash or running out of memory | no - the overlay asks ([When a reload cut chats off](#when-a-reload-cut-chats-off)); a crash's or out of memory's at once with `autoContinueCrash` on |

**What it checks,** in order: the switch (or the chat's always or never);
that nothing but a VS Code panel holds it; that nothing is queued for it
already; that the cut-off is new enough - after the switch was turned on,
under 12 hours old, and its reset under 24 hours after it, so a weekly
limit days out is left to you, as Claude Code leaves it; that its reset -
for a 529, which has none, the 529 itself - has not passed by more than 30
minutes, which means you came back to it; that this cut-off was never
queued, or answered at the reset ask, before; and that fewer than 2
auto-continues in a row for this
chat failed. Each cut-off is queued once: a marker in `data/auto/` - the
same file the ask's answer is - made with an exclusive create before the
job, so the overlay and the watcher never both queue one, and a continue
you removed never comes back for that reset - the next time the limit cuts
that chat off, it is continued again.

**Who looks:** the overlay, once a minute (Windows and macOS), and the
watcher every 5 minutes while it runs. With neither running nothing is
auto-continued, and `chatqlist` says so. It is only about chats chatq did not
start: a prompt you queued that the limit cuts off mid-run still comes back
as a continue, whatever the switch says.

**It runs** as `-Continue` does: in the chat's own mode and model, ahead
of the prompts waiting, a minute after the reset (5 for a chat open in VS Code).
After a 529 there is no reset: the watcher waits as for a 529 of its own
job's, with no alert - the chat showed you that one - and sends it when
status.claude.com says Claude Code is operational, or tries 15 minutes
after the 529 - never within 5 minutes of it for a chat open in VS Code,
whose panel may retry it first. While it
waits, the other prompts for Claude on that account wait too, as they do
in any outage the watcher sees; a probe that says Claude is back ends it.
That wait starts only while the chat still stands where the 529 left it,
and ends as soon as it does not: a chat you retried in the panel, or a
continue you removed with Don't continue, holds nothing up.
A chat working again by then waits, and one you, or Claude Code's own wait,
continued meanwhile is skipped. One deleted or archived since is skipped
quietly, and `chatrm` drops a chat's auto-continue without `-DropJobs`,
where a job you queued still keeps the chat. Closing a chat's tab or window
does not cancel it - that is when it is most wanted.

**Taking one back:** the **Don't continue** reply in the chat's overlay
card, **Don't continue** in the console, **Don't continue** on the phone, or
`chatqrm <n>`. Continue - the card's reply, the console's,
`chatq <title> -Continue` - queues one again.

**What could surprise you:**
- **Turning it on** covers only what the limit cuts off from then on. The
  Windows overlay says what it does once in a balloon, and again for the
  first continue it queues.
- **The PC stays awake** until the reset, as it does for any job due within
  6 hours; a closed laptop lid still sleeps. One that slept past the reset
  runs the continue as it wakes; a cut-off only seen more than 30 minutes
  after its reset waits for you.
- **Typing in the chat as it runs:** a chat open in VS Code is held 5
  minutes past the reset, and its card says so all the time. Anything you
  send first makes it skip. Then the run takes the chat's tab's place, as
  any queued prompt's does ([the handover](#a-queued-run-takes-the-tabs-place)) -
  and waits only while that chat's turn is under way.
- **Plan mode, or bypassPermissions:** it continues in the mode the chat was
  in. `reply.maxMode` does not apply - no reply is involved.
- **Two that fail in a row** - each giving up after `maxRetries` tries that
  got no reply - and it stops for that chat, with a `failed` alert that says
  so, until a turn ends without the limit or you set the chat to always.

### Status

- **`chatqlist`** is one line per job, fitted to the terminal; a long prompt
  shows its first line and a size note. Above them, what everything waits on and
  how much of each window is used — `usage  Claude 5h 83% · week 41% (as of
  12:10)` — read from Claude's and Codex's own caches, with their age, or for
  Claude the overlay's live figure where that is newer. Those
  caches only refresh when the tool itself runs, so a reading over an hour old
  is marked `stale`, and the window that is blocked reads `limited`
  (`5h limited`) rather than a percentage from before the limit.
  A window used fast enough to run out before it resets says when:
  `5h 62% - runs out ~14:20`, `week 71% - runs out ~Thu 18:00`. The
  pace is the average since the window opened (its reset less 5 hours,
  or less 7 days), taken from the reading's own time, so a stale reading
  says nothing; nor does a window under 10%, one open under 15 minutes,
  or one already limited.
  When the overlay's [service badge](#the-overlay) reads a provider's
  status page with Claude Code or Claude API (or Codex's CLI or API) not
  operational, a line follows: `status  Claude Code: partial outage -
  <title> (since 13:40) · <link>`, red for a major outage, grey for
  maintenance, yellow otherwise, one a provider. Nothing when all is
  well, when no overlay runs or it does not ask, or when its last reading
  is over 10 minutes old ([Get-ChatqServiceStatus](src/alerts.ps1), which
  asks no network: it reads the overlay's `data/overlay.json`).
  `chatdoctor` has the same as its `service status` line.
- **Job numbers** start again at #1 once no open job holds one. A failed job
  holds its number for 12 hours after it ended; after that a new job may
  take it. A finished job keeps its old number, so `chatq <n>` opens the
  open job when two share one.
- **`chatq <n>`** opens the whole prompt; edit it until it is sent.
- **`data/logs/jobs.log`** keeps a line per job event — queued, every state it
  moves through, and removals — so a job that left the queue can still be
  accounted for.
- **`chatqlist -Board`** opens `data/queue.md`: **Ctrl+Shift+V** there for VS
  Code's preview, which follows every change the watcher writes.
- **In VS Code's status bar**, every window with the extension says how many
  prompts are queued and when the next one sends, in the board's words:
  `chatq 3 queued · next`, `· after #15` (a run going now), `· 16:05`,
  `· Fri 09:00`, or `· when Claude is back` while every one waits on an
  overload. A wait is the job's own - its time, a retry, a hold - or its
  lane's limit and a minute, as the watcher saw it last. A job put off for
  a tab you are in, or for a background command, has no send time - the
  time it holds is only the watcher's next look - so, as on the board, it
  reads `· waits for you to leave its tab`,
  `· waits for its chat's turn to end`,
  `· waits for a background command` or, for a Codex job,
  `· held by VS Code's Codex extension - reload its window`, and only where no job has a real
  time to show; with the watcher
  down it reads `· watcher stopped` instead, since nothing sends until
  `chatqrun`, or a new shell, starts it. A click opens the board
  (**Chat Manager: Show the queue**). It reads `data/` every 5 seconds -
  each job file again only once it changed - and is gone while nothing is
  queued.

### The watcher

One per machine, a hidden process that exits when the queue is empty and is
started again by the next shell after a reboot. chatqd (below) runs up to
`parallel` jobs at once, one per chat - 4 unless `data/config.json` says
otherwise, `"parallel": 1` for one at a time; the PowerShell watcher, which
runs where no chatqd build is in place and after a panic or a firewall
handoff, runs one job at a time.
While a job is due within 6 hours, or waits for its own `-At`/`-In` however
far off, it keeps the machine from sleeping (the display still turns off,
and a closed lid still sleeps a laptop). A longer wait - a weekly limit days
out - lets it sleep, and the job runs when the machine wakes.
`chatqrun -Foreground` runs it in the console to watch.

A native watcher, chatqd, is on its way (native/SPEC.md),
and no build of it ships yet. A developer's build in
`bin/<version>/<target>/` beside `data/`, or one `CHATQ_CHATQD` names, is
started in the PowerShell watcher's place, and runs the queue itself: it
waits, wakes and writes the board on its own, and runs each job itself,
from the checks before it to judging how it ended (1.4.0). It starts a
short-lived PowerShell only for the work it does not do yet - finding the
CLI, a limit scan, an alert of a kind it does not send (1.4.4 sends a run's
own alerts, the toast included) - which does that one thing and exits, so no
PowerShell stays alive while the CLI works. A chatqd that dies while
judging a run's end leaves a note in `data/native/`, and the next one
finishes the job from it. While the phone's reply window is open it
listens itself: it reads the reply topic, logs and passes over what is
not a reply, and starts a PowerShell only for a batch that holds one. It
hands over to a PowerShell watcher, with what it knows in
`data/native/handoff.json`, only if it panics, or if a firewall lets
PowerShell out but not `chatqd.exe` (Windows Firewall with outbound
connections blocked by default): then `watcher.log` says `the firewall
blocks chatqd, so the PowerShell watcher listens for phone replies
instead`, replies work as before, and the next chatqd to start tries
again. An outbound allow rule for `chatqd.exe` lets it listen itself and
saves that watcher's memory. A build that fails three times in a day is set
aside for that version, with one `failed` alert, until
`data/native/fuse.json` is deleted. `"watcher": "ps"` in
`data/config.json` keeps the PowerShell watcher; `CHATQ_ENGINE` set to
`ps` or `native` decides for one shell's launches instead.

The two hooks Claude Code starts, the question hook and the permit bridge,
have an engine of their own. Where a chatqd of this version is present they
are chatqd's (`chatqd ask-hook`, `chatqd permit`), which takes a fraction of
the PowerShell's start time and memory; no release stages chatqd yet, so
until one does they are PowerShell. With no chatqd, or one that fails its
check, they stay PowerShell, and so does a queued run's bridge. `"hooks":
"ps"` in `data/config.json` keeps both PowerShell, and `CHATQ_ENGINE_HOOKS`
set to `ps` or `native` decides first. It is read at the watcher's next
start and at each run's start; a chat already open keeps the hook it began
with until its window reloads. `"watcher"` and `"hooks"` are separate keys.

## Runs

`chatrun` starts a command hidden and lets go of it: it goes on when the
chat that asked, the terminal or the Claude Code session ends. It is for a
build, a test suite or a download that the shell that started it would
cut off. Not `chatqrun`, which starts the queue.

```powershell
chatrun "powershell -NoProfile -File tests\run-tests.ps1" -Name tests
chatruns                 # what runs, and what ended in the last day
chatrun -Wait tests      # silent until it ends, then how it ended
chatrun -Stop tests      # end it and the processes it started
```

`chatrun` answers with the run's number, its id (`20261206-101500-a3f1`),
its name and folder, where its output goes (`data\runs\<id>.log`) and the
two commands that wait for it and stop it. A run is named by its number
while it is open, by its id, or by its name (the newest run of that name).
A number is handed out again as runs end, so what a script keeps is the id.

- **States.** `starting`, `running`, `done` (exit 0), `failed` (any other
  exit, or it did not start), `stopped`, and `lost`: no exit code was
  recorded, because the PC restarted or `chatqd run` was killed.
  Nothing is started again by itself. A run whose supervisor is gone but
  whose command still goes reads `running` with a line saying no exit code
  will be recorded.
- **The exit code of `chatrun -Wait`** is the run's own; 130 for a stopped
  run, 255 for one that is lost, with "exit code unknown" in the line;
  1 for no such run. The shell stays alive: nothing calls `exit`.
- **The folder** is this shell's, unless `-Cwd` names another. The command
  runs through `cmd.exe /d /s /c`, in one line, so `%` and `!` are cmd's.
  Its output, stdout and stderr together, goes to `data\runs\<id>.log`,
  raw as the command wrote it: a command that writes Korean in cp949 is
  read as it is.
- **What is kept.** The newest 20 ended runs, and their logs while all of
  them take less than 200 MB; the oldest logs go first, the records stay.
  A run still going is never touched. `chatruns -Json` prints the same
  rows as JSON.
- **Free text** (the command, the name, the folder) goes to chatqd in
  environment variables, not on a command line, so Windows PowerShell 5.1
  does not change its quotes, a trailing backslash or Korean text.

**From an agent's Bash call.** The command line below needs no PowerShell
and no quoting. Start the run, take the id from its answer, and wait for
it as a background task, so the session hears when it ends, with its exit
code and the last 20 lines of its output:

```bash
"<root>/bin/current/x86_64-pc-windows-msvc/chatqd.exe" run start "cargo build --release" --name build
"<root>/bin/current/x86_64-pc-windows-msvc/chatqd.exe" run wait 20261206-101500-a3f1   # run_in_background
```

`run start` prints this second line itself (`chatqd.exe run wait <id>`,
with the full path), ready to copy. From PowerShell
the same is `chatrun -Wait <id>`, and from a shell that starts one for a
command, `powershell -NoProfile -Command '. "<root>\Chat-Session-Agent-Mk5.ps1"; chatrun -Wait <id>; exit $LASTEXITCODE'`
(single quotes, so Git Bash leaves `$LASTEXITCODE` alone; loading the
loader that way starts no watcher). `chatqd.exe run` takes `start <command>
[--name n] [--cwd d]`, `list [--all] [--json]` and `stop|wait <ref>`.

Things to know:

- **chatqd is a Windows-subsystem program with no console**, so it prints
  only into a pipe: a Bash call, Git Bash, and PowerShell, which
  `chatrun` and `chatruns` always give one. A plain `cmd.exe` prompt shows
  nothing and does not wait: `chatqd.exe run list | more` there.
- **It needs the chatqd of this version**, staged by `native\stage.ps1`.
  With none, `chatrun` says `runs need chatqd: native\stage.ps1`; with
  another version it says which one, and `run held`, a live run's
  supervisor, goes on regardless. A chatqd older than runs exits 64 with
  no text for `run`: stage a new one. Runs are Windows only for now.
- **A run outlives the session** by being started apart from it, and by
  asking Windows to let it leave the job object a session may be in. If
  the host forbids that, `chatrun` adds `this run dies with its session`
  to its answer, and the run ends with the session.
- **`taskkill /T` is what ends a run**: a process the command started and
  that has since lost its parent is not found.
- **A command's own windows still open**, and the files it writes (a cargo
  `target`, a build's output) are not under `data\`, and are yours to
  clean up. Only the log and the record are chatq's.
- **A secret typed in a command is kept** in `data\runs\<id>.json` as
  typed; chatq does not hide it. A run keeps the environment of the shell
  that started it, `ANTHROPIC_API_KEY` included.
- **`-Go` and `-Refuse`** answer a run that something else asked chatq to
  start and that waits for a yes. Nothing asks yet, so today they say
  there is none.
- **The run's end** is not alerted yet: `chatrun -Wait`, or `chatruns`,
  is how you find out.

## Alerts

chatq tells you how a queued prompt went - and, while you are away, how
the chats you run yourself are doing - with a desktop toast, a push to your
phone through Join or ntfy, or a command of your own. With a phone paired,
you can answer an alert from the phone.

**The setup window.** `chatnotify -Setup` opens all of it in one window -
also **Phone alerts...** in the overlay's tray menu, and **Chat Manager:
Phone alerts...** in VS Code's command palette. Three tabs under the title,
**Connections | Replies | Alerts**, show one group at a time; it opens on
Connections every time:
- **Connections:** the services you connect once, in four short blocks
  (JOIN, NTFY, CLOUDFLARE RELAY, COMMAND), each caption beside its box.
  **JOIN:** paste the API key from <https://joinjoaomgcd.appspot.com> (the
  **Join API** button) - the key alone, or the whole push URL that page
  shows, whose key and device are taken out of it. **Find devices** (or
  Enter in the key box) asks Join which devices the key has, with Join's
  groups after them - all phones, all Android, every device, in the
  **Devices** list beside it. Pick one, then **Send test**. **NTFY:** a
  topic, server and token. **CLOUDFLARE RELAY:** the **Worker** box
  (the relay for the phone's sends, set up under Pairing). **COMMAND:** your own PowerShell command,
  run for every alert, and whether it is given the reply link too.
- **Replies:** **Reply from the phone** - ticked on a first setup, so
  **Save** also sends the pairing alert once Join is set; untick it for
  alerts only, and it stays off. Under it the pairing row: a line saying
  which phone is paired (or that taps on alerts open nothing until one is)
  and how long the watcher listens, with **Pair**, **QR** and **Forget**
  icons, and the answers to a pairing, each with **Confirm**
  ([Pairing](#pairing)). Then a **Phone may** list - **Approve tool calls
  from the phone**, **Answer Claude's questions from the phone**, **Show
  Claude's whole answer on the phone**, **Let the phone queue to any chat,
  or start one** - then **Pair at once when only Join carries the pairing
  alert** and **Listen all the time**, and last **Open in VS Code via
  tunnel**, the name of this PC's VS Code tunnel.
- **Alerts:** one list of the events, then **Read aloud**
  ([below](#read-aloud)); **Quiet while I use this PC for** *n*
  minutes; **Send even while I use this PC**; **Quiet hours** with what
  **Still send**; **Usage at** *n* % - one box per threshold, up to three,
  each with an x to remove it (once there are two) and a + to add one
  ([usage heads-ups](#usage-heads-ups)); **VS Code tasks over** *n* **s**
  ([VS Code tasks](#vs-code-tasks)); and an **Also alert on** list -
  **Chats I run myself, when I'm away** ([below](#chats-you-run-yourself)),
  **When a limit resets with prompts queued**, **Desktop toast**.

**Devices**, **Read aloud**, the events, **Still send**, **Phone may** and
**Also alert on** are lists: the box shows what is chosen (`none`, the
names, or `all`; `nothing` for the last two, and short words such as `tool
calls, questions` for Phone may) and a click, or Space, Enter or Down on
it, opens the list, where a click or Space ticks a line and Esc or a click
outside closes it. A switch's longer explanation is in its tooltip, a
Phone may or Also alert on row's in the row's.

**Tabs and dots.** A tab with a change not yet saved shows a small dot after
its name; a tab holding a field in error (one a refused Save named, or a
warning already on screen: plain http for the ntfy server, a bad reply
relay) shows the dot in the error colour.
Ctrl+Tab and Ctrl+Shift+Tab (or Ctrl+PageDown and Ctrl+PageUp) cycle the
tabs from anywhere; the strip is one Tab stop, Left and Right move between
the tabs, and Tab then walks only the shown tab, then the footer. The window
is as tall for every tab, so it does not jump. A refused Save, or anything
that sends you to a field, first shows the tab that holds it, then puts the
cursor in it.

**Two settings start ticked on a first setup:** **Pair at once when only
Join carries the pairing alert** and **Send even while I use this PC**.
"First setup" means no Join key, no ntfy topic and no command yet (Pair at
once also needs that replies were never chosen); a config with any of the
three keeps what it has - an absent setting stays off - and `-TrustJoin` and `-WhilePresent` themselves still default to off.
They reach `data/config.json` with the first Save that writes anything.
With no channel set, a box you untick and save alone is ticked again when
the window next opens.

**Save** (Ctrl+S) writes `data/config.json` through the same code as the
switches below, so the two never disagree. **Send test** saves first, and
sends in the background, so the window stays live however slow the network
is; closing it with something unsaved asks first, in the window. One window
at a time. It is Windows only; elsewhere `chatnotify -Setup` prints the
switches that do the same.

**The window.** The window is drawn by `chatq-overlay.exe`
(`chatq-overlay.exe --phone <data>`), with every control above and four
things more (it replaced an older WPF window, removed in 1.5.7):
- **QR code**, beside **Pair phone** (a QR mark and a link, their
  tooltips naming them): saves, then draws the pairing link
  for the phone's camera under the Pair row, with `scan it with the
  phone's camera by 14:32, then Pair on the page that opens` ([By QR
  code](#by-qr-code));
- **Forget phone**, a bin (with a **Forget** / **Keep** question first),
  and **Cancel pairing**, an x, in the same row; their tooltips name them
  ([Forget and cancel](#forget-and-cancel));
- a countdown, `14:59 left to answer`, while a pairing waits, and after
  it `the pairing ran out at 14:32 - nobody confirmed`;
- a check, 20 seconds after a pairing starts, that something on this PC
  is listening for the answer: if not, `nothing on this PC is reading
  the answer yet - the watcher did not start`, with the watcher's reason
  or `data/logs/watcher.log`.

Its errors are in the window's own words, with no `chatnotify -...` switch
in them. It is the only phone setup window, and nothing is set to get it:
the tray, the command palette and `chatnotify -Setup` all open it. The
environment variable `CHATQ_PHONE` is no longer read, so a `CHATQ_PHONE=wpf`
left over from 1.5.6 does nothing. A second ask brings back the open one.
When `chatq-overlay.exe` is missing (a zip install has none) no window
opens: `chatnotify -Setup` says `phone setup did not open: chatq-overlay.exe
is missing - chatnotify -? lists the same settings as switches`, and those
switches do everything the window does. When the process cannot start, or
cannot make its window (it ends with exit 69), the same line says so and
`data/logs/phone-setup.log` says why; no other window opens instead.

The native window runs each action in a helper script,
`src/phone-setup-ops.ps1`. If that file is missing the window says so, and
if the helper cannot start or ends with no answer it says `PowerShell did
not start` or `it ended without saying how it went`; each time
`data/logs/phone-setup.log` gets one line naming the action, what
happened and the script's path.

```powershell
chatnotify -Setup                                   # all of it in a window (Windows)
chatnotify -ApiKey <Join key> -Device group.phone   # Join
chatnotify -Ntfy <long random topic>                # ntfy.sh, free
chatnotify -Command '<PowerShell>'                  # anything else
chatnotify -Test
chatnotify                                          # what is set up, and the phone's state
```

`chatqnotify`, the name from when alerts were only about chatq's queue,
still works and does the same.

| channel | |
|---|---|
| desktop toast | on by default (`-Toast off`); nothing leaves the PC; skipped while Character view is up (the overlay is the alert there) - the phone, your command and `alerts.log` still get it |
| Join | keys at <https://joinjoaomgcd.appspot.com>, the **Join API** button; DPAPI-protected on Windows. The alerts about one chat are one notification on the phone, and carry chatq's icon |
| ntfy | published as JSON, so Hangul survives; the topic works as a password — pick a long random one, or your own server with `-NtfyServer` / `-NtfyToken` |
| your command | runs with `$env:CHATQ_EVENT`, `CHATQ_TITLE`, `CHATQ_TEXT`, `CHATQ_PRIORITY`, `CHATQ_JOB` (the job's `#<seq>`; none for an alert the shared reply poll sends while two or more runs go), `CHATQ_PRESENT`; the text never goes on a command line; 30 s at most. With `-CommandLinks on` it is a phone channel as well: an alert that reaches the phone hands it the reply page's link as `$env:CHATQ_LINK` - one at the PC still runs it, with none - and it can carry a pairing, for a phone with neither Join nor ntfy over https |

| `chatnotify` switch | |
|---|---|
| `-Setup` | the setup window (Windows); elsewhere it prints these switches |
| `-ApiKey <key>` `-Device <id>` | Join. `-Device` takes a device id, a group (`group.phone`, `group.android`, `group.all`) or a device's name - or up to 5 ids and names, `-Device <id1>, <id2>`. Set it again to drop one. A whole push URL works, quoted or bare: Enter quotes a bare one, since PowerShell would stop at its first `&`. With `$ChatNoKeyBindings` or no PSReadLine, quote it yourself. With no phone paired it asks `pair the phone now...? (y/n)` in a console (a `y` sends the pairing alert in place of the test), else prints how to pair |
| `-Devices [-ApiKey <key>]` | the devices on the Join key saved, or on the one given, and Join's groups |
| `-Ntfy <topic>` `-NtfyServer <url>` `-NtfyToken <token>` | ntfy; offers to pair the phone, as `-ApiKey` does |
| `-Command '<PowerShell>'` | your own command on every alert; `''` removes it |
| `-CommandLinks on\|off` | give the command the reply link, `$env:CHATQ_LINK`, on an alert that reaches the phone; off by default, as the link is a key to the reply page and goes wherever your command sends it |
| `-Buttons on\|off` | [answers as buttons](#buttons-on-the-notification) on ntfy's notification; on by default. They open the reply page with the answer marked and save no tap; Join's notification has none |
| `-Toast on\|off` | the desktop toast |
| `-QuietMinutes <n>` | how long since your last keyboard or mouse input the phone stays quiet; 5 by default, 0 never quiet |
| `-Events done, failed, 'needs input'` | only these reach the phone - of `started`, `needs input`, `done`, `failed`, `limited`, `overloaded`, `waiting`; `all` for every one. The toast, the command and `alerts.log` still get every event, and tests, replies and the pairing push always go |
| `-LiveAlerts on\|off` | alerts about [the chats you run yourself](#chats-you-run-yourself); on by default |
| `-WhilePresent on\|off` | send to the phone while you use the PC too, as soon as it happens; off by default ([details](#chats-you-run-yourself)) |
| `-Reply on\|off` | [answer alerts from the phone](#reply-from-the-phone); `on` with no phone paired starts a pairing |
| `-Pair` | pair a phone, afresh ([Pairing](#pairing)); `-Reply renew` is the old name for it |
| `-Pair -Qr` | pair by the phone's camera: the link drawn as a [QR code](#by-qr-code) in this console, no push; `-Qr` alone does the same |
| `-Confirm 123456` | confirm the code the phone shows |
| `-Forget` | this PC forgets the paired phone: it stops taking replies until it pairs again, and alerts already out stop opening a reply; its pairings with other PCs stay ([Forget and cancel](#forget-and-cancel)) |
| `-CancelPair` | end a pairing that waits: its alert or QR code stops working now; a phone that is paired stays |
| `-TrustJoin on\|off` | pair at once, no code, when Join alone carries the pairing alert - trusts Join's servers with control of the PC ([why](#pairing)); off by default |
| `-ReplyPage <https URL>` | serve the reply page from a copy of your own; `''` for the default again |
| `-UsageAt 75, 90` `-UsageAlerts on\|off` `-UsageReset on\|off` | [usage heads-ups](#usage-heads-ups): the thresholds (up to three), and the alerts around a reset |
| `-TaskAlerts on\|off` `-TaskMinSeconds <n>` | [VS Code tasks](#vs-code-tasks): an alert when a task ends; on by default, for a task that ran 30 seconds or more (0 to 86400) |
| `-QuietHours 00:00-07:00\|off` `-Urgent failed, 'needs input'` | [quiet hours](#quiet-hours), and what still comes through; `-Urgent none` for nothing |
| `-Reping <min>\|off` | [a second alert](#a-second-alert-for-a-question-left-waiting) for a queued job left needing your answer, 15 to 720 minutes after it stopped, and a last one as long after that; `off` by default |
| `-Say 'needs input', failed` `-SayLanguage auto\|en\|ko\|<code>` | [read aloud](#read-aloud) on the phone, through Join; `-Say none` for nothing |
| `-Permit on\|off` `-PermitWait <min>` `-PermitTools <names>` | [approve a queued run's tool call from the phone](#approve-a-tool-call-from-the-phone); off by default, 10 minutes to answer (1-25), `default` for the usual tools |
| `-Ask on\|off` `-AskWait <min>` `-Manual` | [answer Claude's questions from the phone](#answer-claudes-questions-from-the-phone) in a chat you run yourself; on by default (the watcher adds the plugin `chatq-ask` to Claude Code as it starts), held for the phone 240 minutes (5-720). `off` removes the plugin; `-Manual` prints the hook for your settings instead |
| `-FullText on\|off` | [Claude's whole answer](#the-whole-answer) on the page of a `done`, `needs input` or `failed` alert; on by default |
| `-Compose on\|off` | [the board](#the-board-any-chat-from-the-phone): the phone may queue to any chat, act on the queue and start new chats; on by default |
| `-Listen alerts\|always` | when the PC reads the phone: while an alert is out (the default), or all the time while a phone is paired |
| `-NewMode <mode>` | the mode a chat started from the phone runs in, then brought down to `reply.maxMode`; `default` unless set |
| `-ReplyMaxMode keep\|<mode>` | the highest mode a phone reply runs a job in; `keep` (the default) runs it in the chat's own mode |
| `-Tunnel <name>\|off` | [an **Open in VS Code** link](#the-whole-pc-in-vs-code-through-a-tunnel) on the board, to this PC's VS Code Remote Tunnel; none by default |
| `-Relay <https address>\|off` | the phone's page sends and polls through your relay instead of ntfy.sh (**A relay for the phone's sends**, under the phone channel's limits); a change reaches the phone when it is paired again; none by default |
| `-Test` | a test alert, through everything set up, even while you are at the PC; says `taps on alerts open nothing until the phone is paired` when none is |
| `-Off` | Join, ntfy and the command off; alerts still go to `alerts.log` and the toast |

A few settings are only in `data/config.json`:

| key | default | |
|---|---|---|
| `parallel` | `4` | at the top: how many queued jobs chatqd runs side by side, 1 to 8, one per chat; `1` runs one at a time; read at each pick, so a change needs no restart, and lowering it stops no run that is going. A value that is not a whole number counts as 4, and `chatqd.log` says so |
| `join.perChat` | `true` | alerts about one chat share one notification on the phone, so `done` replaces `started`; `false` stacks them |
| `join.icon` | chatq's icon | the icon URL Join shows; `""` for none |
| `reply.hours` | `12` | how long an alert can be answered, and the watcher listens after it |
| `reply.maxMode` | `keep` | the highest permission mode a job a reply queues or requeues runs in; `keep` is no cap - the chat's own mode (`-ReplyMaxMode`) |
| `usage.soonMinutes` | `10` | how long before a reset the soon alert goes; `0` for none |
| `permit.on` | `false` | a queued run's permission prompt asks the phone (`-Permit`) |
| `permit.waitMinutes` | `10` | 1-25; then the call is denied (`-PermitWait`) |
| `permit.tools` | `Bash`, `PowerShell`, `Edit`, `Write`, `MultiEdit`, `NotebookEdit`, `WebFetch` | what the phone may approve; `mcp__server__*` for an MCP server's tools (`-PermitTools`) |
| `permit.maxPerRun` | `10` | how many calls one run may ask about |
| `ask.on` | `true` | the phone may answer Claude's questions in a chat you run yourself (`-Ask`) |
| `ask.waitMinutes` | `240` | 5-720; how long the hook holds a question for the phone - the dialog stays open either way (`-AskWait`) |
| `ask.maxOpen` | `5` | 1-20; questions held for the phone at once, one hidden PowerShell each (about 130 MB) |
| `reply.fullMax` | `30000` | the characters of a whole answer sent at most (2000 to 200000); over it the start is left out |
| `reply.downPerDay` | `150` | whole answers sent a day at most; boards, lists and acks stop 50 after that (at most 200) |
| `reply.tunnel` | none | this PC's VS Code Remote Tunnel name, for the board's **Open in VS Code** link (`-Tunnel`) |

**The phone stays quiet while you are at the PC** — keyboard or mouse used in
the last 5 minutes (`-QuietMinutes`, 0 turns it off) — since the toast already
says it there. `chatnotify -Test` always goes through.

An alert about a chat is titled with the chat's name after the event's
mark, and its text leads with the event: **✅ Release notes** over `done · 4m
· 2 turns`. One whose text names no chat - usage, a test, most replies -
is titled `📊 Mk.5 · usage` over its text as it is. A chat's name
goes in the title only where the text already had it, so no push says more
than before.

| event | mark | priority | says |
|---|---|---|---|
| `started` | ▶️ | 0 | chat, mode, first line of the prompt; `open in VS Code: do not type in it until done` when a view of the chat is still open beside the run, `open in a terminal too: do not type there until done` for a terminal's ([the handover](#a-queued-run-takes-the-tabs-place)) |
| `needs input` | ❓ | 2 | chat, what was denied, the end of the reply; for a chat you run yourself, what it waits for and its folder |
| `done` | ✅ | 1 | chat, how long, the end of the reply (`asks:` when it ends on a question). Or [a VS Code task](#vs-code-tasks) that exited 0: `Try finished, 2m 14s · folder` |
| `failed` | ❌ | 2 | chat, why — including a refused login, in the CLI's own words, or giving up. `folder gone - moved or renamed? queue it again` is always sent, even at the PC or in quiet hours: the job never runs in another folder, and the job's reason names the one the chat works in now. Or [a VS Code task](#vs-code-tasks) that exited with another code: `Package failed, exit 1, 41s · folder` |
| `limited` | ⏸️ | 0 | the limit came back mid-run; when it continues. Or a chat you run yourself the limit cut off, and when [auto-continue](#auto-continue) continues it - in place of its `done` |
| `overloaded` | ⚠️ | 0 | a 529, or a Codex 5xx or "at capacity"; what status.claude.com says, for Claude; a reminder after 6 h |
| `waiting` | ⏳ | 0 | a queued prompt's chat has been busy for 2 h - or held by an agent or workflow it started, or by its tab in front of you in a window older than 1.6.10; chatq waits until it is free |
| `test` | 🔔 | 1 | `chatnotify -Test` or the window's **Send test** |
| `reply` | 💬 | 1 | the PC's answer to a reply from the phone, or to a pairing |
| `pair` | 🔗 | 2 | the pairing push |
| `usage` | 📊 | 0/1 | a window at a threshold, a reset coming with prompts queued, or one that came |
| `summary` | 🌙 | 1 | what quiet hours held |
| `permission` | 🔐 | 2 | chat, which kind of call, and by when - the call itself sealed in the link ([approve it](#approve-a-tool-call-from-the-phone)); always sent, even at the PC |

A Tasker profile finds the event at the start of the text, or after
`Mk.5 ·` in the title; Join's group is `chatq`. Alerts also
go to `data/logs/alerts.log`. What they carry — the chat title, the end of the
reply — passes through the push service's servers
([what else](#what-passes-through-whose-servers)).

`chatnotify` alone prints what is set up: Join and its device, ntfy, the
command, the toast and the quiet minutes, the events the phone gets, whether
the chats you run yourself alert and what stops them (quiet minutes 0, or
no overlay running), and whether replies
are on - the phone paired and since when, how long the watcher listens, the
last reply, and the answers to a pairing still waiting for their code.

### Reply from the phone

Turn it on with `chatnotify -Reply on`, or **Reply from the phone** in the
setup window, and [pair the phone](#pairing). `-ApiKey`, `-Ntfy` and
`-CommandLinks on` offer to pair when no phone is paired (`pair the phone
now...? (y/n)` in a console, one line saying how otherwise), and
`chatnotify` and `-Test` say `taps on alerts open nothing until the phone is
paired` until it is. From then on every phone alert
carries a link: tap the notification, and a page opens on the phone with the chat's
title, the job's number and the event. Type the chat's next prompt, or pick
one of the choices the alert offers, and press **Send**: one Send sends the
choice that is picked. **Status** is a link in the foot, one tap, and is
not among the choices below (it is the only one when nothing else is
offered):

| alert | choices |
|---|---|
| `done`, `limited`, `overloaded`, `waiting` | **Send** · Status |
| `limited`, a continue queued - auto-continue's, or a run of chatq's the limit cut | **Send** (goes after the continue) · Don't continue · Status |
| `needs input` | **Send** · Allow edits & continue (Claude) · Continue · Skip · Status |
| `failed` | **Send** · Retry · Skip · Status |
| `started` | **Send** (queued after this run) · Stop · Status |
| `test` | **Send a test reply** |
| about no chat - the PC's answer to Status, a test reply or a pairing | **Status** · Send a test reply |
| a chat you run yourself | **Send** · Status |
| `usage`, a reset coming | **Send now** · Status |
| `usage`, any other; `summary` | **Status** |

- **Send** is the one button. With more than one choice they show as rows
  (a radio group) and Send sends the ticked one; a message goes as **My
  message**. Nothing is ticked for an alert that offers only an act, and
  Send stays off until one is. After an act the pick goes back to its
  default, so a second tap on Send does not repeat a Skip or a Stop.
  Sending the message queues the text as the chat's next prompt, as `chatq` would. A
  `needs input` job answered this way is skipped, "answered from the phone
  with #13". Links in the text are written so that none resolves: nothing in
  `data/queue` comes along with it. The same words for the same chat, while a
  job of that text is still queued or running, are queued once: the push says
  `the same reply is already queued as #22`. The same words after the first
  finished queue as before. After a Send, while the box still holds the
  words just sent, the button stays **Send** and is off: the page does not
  send the same words twice. Changing the words, or picking another choice,
  turns it on again. A send that failed was not sent, and offers **Try
  again**.
- **Continue** and **Retry** queue the job again - as "continue" when its
  prompt already reached the chat, else with its prompt.
- **Allow edits & continue** queues a `needs input` Claude job again in
  `acceptEdits`, when its mode was below that.
- **Skip** skips a job queued, failed or waiting on input; **Stop** stops
  a running one. Picking the choice and tapping Send are the two taps:
  there is no "Tap again" on these, and Send sends once, so a double tap
  does nothing more. **Don't
  continue** is a skip too: the continue auto-continue queued goes, and
  that cut-off is not queued again.
- **Status** (the link in the foot) answers with the status line, each
  open job and the usage.
- **Send a test reply** answers with `reply reached <PC> after 3 s`: the
  whole way back, checked. `chatnotify -Test`, then a tap on the test
  alert, is the way to try it.

#### Buttons on the notification

ntfy's notification shows the choices as buttons, so they are on the lock
screen: a `needs input` alert shows Continue, Allow edits and Skip (a Codex
chat has no Allow edits), a `failed` one Retry and Skip, a permission
request Allow once and Deny, a limit with a continue queued Don't continue,
and a usage heads-up that a reset is near Send now. A button opens the
alert's own page with that answer marked - its row outlined, and `Chosen
on the notification - pick Continue, then Send` - and you pick it and tap
Send there. The mark only marks: it picks nothing, focuses nothing and
sends nothing.
**The buttons save no taps.** Only the page holds the phone's key, and a
button that answered by itself would have to carry something the ntfy
server could read and anyone who reads the topic could use; chatq does not
do that. The gain is seeing the choices without opening the page, and the
page opening with one marked. The marked answer is sent the way any pick
is: pick it, then Send. If the page no longer
offers that answer (a permission's deadline passed, the job moved on), it
says `The notification's answer is not offered here now - pick one below`
and marks nothing.

ntfy only: Join's notification has no buttons, and neither has the pairing
push or any other alert. They need ntfy over https, a paired phone and
Reply on; `chatnotify` says `on, but none show` when it is missing. A push
that would pass 8000 bytes goes without its buttons, with its link.
`chatnotify -Buttons off` takes them away (`phoneButtons` in
`config.json`); `-Buttons on` brings them back. There is no control for it
in the setup window yet.

The page seals what you send on the phone - AES-256 and an HMAC-SHA256,
under a key made from the phone's own key and that alert's id - and posts it
to an ntfy.sh topic chatq made for this. The watcher polls that topic,
outbound only - nothing listens on the PC - does what the reply says, and
answers with a 💬 `reply` push, itself an alert with a link, so the
answer can be answered in turn. A push that only says a prompt was
queued (`queued #14 for ...`) carries no link: the page that sent it is
still open, and the run's `started` alert brings one.

**In the chat's own mode.** A job a reply queues or requeues runs in its
old job's own mode, or else the chat's own, as it would at the PC - so a
chat in `auto` keeps `auto`, and Ultracode with it. `chatnotify
-ReplyMaxMode <mode>` (`reply.maxMode`) sets a cap instead, and the mode
is brought down to it; the ladder is `plan`, `default`, `manual`,
`acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, and `-ReplyMaxMode
keep` lifts the cap again. Nothing in a reply picks a mode, and the push
says so when one was brought down: `runs in acceptEdits, the phone's
limit`. Under a cap a Codex job never runs in a sandbox wider than
`workspace-write`: the sandbox it would run in - its own `-Sandbox`, else
the chat's - is brought down to that and set as the job's own, and the
chat's own word is left as read. The board's queue rows carry the job's
sandbox (or mode), so a job whose chat is not on the board still says
what it runs in.

**Only on what the phone was shown.** An alert keeps the chat and the job as
it showed them, and the chat's transcript length then. **Send**, **Retry**
and **Allow edits & continue** do nothing when the chat took a prompt since
- typed at the PC, queued there while Claude worked, or another job's; not
the phone's own - and those, **Skip** and **Stop** do nothing when the job
was queued again, run again or stopped again since: the push says `Radar viewer moved on at the
PC since that alert` or `#13 is needs-input now, not as that alert saw it`,
and its link is about the chat and the job as they are now, so a text that
still stands goes from there. A `needs input` job whose chat was answered at
the PC is closed then, "answered in the chat", as the overlay closes one.
**Send** from a `started` alert still goes while that run goes on, once it
ended, or once a limit or a dropped network put it back in the queue - not
once it stopped on a question the alert never showed. **Skip** and **Stop**
go by the job alone. Only what was written to the transcript after the
alert is read, so a long turn or a compaction after the prompt hides
nothing; the job's own prompts are its own, unless a person typed during
its run; a background task's notice is no one typing. A job's own mode
carries into a **Send** only while nothing went into its chat after it: then
the chat's own, as the PC left it, when lower -
`runs in plan, the chat's own at the PC`. A Codex chat is checked the same
way, from its rollout: a prompt typed into it at the PC after the alert is
the chat going on. Codex does not record who typed a prompt, so one sent
while a job of the phone's ran counts as that job's own.

**How long.** An alert can be answered for `reply.hours` (12), and 20 times.
Once one has gone out, the watcher listens that long: a running one from its
next pass, and when none runs one is started just to listen - and started
again by the next shell after a reboot. It polls every 15 s, and every 30 s
while a job runs, so a **Stop** reaches the run it is about. It never keeps
the PC awake to listen: a reply sent while the PC sleeps waits on ntfy.sh,
which keeps a message 12 hours, and is read when it wakes - if it is under
an hour old then. Later, it would land in a chat that went on without
it. `chatqrun -Stop` stops the listening too, until the next alert that can
be answered.

**Refusals.** A reply to an alert that expired, a reply the phone's clock
says was sent more than an hour ago - 10 for **Status** and a whole
answer asked again - and the 21st reply to one alert do nothing; the phone
is told so each time, with no link; of a too-old reply at most once per alert every 10 minutes, since an old message posted again looks the same. The same message posted again runs once. The
text is 8,000 characters at most (the page stops at about 2,900 bytes).
`chatnotify -Reply off` keeps the phone paired but makes every alert out
there dead, and stops the listening; `-Reply on` picks up again with no new
pairing, and nothing sent while it was off is ever run.
`data/logs/replies.log` says what became of each reply, for one that seemed
to go nowhere.

**The page** is `docs/reply.html`, one static file served by GitHub Pages at
<https://phal40lax78.github.io/Chat-Session-Agent-Mk5/reply.html>: the
repository's **Settings → Pages** has it deploy from the `main` branch,
`/docs` folder. A fork that serves its own copy the same way points
`chatnotify -ReplyPage` at it.

The page wears the Character view's look: the quest tracker's rows and the
game's phone messages - corners cut, never rounded, a small tail on a
message. In the phone's **dark mode** it takes the HUD's palette too:
near-black, dark teal panels, yellow headers and button, HUD red for a row's
age and what is cut off, mint for what works, in a condensed face from the
phone's own fonts (none is loaded). In **light mode** the colours are as
they were and only the shapes change. Only the page's looks changed; what it
sends and receives did not.

#### The whole answer

A `done`, `needs input` or `failed` alert about a chat also brings the
chat's whole last turn: the page shows it above the box you answer in,
`Claude's answer - 14:02`, rather than the alert's 200 characters. Claude's
text, with code blocks, inline code, headings and bold drawn and tables
kept in columns, **split into messages as the game's phone has them**
(`CLAUDE · 14:02` heading the turn): each paragraph is a message of its own,
a heading goes in the message of what follows it (alone, if nothing does),
and a code block or a table is one message, never split; the tools and
notes sit between the messages. In a chat's view its newest prompt is the
message you sent, `YOU`, on the right. Each tool it used is one line,
`-> Bash git status`, and
three or more in a row folded into `-> 5 tools`, a tap away; a limit or a
529 as a note. Links stay text. **Show all** opens it to full height,
**Copy** copies it, and while the keyboard is up it stays open, cut to a
box of its own that scrolls, so **Send** stays in sight. For a job chatq ran it is that run, from its own
log - Codex's too; for a chat you run yourself, the transcript from your
last prompt on.

In a chat's view the talk is always that box: the chat's head at the
top, the reply box at the foot, and between them the talk, which fills
the rest of the screen, scrolls in place and opens at the newest
message. A code block there shows as one line, `[code, 3 lines]`;
**Copy** still copies it whole. **Pull down at the top of the talk**
(or tap **Earlier messages**) for the stretch before, about
`reply.fullMax` characters at a time, put above what you were reading;
again until `Start of the chat.` Where Claude Code compacted the chat, a
line gives its own words and time, `Conversation compacted · 13:02`.
Claude chats only, and not while the keyboard is up; each page is one
of the day's whole answers.

Over `reply.fullMax` (30,000 characters) the start is left out, since the
conclusion is at the end, and the page says how much. The PC sends it just
before the push, so it is usually there as the page opens; the page looks
for 30 s, and then asks the PC for it itself, once, with no button: the PC
sends it again while the watcher listens - also once ntfy.sh has dropped it
(12 hours, or 3 for a long one). An alert that came without the whole answer
asks as it opens. This is the one thing the page sends without a tap: the
act `read`, sealed and bound to the alert, at most once per alert opened,
and it changes nothing on the PC. If it fails or the PC does not answer, the
page says so in words and does not ask again. The page keeps none of it: a
reload fetches it again.
Nothing is sent for other events, past the day's `reply.downPerDay` (150),
or with `-FullText off` - **Show Claude's whole answer on the phone** in
the setup window.

#### The board: any chat, from the phone

Open the reply page with no alert - a bookmark of
<https://phal40lax78.github.io/Chat-Session-Agent-Mk5/reply.html>, or **Add
to Home screen** - on the paired phone, and it is the overlay, phone-sized:
- usage, a line and a bar per window, the reset when limited and `as of`
  when the figure is an hour old;
- a header per project (the chat's folder, else `OTHER`) with its chats
  under it, the project with the most urgent chat first and a project's
  waiting chats before its working, cut off and idle ones, then a header
  alone for each open VS Code window whose folder has no chat; then
  **Queue**, **Recent** and **Older chats**, in the overlay's order and
  colours, as the quest tracker's rows: a badge for the state - a yellow square with a `!` for
  work, a red empty box for a chat that waits on you or is cut off, a green
  one with a tick for a recent one, a dim empty one for the rest - the
  chat's folder as a small yellow line of capitals above its title, where
  it runs (VS Code or a terminal), its newest prompt, its age (HUD red in dark mode), the
  dot of a turn not seen yet, and the jobs riding on it; a job's
  number and when it sends, as `chatqlist` has it;
- a search over the titles and folders, every word in any order, Hangul
  as typed;
- **Older chats** under them, a tap away: the PC's 30 newest Claude and
  Codex chats that the board does not show, each with the mode a message
  to it would run in - the cap with `(phone's limit)`, such as
  `acceptEdits (phone's limit)`, when a `reply.maxMode` set brings it down;
- at the foot, **+ New chat**, whether the PC listens all the time or
  until when, and **Status**.

Tap a chat for its view: its folder and where it runs, the mode a message
runs in - the chat's own, from its newest record, or the cap with
`(phone's limit)` when that is above a `reply.maxMode` set; for a chat
whose mode the PC could not read, `at most <cap>` under a cap and `the
chat's own mode` with none, the default - what a message would wait on
(`working now - a message goes when this turn ends`), its newest prompt,
a box and **Send** - the
text queued as that chat's next prompt, as `chatq` would - and what fits
its state: **Send now** (as `chatqrun <n> -Now`), **Skip**, **Stop**,
**Continue**, **Allow edits & continue**, **Retry**, **Continue at reset**
for a chat cut off with nothing queued - an answer for that cut-off, as the
overlay's Continue is, so a continue you then skip stays skipped -
**Don't continue** for a continue queued for it, and **Read the last
answer**. Skip and Stop take a second
tap. A job that needs input is left alone by a message: only Continue or
Allow answers it. **+ New chat** lists the folders chatq already knows -
the board's chats', the console's, the queue's - never a path typed on the
phone; pick one, name it or not - unnamed, it goes by `phone chat 14:02`
until Claude titles it, and its alerts from then on by Claude's title -
and it starts in `reply.newMode`
(`default`: anything that would ask is denied), brought down to
`reply.maxMode` once one is set. Each answer comes back on the page, and
anything that changed the queue also as the usual 💬 `reply` push -
a new chat's naming neither its title nor its folder, which the phone sent sealed.
A Send, a new chat or a continue queued gets that push with no link.
**Other chats** at the foot of an alert's page opens the board; **Board**
goes back to it.

The board comes from `data/overlay.json` while the overlay keeps it fresh,
else from a look at the open chats, the queue and the tools' own usage
caches, and the page says `The overlay is not running - some rows may be
missing`. It asks on open, on **Refresh**, and every 30 s while it is on
the screen, for 10 minutes, then says `Paused - tap Refresh`; never in the
background. The PC builds one board per 10 s at most, and a second ask
within that gets the same one again, unless the phone changed the queue
since. With no overlay running, the look at the chats is kept for 40 s, as
it is the slower part, but the queue and each row's jobs are read again on
every ask, so a job just queued from the PC shows at once. A cut-off row
says what [auto-continue](#auto-continue) will do about it - `cut off -
resets 13:00 · auto-continue queues it` - with the overlay running or not.

**The PC has to be listening.** It reads the phone while an alert is out,
as for a reply - usually the case while you are away and chats finish. For
any time, `chatnotify -Listen always`, or **Listen all the time** in the
setup window (Replies tab): while a phone is paired, one hidden PowerShell stays running
(about 60-120 MB) and asks ntfy.sh every 20 s - every 6 s for two minutes
after the phone asked for something. It never keeps the PC awake: a
sleeping PC answers when it wakes, if the board's ask is under 10 minutes
old and a change under 30. `chatqrun -Stop` ends it until the next shell
or overlay start. A PC that does not answer within 45 s gets the card `No
answer from the PC`, which says so.

**Its safeguards are the replies'.** Every message both ways is sealed and
checked; the phone never names a session, a job or a folder, only a
handle the board gave it, bound to one chat, job or folder for
`reply.hours` - a stale one is refused, `that list is out of date - refresh
it`, and the page asks for the board again. So is an act on what changed
since the board showed it, or since **Read the last answer** did: a send
or a continue into a chat that took a prompt at the PC - `that chat moved
on at the PC - the list is out of date, refresh it`; a job queued, run or
stopped again - `#12 is queued now - ...`; a job's chat typed into before
**Retry** or **Allow edits & continue** - `the chat of #12 moved on ...`,
or, when it waited on input, `#12 was answered in the chat at the PC and
is closed - ...`. The page goes back to a board asked for afresh - the
older chats too - and keeps the text for when the chat is opened again. In
an hour the PC takes 120
boards, 30 lists and statuses, 20 changes, 5 of them new chats, and 60
pages of earlier messages from the phone; a refusal is told once a minute at most, and one of a change is
pushed as well, with no link, so it reaches you with the page closed or
the phone locked. Everything it queues or
requeues runs within `reply.maxMode`, and `data/logs/replies.log` names
each act and handle, never a text, title or folder. `-Compose off` turns
the board off - status aside - and takes the chat list out of what the
shared site could ask for (below); so does **Let the phone queue to any
chat, or start one** in the setup window.

**ntfy.sh's free limits.** Answers go to a second topic, the down topic,
worked out from the phone's key each time and in no push, link or file.
One message each, raw-deflated before it is sealed, so most fit ntfy's
4 KB, which ntfy.sh keeps 12 hours; a longer one goes as one attachment,
kept 3 hours, 2 MB at most. ntfy.sh gives an address without an account
250 messages a day, shared with alerts sent through ntfy, so whole answers
stop at `reply.downPerDay` (150) and boards and acks 50 after that; the
board says `Few refreshes left today` when fewer than 20 remain. The
page needs `DecompressionStream` - Chrome 103, Safari 16.4, Firefox 113 or
later - and says so where it is missing; the rest of the page still works.
A phone paired on 0.8.0 needs no new pairing.

The rest of what the channel lives within (checked 2026-09-26, ntfy.sh's
account endpoint and docs; re-check when it changes its free tier):
attachments 20 MB live per address and 350 MB a day of bandwidth; the
request rate is a burst of 60 and then one per 5 s (its FAQ says 10 s;
chatq designs for 10 s, so the hot poll of 6 s for two minutes lives off
the burst). ntfy.sh sends `Access-Control-Allow-Origin: *` on
`/<topic>/json` and `/file/...`, so the reply page fetches with mode
`cors` and credentials `omit` under its `connect-src https:` policy with
no change to it. The page inflates with an output cap of 4 MB.

**A relay for the phone's sends.** Since 2026-12-17 ntfy.sh refuses a
publish from a web page on another site (403 "blocked"), so the reply
page's sends to it fail while its polls still work; the page then says
the server refused the send. The way round is a relay of your own on
Cloudflare's free Workers (100,000 requests a day, no card): the phone's
page sends and polls through it, and it passes chatq's topics on to
ntfy.sh. The PC keeps talking to ntfy.sh directly, so nothing new runs or
listens on the PC, which suits a locked-down workplace PC.

1. Make a free account at https://dash.cloudflare.com/sign-up.
2. Workers & Pages, Create, **Start with Hello World!**; name it (say
   `chatq-relay`) and Deploy. A first Worker asks for a `workers.dev`
   subdomain; it is in every pairing link.
3. Edit code: replace the sample with the whole of
   tools/relay/worker.js, and Deploy.
4. Open the Worker's address, `https://chatq-relay.<sub>.workers.dev`:
   it answers `{"error":"not found"}`, which is right.
5. Put that address in the setup window's **Worker** box (Connections tab,
   under CLOUDFLARE RELAY) and Save, or run
   `chatnotify -Relay https://chatq-relay.<sub>.workers.dev`. Then pair
   the phone again (`chatnotify -Pair` says "the phone talks to the
   relay"); while a phone is paired, the window and `-Relay` both say
   so. An old pairing keeps ntfy.sh and stays refused. To go back, empty
   the box or run `-Relay off`, and pair again.

Both refuse anything but an https address with no user, query or `#`
(`bad relay`); a bad value written into `reply.relay` by hand is
ignored, and the link names ntfy.sh. The
relay takes a POST of a sealed message (up to 4500 characters, sent on
as `text/plain` with no header of the phone's), the topic's poll (an
attachment's link moved to the relay) and `/file/<name>`; a topic not of
the PC's shape and every other path is 404, so it is no open proxy. It
keeps nothing and holds no secret, and sees the same sealed text ntfy.sh
does. A login in front of it (Cloudflare Access) would stop the page,
which sends none. Its worst case is someone spending the day's free
requests, which stops replies until the next day.

To update it (a new chatq may change `worker.js`; the changelog says
so): Workers & Pages, your Worker, **Edit code**, paste the new file,
Deploy; its **Deployments** list shows the new version's time. ntfy.sh
limits requests by address, and every Worker calls it from addresses
Cloudflare shares among its customers, so other people's traffic could
slow yours. The page then says "<host> is rate limiting - wait a minute
and try again", and the Worker's **Metrics** count its answers by
status: a 429 there is ntfy.sh's limit. Nothing on the PC sees it.

### The whole PC in VS Code, through a tunnel

VS Code's own [Remote Tunnels](https://code.visualstudio.com/docs/remote/tunnels)
open this PC's folders, files, diffs and terminal in a browser, at
`https://vscode.dev/tunnel/<name>`. That and chatq's alerts do different
halves of the same job, so they go together:

| | wakes the phone | what you can do there | what it needs |
|---|---|---|---|
| chatq's alerts and board | yes: Join or ntfy | answer, send, skip, stop, retry, allow, start a chat - Claude and Codex, queued runs too | a paired phone; no account of chatq's |
| a VS Code tunnel | no: its docs describe no push | everything VS Code does: edit, read a diff, run a terminal | `code tunnel` running, the PC awake, the same GitHub or Microsoft sign-in on the phone |
| Claude Code's Remote Control | yes: the Claude app | a Claude chat you run yourself, its permission prompts too | a Pro, Max, Team or Enterprise plan, and that chat's process running |

(The tunnel's and Remote Control's rows are from their own docs, checked
2026-12-14; neither was run for this.)

The board leaves out by design what a tunnel is for:
editing or browsing files, reading a diff, a terminal. So with a tunnel
on this PC, tell chatq its name:

```powershell
chatnotify -Tunnel my-pc      # the name code tunnel gave this PC; -Tunnel off takes it away
```

The setup window has it too: **Open in VS Code via tunnel**, last on the
Replies tab; emptied, it is off.

The board's foot then has **Open in VS Code**, which opens
`https://vscode.dev/tunnel/my-pc` in a new tab. Each project's header
has **VS Code** too, and a chat's view **Open in VS Code**: those open
that chat's folder (`.../my-pc/c:/Users/you/proj`), where the Claude
Code panel lists the folder's chats. An alert wakes the phone, the board
does the quick thing, and the link is one tap to the rest.

- **chatq does not start the tunnel**, sign in to it or keep the PC
  awake for it. Start it yourself: `code tunnel`, or `code tunnel service
  install` to have it there after a restart. The link is only as good as
  the tunnel: with none running, vscode.dev says so.
- **The link opens a folder, not the chat.** vscode.dev's documented
  address takes a machine and a folder, nothing that names a file, a
  command or a chat. A chat with no folder, a Recent or queue row whose
  chat the board does not show, and a folder on a share (`\\pc\x`) get
  no link of their own; the foot's still opens the PC.
- **The name and the folders travel sealed.** They go on the board
  alone, through the down topic, never in a push's text or link, which
  Join and ntfy can read. The tap itself is an ordinary visit to vscode.dev, sent with no
  referrer; what you do there is under your GitHub or Microsoft sign-in,
  not the phone's pairing, so the phone's key gains nothing.
- **In the tunnel's window the Claude Code panel drew** on a phone
  (Android, Brave) when tried on 2026-12-15; reports in the panels'
  issue trackers through 2026 say it, or Codex's, may not on others. The
  terminal is the way that does not depend on them: `claude --resume`
  there.
- **chatq's extension is not in that window.** It runs on the PC's own
  VS Code only (`extensionKind` `ui`, no web build); the board is chatq's
  phone side.
- **Working at another computer through the tunnel**, this PC sees no
  keyboard or mouse, takes you for away, and sends the phone its alerts.
  That is meant: this PC's toast is not where you are.

### Approve a tool call from the phone

A queued Claude run that meets a permission prompt - a `git push`, an edit
outside what its mode allows - used to be told no, and the job parked as
`needs input` until you were back. With `chatnotify -Permit on`, or
**Approve tool calls from the phone** in the Replies tab's **Phone may** list,
the run asks the phone instead and waits:

1. A 🔐 `permission` push, titled with the chat: `permission · #12 asks
   to run a command - tap to see it and answer by 10:17`. It names the chat and the kind of call,
   never the command.
2. The page shows the call itself - the command (its first 8 lines),
   the file and what an edit replaces, or the URL - with Claude's own
   description, the folder and the minutes left. What looks like a secret
   (`TOKEN=...`, `--password ...`, a URL's password, `ghp_...`, a long
   random run) shows as `***` - but only a plain value: one holding `$( )`,
   a backtick, `|`, `;`, `&`, `<` or `>` is code, and is shown as it is.
   When anything was hidden, or the call was cut to fit, the page says *Not
   all of this call is shown* - if you cannot tell what it does, Deny.
3. **Allow once** (pick it, then Send) runs that one call as shown,
   and the run goes on within about 10 seconds. **Deny** - with a note for
   Claude if you like - tells Claude no; it goes on without it, and the job
   ends `done`, its alert saying `you denied Bash(git push)`.
4. Nobody answers within `permit.waitMinutes` (10): the call is denied, and
   the rest of that run is denied without asking. The job ends as before,
   `needs input`, `denied Bash(git push) - no answer from the phone`.
   `chatqlist` and the board say `running · asks the phone: Bash, until
   10:17` meanwhile.

**Off by default, on purpose.** Before this, the phone could only ask
Claude for something; with permits on, a paired phone can make a command
run on this PC. So:
- An Allow approves exactly the call on the page and nothing else: no
  "always allow", no changed input, no other mode, and no later call of the
  run. `reply.maxMode` is not in play - no job's mode is raised.
- The phone is never asked about `AskUserQuestion`, a plan, a tool not in
  `permit.tools`, an edit of chatq's own `data/` or of a Claude settings or
  MCP file, or a command that names chatq's `data/` folder (best effort: a
  command can reach a folder without naming it). A path counts by every
  name it has - Git Bash's `/c/...`, the 8.3 short name, `\\?\`, an NTFS
  stream, `~` - and one that cannot be read counts as `data/`. Those are
  denied at once. A request whose file changed after the run asked is
  declined, never shown.
- At most 10 asks a run, 3 waiting at once, 20 an hour, and nothing more in
  a run once one went unanswered. The first answer to an alert wins; any
  later one is told `already answered`.
- The page's site is shared by every `phal40lax78.github.io` page
  ([below](#what-passes-through-whose-servers)); serve the page from a
  site of your own (`chatnotify -ReplyPage`) before turning this on.

**When it asks.** Only for a queued Claude run - chatq runs Codex's `exec`
with approval `never`, so a Codex job never asks mid-run (FUTURE_WORK.md has
the two ways it could) - in a mode that prompts at all: `default`, `manual`,
`acceptEdits` or `auto`. `dontAsk` and `bypassPermissions` never prompt,
and a `plan` run has no plan card to ask about: it ends `done`. Replies
must be on, a phone paired, and Join, ntfy over https or a command given
the link (`-CommandLinks on`) there to carry it. The phone is asked even while you are at the PC: a queued run has no
window to ask in, and the toast says so. Anything else, and the run denies
as it always did.

**How.** The run starts `claude -p` with `--permission-prompt-tool` and a
small MCP server of chatq's own, the bridge: this script, in a hidden
Windows PowerShell, which claude starts itself. The bridge does no network:
it writes each request into `data/permit/<job>/`, and the watcher - the one
process that sends pushes and polls the reply topic - sends the push and
hands the phone's sealed answer back. The bridge believes an allow only
when it opens that answer itself with the phone's key and it names that very
request, so nothing that can write into `data/` can allow anything - only
deny. A bridge that fails to start ends the run at its first prompt; the job
is queued once more without it (as `continue` when the prompt reached the
chat), and `chatnotify` says `the last run could not start the bridge`.
`data/logs/permit.log` is the bridge's side of every request, and
`data/logs/replies.log` the watcher's.

Not covered: chats you run straight in VS Code or a terminal (they would
need a hook in your Claude settings), answering at the PC, and approving a
plan. (A question in a chat you run yourself has
[its own section](#answer-claudes-questions-from-the-phone).)

### Answer Claude's questions from the phone

When a chat asks a question with its `AskUserQuestion` tool - the dialog
with a header, one to four questions, and two to four options each with a
description - the phone can show it, and, if you turn that on, answer it.

**Seeing it** needs nothing turned on. It is for [the chats you run
yourself](#chats-you-run-yourself), and chatq reads it from the chat's
transcript, as the overlay already does:
- The board's row for that chat says `a question: <header>` (or `2
  questions: Reach, Repoint`) in place of `input needed`.
- The chat's card on the board, and the page of the `needs input` alert,
  show every question with every option and its whole description. A very
  long text is cut, and says so; an option's preview is not shown.
- The push itself never carries the question: it says `waiting on you: input
  needed (a question)`, as before. The question travels only on the sealed
  down topic ([below](#what-passes-through-whose-servers)).
- With `-FullText off` the page still shows the question, and nothing else.
- The push goes as any `needs input` alert does: after 20 seconds of
  waiting, and only while you are away. The board shows the question
  whenever you look.

**Answering it** is on by default (since 1.2.3; `chatnotify -Ask off`, or
**Answer Claude's questions from the phone** in the Replies tab's **Phone may**
list, turns it off). It needs replies on, a phone paired, and Join, ntfy
over https or a command given the link (`-CommandLinks on`) to carry it.
Answer in the question's card, not in the Send box below it: that box
queues a new prompt, and one sent behind a question asks again before it
goes, once the PC has answered. How it works:
1. chatq installs a small Claude Code hook, as the plugin `chatq-ask`,
   through Claude Code's own CLI (`claude plugin marketplace add`, `claude
   plugin install`). It never edits your Claude `settings.json`. It goes in
   the Claude home the overlay watches, and `chatnotify` says which. The
   plugin shows under `/plugin` in Claude Code, and `chatnotify -Ask off`
   removes it.
2. When a chat then asks, the hook runs beside the VS Code dialog, not in
   front of it: the dialog is there at once, as always. The hook holds the
   question for the phone for `ask.waitMinutes` (240).
3. On the phone, pick an option per question - or type your own under
   **Other** - and tap **Send**: the question has no button of its own,
   **My answer** is the first choice and the one Send sends it. The PC
   reads it within about 20 seconds, the hook gives it to Claude, and the
   dialog closes.
4. **The first answer counts,** the PC's or the phone's. If you answer at the
   PC first, the phone's Send is told `already answered at the PC`.

**What it can and cannot do.**
- **An answer is text.** Claude gets it as your answer and goes on in the
  chat's own mode. No tool runs because of it, no permission is added, and
  no mode changes. The phone can pick an option or type a line, and never
  says no: there is no deny, and to say none of these, use **Other**.
- **The mode gate.** With a cap set (`reply.maxMode`), a chat in a mode
  above it cannot be answered from the phone: the card is read-only and
  says `that chat runs in bypassPermissions, above the phone's limit`. With
  none (`keep`, the default) every mode can be. The mode is checked again
  just before the answer goes in.
- **Believed only on the phone's own seal.** The hook opens the phone's
  sealed message itself with the phone's key, and it names that one chat and
  those exact questions. Nothing that can write into `data/` can answer for
  you. The permit bridge's limits apply: a process already running as you
  could use the key.
- **Not answerable, only shown,** and the card says why (`Answer it at the
  PC - ...`):
  - A question asked before the hook was loaded in that chat. Once the
    watcher has installed it (or after `-Ask on`), new chats have it;
    reload a VS Code window for the chats already open in it.
  - A terminal chat (`claude` in a console): `Answer it in the terminal.`,
    for now. The hook has not been checked against the terminal's own prompt.
  - A Claude Code older than 2.1.283, or too many questions on the phone
    at once: 5 held, and 30 an hour.
  - A queued run of chatq's: it is told to make the most reasonable choice
    and go on, as before.
- **Late.** Past `ask.waitMinutes`, or once its chat's process is gone (a
  VS Code reload that restarts it), the card turns read-only: `the phone
  could answer until 14:02`. The dialog stays either way.

**Did it land?** This rests on how Claude Code takes a hook's answer, which
its documentation does not describe. So the watcher looks at the chat's
transcript after each answer it relayed, and says when it did not work:
- `<chat> did not take the answer from the phone - answer it at the PC`: the
  question is still open.
- `<chat> went on without your answer - check it at the PC`: the CLI took
  the go-ahead and dropped the answers.

`chatnotify` then says `the last answer from the phone did not land`, and
`data/logs/replies.log` has the line. A push names the chat, never the
question or the answer.

**What it costs.** Each held question is one hidden Windows PowerShell of
up to about 130 MB, loading only the parts of chatq the hook uses (15 of
22): 4-8 seconds to start, which
delays nothing at the PC. At most 5 are open at once (`ask.maxOpen`), so up
to about 0.65 GB. The hook does no network: the watcher alone polls the
reply topic and sends pushes, as for permits. `data/logs/ask.log` is the
hook's side. Any failure of the hook leaves the dialog exactly as it was.

**`-Manual`** prints the hook for you to paste into your Claude settings
yourself, and turns `ask.on` on: `chatnotify -Ask on -Manual`. `chatnotify`
then says `on (a hook you added)`, or `on, but no hook found`. A Claude Code
policy that allows only managed hooks blocks both routes; then `-Ask on`
refuses and changes nothing, and an administrator can add what `-Manual`
prints to the managed settings.

**Turn it off** with `chatnotify -Ask off`: it removes the plugin and its
marketplace through Claude Code's CLI. Questions still show on the phone.
The page's site is shared like permits' ([above](#approve-a-tool-call-from-the-phone)):
serve it from your own (`chatnotify -ReplyPage`) before turning this on.

### Pairing

A reply needs the phone paired once. `chatnotify -Pair` - or **Pair
phone** in the setup window, or `-Reply on` with no phone paired, or the
first Save of the window (Reply from the phone starts ticked), or a `y` to
the question `-ApiKey`, `-Ntfy` or `-CommandLinks on` ask in a console -
sends one push, `tap to let this phone answer chatq alerts - within 15 min`:

1. **On the phone,** tap it. The page says **Pair this phone with chatq on**
   and your PC's name; tap **Pair**. The phone makes a key of its own, sends it to
   the PC sealed to a public key the push carried, and shows a six-digit
   code, `123 456`.
2. **On the PC,** confirm the same code (or skip it, with the trade
   below: `-TrustJoin on`). `chatnotify -Pair`, in a console
   that can ask, waits for the answer and asks,
   `Android - Chrome 128 answered - code 123 456` and
   `same code on the phone? (y/n)`; Ctrl+C stops waiting and leaves the
   pairing open. Later, `chatnotify -Confirm 123456`; in the window, the
   **Confirm** beside the answer with that code. A push saying
   `paired - Android - Chrome 128` follows.

**Why the code.** The pairing push goes where alerts go, and more than your
phone may read it: Join's servers log it, an ntfy topic is read by anyone
who has its name, and a command given the link (`-CommandLinks on`, for a
phone with neither Join nor ntfy over https) sends it wherever it sends.
Whoever reads it could answer it first, with a key
of their own. So an answer pairs nothing by itself: it waits, up to five of
them, each with the code of the key it carries, and the phone that is paired
is the one whose code you confirm. An answer whose code your phone does not
show is someone else's. `-Confirm` refuses a code two answers share - pair
again then.

**Skipping the code: `-TrustJoin on`.** `chatnotify -TrustJoin on` (or the
window's **Pair at once when only Join carries the pairing alert** on its
Replies tab, ticked on a first setup) skips
the code, only when the pairing alert went through Join alone: no ntfy topic
and no command carried it. The first answer to it is then paired at once,
with nothing to compare or type. The trade: you trust Join's servers, and
whoever can read what they log, with control of this PC for the 15 minutes
the pairing is open. Whoever answers first is paired, and a paired phone can
queue prompts to Claude, and approve tool calls with `-Permit on`. Every
device the Join `-Device` setting names gets the link, and the first to
answer pairs. The `paired - <label>` push names who was paired; if it is not
your phone, pair again. Off by default (`reply.trustJoin`). With any other
channel set up, the code is asked as before. A reply page served from your
own copy (`-ReplyPage`) still shows the code until it is updated; the PC
pairs all the same.

#### By QR code

`chatnotify -Pair -Qr` (or `-Qr` alone) pairs by the phone's camera
instead of a push: the same link is drawn as a QR code in the console,
black on white, with `scan this with the phone's camera by 14:32, then
Pair on the page that opens`. Scan it, tap **Pair** on the page, and
confirm the six-digit code at the PC as before (`-Confirm 123456`, or the
y/n that console asks); `-TrustJoin` does not apply, so the QR code always
asks for the code. `-Reply on -Qr` pairs this way only when no phone is
paired; a paired phone stays.

Treat the QR code on the screen as you treat the typed code. It carries the
same link the push does, so it holds no secret: whoever sees it can only
ask to pair, and an answer pairs only when you confirm its code, so confirm
only the code your own phone shows. It stops working after 15 minutes, once
a phone is paired, or when a newer pairing starts, and pairing it replaces
this PC's pairing as `-Pair` does.

It needs a console window that can show it: Windows Terminal, or a console
whose font draws a block character one column wide (not a Korean, Chinese
or Japanese console font), at least as wide as the code (about 90 columns,
more for a long `-ReplyPage`; zoom out with Ctrl+minus if not), and not
redirected. Each refusal says why and changes nothing - the phone paired
before still works - and `chatnotify -Pair` sends the push instead. A window
shorter than the code draws it anyway, with a line to zoom out. The camera
opens the phone's default browser: if the key lives in another browser,
open the page in that one, or taps on alerts there say `unpaired`. The
setup window has a **QR code** button (the QR mark) that
draws the same code in the window, with no console needed.

#### Forget and cancel

`chatnotify -Forget` makes this PC forget the phone: its key, name and
pairing time go from `data/config.json`, the reply window is shut and every
alert already out stops opening a reply. Replies stay on and the topic stays,
so `chatnotify -Pair` pairs a phone again; the phone's pairings with other
PCs stay, and listening all the time (`-Listen always`) ends with the phone
and starts again at the next pairing. It prints `phone forgotten - chatnotify
-Pair pairs one again`, or `no phone was paired`.

`chatnotify -CancelPair` ends a pairing that waits: its alert and QR code
stop working now, and the answers waiting for confirmation go. A phone that
is paired stays; one that was replaced when the pairing started is not
brought back, so with no phone paired replies are closed until you pair
again. It prints `pairing cancelled` or `no pairing was waiting`. In the
setup window these are **Forget phone**, the bin, and **Cancel pairing**,
the x, in the Pair row.

**Pairing again replaces this PC's pairing.** Each `-Pair` makes a new reply
topic and drops the old phone's key at once, so the pairing the phone had
with this PC - or whoever held its key - stops working, and so does every
link already out there. The phone's pairings with other PCs stay. A phone
that is already paired with this PC says so before it pairs again: only
continue if you just pressed Pair phone on your PC, and it shows where
replies would go. The pairing needs a way to the phone that carries a link -
Join, or ntfy on an https server - and is refused, with nothing changed,
without one.

**One phone, several PCs.** The page keeps one pairing per PC, so a phone
can answer alerts from your desktop and your laptop. Pair each PC the
same way. A phone already paired with another PC asks **Pair this phone
with chatq on `<PC>` too**, names the PCs that stay, and wants a second tap
to pair. A PC is told by the name its pairing link carries (the machine
name): pairing a PC again replaces only that PC's pairing, and a PC with a
new name is added beside the others. An alert's link carries a short
mark, `i=`, that is made from the pairing's key and the alert's id, so the
page opens the alert with the key of the PC that sent it; it differs on every alert
and tells nobody which PC it was. It only picks among pairings the phone
holds, and a link that names none the phone holds says
`This phone is not paired with the PC that sent this` and sends nothing.
That also reads on an alert from before its PC was paired again: pairing
again ended it, and a newer alert from that PC works.

A link with no mark - one from before this, or from a PC not yet updated -
goes to the one pairing if the phone has only one, and to the PC whose key
opens a permission request's card; otherwise the page asks **Which PC?**
with a row per pairing: its name, when it was paired and its code, which
tells two PCs of one name apart. Tap one, and the page remembers the
choice for that alert. Each row has a **Forget** (two taps), which clears
the phone's pairing with a PC you no longer use or have renamed; the PC
side is untouched. After a Forget in an alert's list, the PC that is left
stays a row to tap: the alert is not sent to it unasked. Opened bare, the page does the same, then opens the
board of the PC you tap; on the board, **Other PC** goes back to the list.
The board shows one PC at a time. A board opened from an alert is that
alert's PC.

A browser with no IndexedDB, the one that keeps the key in `localStorage`,
keeps one pairing only: another PC's pairing replaces it, and its card
says `This browser keeps only one pairing.`

**After updating,** pair once more the PC that was overwritten before this
(the phone held only the last PC's key): it gets the `too` card, and both
PCs work. Update every PC: a link from one not updated has no mark, and
with two pairings on the phone it goes through **Which PC?**.

### Chats you run yourself

Only prompts queued with `chatq` went through the watcher, so they were all
that alerted: a chat you run straight in VS Code, or a terminal's `claude`,
never reached the phone. Now it does, from [the overlay](#the-overlay),
which reads every open chat's state on each pass anyway:
- `needs input` (priority 2) once a chat has waited on you for 20 seconds -
  a prompt answered at once never alerts - saying what it waits for, where
  that is known, and its folder. When it waits on a question, the alert's
  page and [the board](#the-board-any-chat-from-the-phone) show the
  question with its choices; you answer it at the PC, or from the phone with
  [`-Ask on`](#answer-claudes-questions-from-the-phone);
- `done` (priority 1) when a chat finishes a turn, with the end of its reply,
  and never for a turn you stopped yourself with Stop or Esc;
  one the limit cut off says so, and - with [auto-continue](#auto-continue)
  on - what it does about it (`· never auto`); when it queued a continue,
  the alert is `limited` (priority 0) about that job instead: `stopped by
  the usage limit · auto-continues 13:01`, with **Don't continue** on the
  page. An `-Events` list without `limited` drops that one.

**Only while you are away:** no keyboard or mouse for `quietMinutes`. While
you are at the PC nothing is sent at all, not even the toast - the overlay
shows it. Once you are away they go whichever window is in front, the
chat's own VS Code window included. A `done` that finished while you were
still at the PC is not news by then, and is dropped; one that finished after
you left goes as soon as you count as away. With `quietMinutes` 0 you never
count as away, so none go - unless `phoneWhilePresent` is on. `"phoneWhilePresent": true` in `config.json`
- or **Send even while I use this PC** in `chatnotify -Setup` (Alerts tab; ticked on a first setup), or
`chatnotify -WhilePresent on` - sends them at the PC too, as soon as they
happen - being at the PC is not watching that chat. It opens the phone gates only (these, the reset ask,
and chatq's own job alerts); a window still reloads only once you are
really away.

When an alert is held back because you are at the PC, `data/logs/overlay.log`
says so once per chat and wait: `phone: no needs input alert for <chat> yet
- you are at the PC`, so a missing push does not look like Join not
sending. A chat already waiting when the alerts come on - the first phone
channel set, or `-LiveAlerts on` - is armed as if you had seen it start
waiting, so it alerts after its 20 seconds once you are away; a chat busy
then arms itself at its next change, and an overlay restart still starts
quiet.

Every phone alert - these and chatq's own - ends with a line of usage
and the chats at work, e.g. `Claude 5h 42%, week 18% · 3 working, 1
waiting` - the reply page shows it under the title too. The chats are
the overlay's count, background work included: a chat with a workflow,
background agent or background shell still running is working. A provider at 0%
in every window is not in use and left out. Replies, pairing and
permission pushes leave it off.

**Never** about a chat chatq itself is running a prompt in (that one alerts
through the watcher), a side chat, or twice for one chat and event within 3
minutes. An overlay that has just started sends nothing about chats already
waiting. `-Events` filters these as it filters the rest, and each carries a
reply link: **Send** queues the text for that chat, and it goes in once the
chat is idle - while the chat still waits on a prompt at the PC, the push
says it goes once that is answered there.

**The overlay has to be running** - on Windows it starts by itself - and
only the Windows overlay sends them; there are none on macOS or Linux. The
overlay loads its code once, as it starts, and restarts on a newer copy by
itself within a minute or so ([it keeps up with its code](#the-overlay)).
One started by a copy older than that look has none: `chatoverlay -Stop`,
then `chatoverlay`, once. The alert is written to `data/outbox/` and a
hidden process sends it, so the panel waits on no network; `data/logs/outbox.log` says what became of each,
and one not sent within 30 minutes is dropped.
`chatnotify -LiveAlerts off`, or **Chats I run myself, when I'm away** in
the window's **Also alert on** list, keeps the phone to what chatq runs.

### Usage heads-ups

Three alerts under one event, `📊 Mk.5 · usage`:

| kind | when | says |
|---|---|---|
| threshold | a 5-hour or weekly window, Claude's or Codex's, reaches `-UsageAt` (90%) | `Claude 5h at 91% · resets 13:00 · 3 queued` |
| soon | a limit resets in 10 minutes with prompts queued in it | `Claude resets 13:00 · 3 queued · they go then, 3 at once` - with **Send now**; `one at a time` where one chat goes at a time (`"parallel": 1`, or all in one chat), `2 at a time` where more are queued than the 2 that can go |
| reset | a limit reset with two or more prompts queued | `Claude limit reset · 3 queued · sending #12 now` |

- **Threshold** comes from [the overlay](#the-overlay), which already asks
  for the usage every few minutes - so Windows, with the overlay running;
  `chatnotify` says when it is not. Up to three thresholds (`-UsageAt 75,
  90`, or the **Usage at** boxes in the Phone alerts window's Alerts tab:
  a + adds a box, the x on a box removes it, at three the + goes); at 95%
  with both new, one alert says 95%. A figure that is stale, over 30
  minutes old, or of a window already limited never alerts.
- **The character** says a line at the same thresholds, with or without
  the phone: the skin event `u90` when a window passes the highest
  threshold set, `u75` when it passes a lower one, each once a window and
  only the highest crossed in one look (docs/skin-pack.md). It follows
  `usage.at` alone, so `-UsageAlerts off` does not silence it, and with
  the default `[90]` there is no 75% line: it comes only where 75 is set.
  Like the character's other lines it is written to `data/logs/lines.log`.
- **Soon** and **reset** come from the watcher, on every OS. Soon goes only
  for a wait that was 30 minutes or more: the 15 minutes the watcher
  guesses when a check gives no reset time is not a reset. **Send now** on
  its page is `chatqrun -Now` from the phone: the watcher forgets its waits
  and checks the limit first, so nothing is typed into a chat while the
  limit still holds, and a chat busy at the PC is still left alone. It
  queues nothing and picks no mode.
- Each alert goes once - recorded in `data/usage-alerts.json` before it is
  sent. Like every alert, at the PC it is the toast; away, the phone.
- A `phoneEvents` list gets them only once `usage` is in it (`-Events`, or
  the window's **usage** box). `-UsageAlerts off` stops the thresholds,
  `-UsageReset off` the other two.

### VS Code tasks

A task from `tasks.json` (this repo's Try, Package, Publish) that ends
alerts like a chat finishing: exit 0 is `done` (`Try finished, 2m 14s ·
Chat-Session-Agent-Mk5`), any other code `failed` (`Package failed, exit 1,
41s · Chat-Session-Agent-Mk5`). It goes the way every alert does - toast,
phone, your command, `alerts.log` - and meets the same gates: the events
list (`done` and `failed`), quiet while you are at the PC, quiet hours
(`failed` is urgent by default).

- **Nothing for** a task you stopped (or ended with Ctrl+C), a background
  task (`isBackground`), or one that ran under the minimum: **30 seconds**,
  `chatnotify -TaskMinSeconds 60` (0 to 86400), or the **VS Code tasks over**
  *n* **s** row in the Phone alerts window's Alerts tab. `-TaskAlerts off`,
  or untick the row, stops them all. The minimum and the switch are read
  when the alert is sent, so a change needs no reload.
- **The text** is the task's name (its codicon, as in `$(beaker) Try`, is
  left out), its workspace folder, the run time and the exit code. A task's
  terminal output is not available to an extension, so none of it is in the
  alert. A task that only depends on others (Try runs `Try build`) alerts
  under its own name. VS Code does not say which task depends on which, so
  when background tasks have started since such a task began (a `Dev` over
  two watchers, open for hours), it is not taken as the name of whatever
  ends meanwhile: that task alerts under its own name and run time (but a
  `Try` run while a watcher that started after it is open then alerts as
  `Try build`).
- **How it gets there.** The extension writes a small file in
  `data/task-alerts/` when a task ends, and the overlay's once-a-minute
  extras pass sends it (so up to a minute late) and deletes it first, so it
  goes once. It is a file because Try restarts the overlay: the alert is
  sent when the overlay is back. One that waits over 30 minutes is dropped
  (`data/logs/overlay.log` says so), and turning the alerts on later sends
  no old ones.
- **Limits.** Windows only, with the overlay running (`chatnotify` says when
  it is not) and a chatq `data/` folder; a task that started before the
  window's extension loaded, or in a window that then reloaded (as Install
  does), has no alert. The run time is wall-clock, so a sleeping PC counts.

### Quiet hours

```powershell
chatnotify -QuietHours 00:00-07:00                  # this PC's clock
chatnotify -Urgent failed, 'needs input'            # what still comes through; none for nothing
chatnotify -QuietHours off                          # what was held goes now
```

In the window the phone's alerts are **held**, not dropped. `failed` still
comes through - a refused login or an unreachable service holds every
queued prompt all night - and whatever `-Urgent` names. When the window
ends, one `🌙 Mk.5 · summary` push lists what was held,
`held 00:00-07:00: 2 done, 1 needs input`, then a line each; the next
alert, the watcher or the overlay sends it, whichever comes first, and one
that does not go is tried again. The toast and `alerts.log` go on as ever,
and your command runs with `$env:CHATQ_QUIET` = `1`, so a Pushover or
Telegram command can hold itself. Tests, replies and the pairing push
always go, and so does a
[permission request](#approve-a-tool-call-from-the-phone): a run waits on
it, and a held one could only run out. The summary answers no particular job - **Status** lists them,
and `chatqrun <n>` works at the PC.

### A second alert for a question left waiting

```powershell
chatnotify -Reping 30       # 15 to 720 minutes
chatnotify -Reping off      # the default
```

A queued job that stopped on `needs input` and was not answered sends
that alert again after the time set, worded `still waiting on you`, and
a last one as long after that; then no more. An answer typed at the PC,
a reply queued from the phone, or the job removed or run again stops it,
and a job that stops again starts afresh. A reminder more than three
hours overdue is skipped, so switching it on does not ping old jobs. Both
watchers send them and stay up for the next one
([Invoke-ChatqReping](src/watcher.ps1)); one that falls due while another
job runs goes when that job ends. Presence and
[quiet hours](#quiet-hours) apply as to any alert. Only queued jobs: a
chat you run yourself gets no reminder.

### Read aloud

`chatnotify -Say 'needs input', failed` has Join speak a short line on the
phone for those events - `Parser rewrite needs input`, not the alert's
text; in Korean, `<title> 입력을 기다립니다`, for a chat with a Hangul title
(`-SayLanguage auto`, the default; `en`, `ko` or another language code force
one). It is off until you name events, because Join speaks through the
phone's speaker as well as headphones. Never in quiet hours, and never for
a reply, the pairing push or the summary; ntfy has no speech. `-Say test`
and `-Test` try it.

### Reply from Tasker

An alert's link takes one more thing, `&text=` with the words URL-encoded.
The page puts them in the box, says **Filled in from outside the page -
check it, then Send.**, and waits. **Send is still a tap in the browser, on
purpose:** a link that sent by itself could be opened by anything - another
app, a web page, a restored tab - and would send with your phone's key.
Only alerts that take a prompt use it: not a test, a usage alert or the
summary. The text is in the page's address until the page takes it out, at
once, and in whatever Tasker keeps; a browser may keep the address in its
history, so treat it like anything typed into the browser.

A Tasker profile turns that into a reply typed outside the browser.
**First check what was not confirmed:** that Join's own *Push Received*
event fires for chatq's pushes and names the link `%joinurl`.

1. **Check Join's event.** Profile → Event → Plugin → Join → *Push
   Received*; task: Flash `%jointitle | %joinurl`. Then `chatnotify -Test`
   with the phone away from the PC: the flash shows
   `🔔 Mk.5 · test | https://…/reply.html#v=2&a=…`. If the variable list (the
   tag icon in the task) names the URL differently, use that name below. If
   the event never fires for chatq's pushes, stop here.
2. **Filter.** Titles carry the chat's name, so filter on the link: the
   entry task starts with Stop If `%joinurl` !~ `*/reply.html#*`. Then
   Variable Set `%ChatqLink` to `%joinurl`, `%ChatqTitle` to `%jointitle`.

**Route B, Tasker alone:** then, in the same task,
- Input Dialog, title `%ChatqTitle` → `%input`;
- Variable Convert `%input` → *URL Encode*, into `%ChatqText`;
- Browse URL `%ChatqLink&text=%ChatqText`.

**Route A, a reply field in the notification (AutoNotification):**
3. AutoNotification → Notify: Title `%ChatqTitle`, Text `%jointext`, a
   *Reply* action with the command `chatqreply`, Id `chatq`. Join's own
   notification stays too; AutoNotification Cancel (app Join, title
   `%ChatqTitle`) drops it if you want one.
4. Profile → Event → Plugin → AutoNotification, Command filter
   `chatqreply`. Check with a Flash which variable holds what was typed
   (`%anreply` is the likely name).
5. Entry task: Variable Convert it → *URL Encode*, into `%ChatqText`, then
   Browse URL `%ChatqLink&text=%ChatqText`.

The link already ends inside its `#` part, so `&text=` joins it, and
nothing after `#` reaches any server. The page opens with the text in the
box: check it, tap **Send**. The phone's key stays in the page; Tasker
never sees it.

### What passes through whose servers

| | what it sees |
|---|---|
| Join | the alert's text, as before, and its link: the page's address, an alert id, a mark of eight letters that says which pairing sent it (new for every alert, made from the key and the id), the event, the job's number, the first 20 characters of the chat's title, which tool and the job's state. No key: without the phone's own, none of it answers an alert. Join's push is a GET, so its server logs have all of that. The pairing push carries more - the reply topic, a public key made for that pairing, and the PC's name - and still nothing that answers an alert |
| Join, read aloud | for the events you chose (`-Say`), a spoken line as well: the chat's title and what happened - shorter than the alert's text, which Join sees anyway |
| ntfy.sh | the reply topic, and what the phone posts to it: sealed, so ntfy.sh sees when a reply came and how long it is, never what it says. With ntfy as your alert channel too, its alert topic carries the alert text and the link, as Join does |
| your relay, with `reply.relay` | what ntfy.sh sees of the phone's side - both topics' names, the sealed posts and polls, their times and sizes - and the phone's IP address, which ntfy.sh then no longer sees. Never what a reply or an answer says. The relay keeps nothing itself; Cloudflare's own request logs are Cloudflare's |
| a permission request | Join, and an ntfy alert topic, get the chat's title, the kind of call (`asks to run a command`) and a card sealed for the phone: the command, Claude's description of it and the digest it must be answered with, AES-256 under an HMAC with keys from the phone's key and the alert's id - the other direction's own keys. Neither can read or change it. The answer goes back sealed through the reply topic, as every reply does |
| a question | Join, and an ntfy alert topic, get only `waiting on you: input needed (a question)`. The question and its options travel only on the sealed down topic, and your answer only as a sealed reply through the reply topic ([answer it](#answer-claudes-questions-from-the-phone)) |
| ntfy.sh, the down topic | what the PC sends the phone - [whole answers](#the-whole-answer), [boards](#the-board-any-chat-from-the-phone), acks: when each went and how long it is once compressed, never a title, folder, prompt or answer. A long answer's sealed file for 3 hours. Neither topic's name is in any push, and nothing but timing ties the two together. Join sees two more fields in each alert's link, `f=1` and `o=<time>` |
| vscode.dev, with `-Tunnel` | nothing from chatq: the tunnel's name goes to the phone on the sealed board only. A tap on **Open in VS Code** is your own visit to vscode.dev, with no referrer, under your GitHub or Microsoft sign-in |
| GitHub Pages | only that the page was loaded. It is one static file that loads nothing else and posts only to the reply topic; the part of the link after `#`, which says which alert, never leaves the phone. The phone keeps its key in the browser, in IndexedDB, as a key that will not export - in `localStorage` only where there is no IndexedDB, and the page says so |

**The page's site is shared.** A browser keeps the key per site, and every
`<user>.github.io` project page is one site: a script on another of that
account's pages, opened in the same browser, could use the key - not copy
it, but post replies with it. `chatnotify -ReplyPage <https URL>` serves
the page from a copy on a site of its own, a custom domain or a
`<name>.github.io` of its own. A phone paired on the old site has no key on
the new one, so pair it again there - every PC.

Since 0.9.0 the same goes for reading: such a script could use the key to
ask for the board or an answer, and read what comes back, as the page
does. `-ReplyPage` is still the fix; `-Compose off` takes the board out of
it, and `-FullText off` the whole answers.

## The overlay

```powershell
chatoverlay                 # start it (or show it again)
chatoverlay -Stop           # closed until you next sign in (Windows)
chatoverlay -AutoStart off  # not with every shell and VS Code window (on Windows it is)
chatoverlay -Print          # the same, once, in this console
```

`charlie`, its name from 0.10.11 to 0.11.10, still works and does the same.

![The overlay, in the dark look - a narrow wine-black panel, as wide as a tile, inside gold lines: Claude's usage gauge - two thin bars and no words, the five-hour window full in red, the weekly under half - and the next queued prompt's time under it; then four chats, each a bordered tile alone with a seven-segment clock in its state's colour - one amber, waiting on input for 3 minutes; one green, working for 1; one grey, idle for 30 hours; and a dashed purple one, its clock in dashes, for a prompt queued for a chat that is not open](docs/demo-overlay.png)

*The frame above is the 1.5.7 panel's and is no longer redrawn; the native panel has changed since, so it can differ in small details.*

A small panel in the top-right corner that stays above other windows - on
Windows no wider than a chat's tile, about 150 units:

- **Usage at the top, live.** Claude's five-hour and weekly windows, and one
  model's weekly window once it is used; Codex's weekly (and five-hour, on a
  paid plan); Copilot's monthly chat and code quotas, or premium requests on
  a paid plan. On Windows each is a gauge: a thin bar a window, filled to
  its percent, amber or red as Claude's own usage view would colour it -
  red at the limit, faint for a figure gone stale - and no words. Over
  them a thinner line fills as the time to the next
  reset runs out (the 5h window's while one is ahead, else the week's in its
  last 5 hours, on the 5h's scale - none, no line, with the 5h fully
  available; a provider with no 5h window counts to the week's), in
  Character view's EXP colour. Rest the
  pointer on it and its card comes up: the usage line, numbers alone -
  each window's percent, when one resets (the latest of a window at its
  limit, else the 5h one) and when the figure is from. With two providers
  open, a mark at the left says whose: `Cl`, `Cx`, `Cp`, `Ag`. The panel shows
  the providers with a chat or job open now - Claude's while any chat
  is, Codex's while a Codex job is queued or runs, Antigravity's while an
  Antigravity chat is open (a week row and no 5h one) - and any provider
  whose usage was spent within the last 5 hours, wherever:
  claude.ai in the browser, the Antigravity sidebar, another PC on the same
  account (the overlay notes when a window's percent rose, in
  `data/overlay.json`'s `header.usage[].spentAt`). Copilot's has no rows,
  so it shows only when its usage was spent lately - collapsed too. On macOS and in `chatoverlay -Print` it
  is a line each, `Claude  5h 41% · week 74% · Fable week 2%   22:22`,
  ending with when its figure is from; the window you wait on says when it
  resets - `5h 100% resets 13:00` - the latest reset of those at their
  limit, in red, else the 5 h window's, and the time goes once it passes.
  `chatoverlay -UsageView bars` makes those a bar and a reset countdown per
  window, and every provider shows there.
- **Every open Claude chat,** in the colour of what it is doing. Amber is
  waiting on you (a permission prompt, say) and goes to the top; green is
  working; grey is idle. On Windows a row is a tile in that colour alone,
  one a line, its border drawn in it, with a big seven-segment
  clock lit in it over the faint ghost of every segment: how long the chat
  has worked, waited on you or sat idle, in hours and minutes (`0h05`,
  `2h05`), moving by the minute; days and hours from a day (`1d03`). A
  tile whose chat needs you - amber, or cut off - has its ground washed in
  its colour, one at work a little, the rest none. The chat's project,
  title and words are on [its card](#the-overlay), which a rest on the row
  brings up. The words say only what the tile cannot: never `idle`,
  `working`, `running` or `needs you`, which its colour says, but a
  cut-off's reset, a queued prompt's place, what a chat waits on or works
  at - with no age, since the clock tells that. The tile is the row's
  **open**: under the pointer a ring lights round it ([Open a chat from
  its row](#the-overlay)), and the chip that rings it has **delete** as a
  small bin. No row there shows what you typed; the card does. On macOS
  and in `chatoverlay -Print` a row is its project and title by a dot in its
  colour, its age in its words and its newest prompt under it - none with
  compact rows (`chatoverlay -Compact on`). A chat
  open in two windows is one row. A VS Code Claude tab with no process
  behind it - one a window's reload brought back, say - is an idle row too, not a Recent line. A tab
  carries no session id, so
  [the extension](#chats-open-in-vs-code-and-the-extension) matches it
  to its chat by its label, the title's first 24 characters, among each
  workspace folder's 200 newest chats: an untitled tab (`Claude Code`), a
  label two tabs of the window share and one two chats would give are
  left out, and so is a chat in another `CLAUDE_CONFIG_DIR` than the
  window's.
- **Work a chat sent to the background counts as working.** The turn that
  starts a workflow, a background agent or a background command ends at
  once, and Claude calls the chat idle while the work goes on. Its row stays
  green, and what is running and for how long is said: `workflow 12m`,
  `2 agents 3m`, `shell 5m`, or `background` for a mix - on Windows the
  words alone, on its card, as the tile's clock counts the time. It is judged as
  [Reloading safely](#reloading-safely) judges it, in any folder, with
  background commands added: a shell counts while one of Claude's own shells
  still runs under the chat's `claude` process, so one ended from the task
  list stops counting at once. A dev server a chat started reads `shell`
  for as long as it runs. Each transcript is read on from where the last
  look stopped, so this costs next to nothing between looks. A slash command counts as the newest thing sent. Claude Code writes
  `/compact` down only once it ends, so while it runs a row's prompt line
  says a command is running rather than showing the prompt before it. At
  the tile's left, in its colour, a mark says where the chat runs: a
  window with its title bar for a VS Code panel, one with `>_` for a
  terminal's `claude`, and one with a play triangle while a queued prompt
  runs in it - `claude -p` registers as an SDK run (`sdk-cli`), which had
  drawn as `>_` - or a bare window when that is not known. A job or a
  cut-off chat, open nowhere, has a ring, with the triangle in it while
  the job runs. The phone's board says `a queued prompt` there.
- **A dot for a turn you have not seen,** on Windows only. A chat
  that went from working or waiting to idle while you were elsewhere gets
  a dot - cyan in the dark look, blue in the light - on its tile's top
  right corner, and the collapsed line and the
  tray icon's tooltip count them (`2 new`). A chat with a VS Code tab
  of its own goes by that tab: it gets the dot unless its tab was in
  front of a focused VS Code window as it finished, another tab of the
  same window in front counting as elsewhere, and its tab held in front
  for a second clears the dot - reading it in VS Code is reading it. A
  tab the overlay cannot name (an untitled tab, or two tabs of one
  title) goes by the program, as a terminal's chat does: a chat whose
  window was in front as it finished gets none - any window of its VS
  Code counts, or for a terminal's `claude` any tab of the terminal that
  draws it. A console
  Windows handed off to Windows Terminal (its default-terminal setting)
  cannot be matched, so that chat gets the dot even with its tab in front.
  The chip clears the dot once its open sent the window its request -
  `ended 0`, `25`, `40` or `41` in `overlay.log` - or opened the chat
  itself (`22`, below); a chat turned away (one
  at work, `10`, a terminal's, or one someone's own `claude -p` is running
  in, `15`), a queued run's live view opened instead (`16` - it does not
  show the turn you missed), a chat Claude Code never lists (`21` - every
  one **+ New chat** made: its window offers it in a terminal instead of a
  tab, and the tray says so; `26`, `42` or `43` when that window was not
  brought forward either; `23` when no window took it and the console
  the overlay started for it failed), an open that failed before the request, or
  one with no answer in 60 seconds leaves it. A new turn, or its session ending, clears it too. The
  overlay keeps it in memory only, so a restart clears every dot. A
  Mark unread on the tab in front holds until you leave it and come back.
- **Chats the limit cut off,** in red, just under those waiting on you,
  their cards saying `cut off - resets 13:00`, or `529 - waits for Claude`. The tile's clock
  counts down to the reset (`-1h30`), and once that is past - or with none
  to wait for, as for a 529 - up from when it was cut off. One no window has
  open gets a row of its own: from the transcripts of the last week while
  its reset is ahead or under 12 hours ago, or while the cut-off is under
  12 hours old. A continue you queued for it takes the row's place. The
  console's Continue, or `chatq <title> -Continue`, queues one. With
  [auto-continue](#auto-continue) on, its card says what it does with the
  chat, in few words - `#12 auto 13:01` (a continue queued, and when it
  goes: that continue stays on the red row), `resets 13:00 · never`,
  `· terminal`, `· skipped` (its continue taken back, or left at the
  ask), `· failed`, `· stopped`, `· by hand` (too old, or a reset days
  out) - under its name, and the same in full in the chip's tooltip; in the
  console and `chatoverlay -Print` on its row. Every tile is as wide, whatever its mark or
  clock.
- **Warnings in a strip above the panel, their words on a card.** On
  Windows the panel itself is a line of words only for `+N more`,
  `Recent` and `no chats open`: every notice is a line of its own in a
  strip over the panel's top edge - a glyph in its colour, a warning
  triangle for a warning, a ring with a cross for an error, a ring with
  `i` for what is only said, an open padlock while the WPF panel is
  unlocked (the native panel has no lock), then the first line of its
  words, cut with an ellipsis where the panel's width runs out. The strip
  has no box and no ground, and it is not the panel's: a notice coming or
  going never changes the panel's height, and the panel's right area is
  not left blank. A thin rim from the other end of the scale round
  each glyph and word keeps a line readable over a light window or a
  busy wallpaper. Rest the pointer on a line and its card comes up
  beside it, as a chat's does, with a word in its colour - **MEMORY**,
  **LEAK**, **WATCHER**, **NEXT**, **ERROR**, **CONTINUE?**, **RELOAD?**,
  **OPENING**, **UNLOCKED** (WPF) - and the words in full, kept up as
  they change. The strip's order is the notes, the limit's ask, each
  reload's ask, then what the chip said (and the WPF panel's unlocked
  hint). It stands above the panel, a few units clear of its edge, and
  under it where the screen's top is too near; it is there in Panel view,
  folded or not, and Character view has its own notes. `chatoverlay
  -Print` and the macOS panel keep their lines of words.
- <a id="a-service-incident-badge"></a>**A service-incident badge.** On
  Windows the overlay host asks status.claude.com about every 2 minutes
  (status.openai.com too while Codex's home folder exists) and, when
  Claude Code or Claude API (Codex: CLI or Codex API) is not operational,
  adds a note: a strip line with the word **STATUS** on its card -
  `Claude Code: partial outage - <title>`, then the incident's title,
  its state and `since HH:mm`, its link, and which page was read when.
  The component's own status decides: an open incident on a component
  that reads operational shows nothing, and a component in trouble with
  no incident shows the badge with no title and the page as its link.
  A major outage is red, a partial outage or degraded performance amber,
  maintenance dim; it is never filed as ERROR and never raises the red
  `!` box. It goes with the first good read where all is operational,
  10 minutes after the last reading (a failed read, the network down,
  never makes a badge and never clears one early), or when the setting is
  off. There is no click to open the link (the card shows it) and no
  alert, balloon or push. A failed read backs off 2, 4, 8, then 15
  minutes; a restart of the host takes the fresh readings back. The
  console has no badge yet and macOS none (FUTURE_WORK.md, DEFERRED.md
  "The service badge without the Rust host"). `chatoverlay -ServiceStatus
  on|off` ([Get-ChatqServiceStatus](src/alerts.ps1), `chatqlist`,
  `chatdoctor`); the after-a-529 status check of the watcher is
  unchanged.
- **The ask, once the limit is over:** a line in the strip above the
  panel, in the cut-off red, its card saying `limit over at 13:00 · 3 chats
  it cut off can continue` and naming the chats, and those left to a
  terminal. Rest on it for its chip - **continue 3** or **leave them** -
  which comes and arms as the open chip does, its words just outside the
  panel, the card past them. Which chats, and what an
  answer writes: [When the limit is over](#when-the-limit-is-over).
- **The queue.** A queued prompt rides on its chat's row (`#3 sends 13:01` on its card), or
  has a purple row of its own when that chat is not open, its tile's border
  dashed and its clock counting down to when it sends (`-0h12`) - dashes
  (`--:--`) when its words name no time, as `after #2` or `waits for a
  background command` do, and once the time is past; blue while it runs,
  the clock counting how long.
  One the watcher holds back says why where its send time would be:
  `waits for a background command (since 14:02)`, `waits for you to
  leave its tab` or `waits for its chat's turn to end`
  ([the handover](#a-queued-run-takes-the-tabs-place)).
  Prompts queued with no watcher running are called out. One parked on input
  turns its row amber - until you go on in that chat yourself, which answers
  it ([Needs input](#when-it-sends)).
- **Recent,** under all of those, faint: the newest Claude chats not open,
  one line each - a dot and how long ago, the project and title on its
  card - five by default, and
  more as [the panel is stretched](#the-overlay) past its open chats. Each
  opens as a tab from its chip, as an open row does. A side transcript, an
  empty one, the empty session Claude Code's `/clear` starts (the chat from
  before the clear stays; the new session is listed once it has a real
  prompt), and a chat whose folder is gone are never listed - a folder
  is looked for again every 3 minutes, and one on a network share or a
  mapped drive is never looked for, so it is listed - and lines the screen
  cannot hold are left off. The list is built again at most once
  a minute, and at once when a chat closes or the settings box's
  **Recent** changes. `chatoverlay -Print` lists them
  too, under the rows, and puts `>_` before a terminal's chat and `|>`
  before one a queued prompt runs in.

**It starts by itself** on Windows: with every new shell, as the watcher
comes back after a reboot, and when a VS Code window starts - the extension
starts it as the window opens, or on a first install the moment it has
copied the scripts, without waiting on its setup's profile question. One
already running is left alone. A shell started to run a command -
`powershell -Command`, `-File` or `-EncodedCommand` with no `-NoExit`, as
some programs run one at sign-in - is not a new shell here: it starts
nothing.
`chatoverlay -AutoStart off` keeps it to when you start it, and so does
**Chat Manager: Overlay: start by itself...** in VS Code's command palette
(On, VS Code only or Off; Off also closes a running overlay), with no
terminal needed. `chatoverlay -AutoStart vscode` (**VS Code only**) starts
it with every VS Code window and never with a shell. All of them set
`overlay.autoStart` in `data/config.json`. On macOS it starts that way
only after `chatoverlay -AutoStart on` or `vscode`.

**A close by hand holds until you next sign in,** on Windows. The menu's
**Exit** (the native panel's × only without a tray icon, the WPF panel's
always), the tray's **Quit** and `chatoverlay -Stop` keep it closed: a new shell
or VS Code window leaves it so, where it used to start it again a moment
later. The panel goes at once, and the tray says `Closed until you next
sign in. Type chatoverlay to bring it back sooner.` 4 seconds before the
icon goes too. In those 4 seconds `chatoverlay`, the hotkey, a click on
the tray icon or the console takes the close back and the panel stays;
an update's restart meanwhile only ends it, the close kept. After it,
`chatoverlay`, `chatconsole` or `chatoverlay -AutoStart on` - or
**Overlay: start by itself...** set to On - lifts it; the next sign-in
does by itself, and so does `chatuninstall`, so a reinstall starts it
again. The close is kept in `data/overlay-state.json` against when this
sign-in began (the start of Windows' `sihost.exe`), so a restart of the
PC, or signing out and in, is a new sign-in. Where that cannot be read,
and on macOS, nothing is kept and the close is the old one: until the
next shell. An update's restart, and the one below, are not a close.

**It keeps up with its code.** The overlay notes the script and every part
in `src/` as it starts - each one's write time and size - and looks again
once a minute. A `git pull` in a checkout, or files copied in by hand,
which no `chatinstall` or extension update restarts it for, start it again
on the new code once the files have stood still 5 seconds - as
`chatinstall` restarts it, hidden or collapsed as it was. Not while the
console shows, the settings box is open, a slider or a drag has not come
to rest, an open is under way, or a full screen holds it off: it waits for
those to end.

**A hide lasts until the overlay starts again.** The tray's Hide and the
hotkey keep the panel away while the overlay runs. A fresh start - a
sign-in, `chatoverlay`, a restart of the PC - always shows it, whatever
was hidden before. An update's restart, which is no start of yours, keeps
the hide: the overlay that restarts leaves a `handoff` time in
`data/overlay-state.json`, and the next one keeps the hide only if that is
under 2 minutes old.

**It steps aside for a full screen** on Windows: while a full screen app,
a game or a presentation has the screen - what Windows holds its own
notifications back for - the panel hides, and comes back once it ends.
Nothing is saved, and the tray's **Show**, the hotkey or `chatoverlay`
bring it back during it, until the next one.

**It says when memory runs short,** on Windows. A VS Code window that
runs out of memory dies, and takes every chat it ran with it
([When a reload cut chats off](#when-a-reload-cut-chats-off)). So once
95% of what Windows can hand out - memory and page file together, its
commit limit - is in use, the strip's first line, an amber warning
triangle, says so on its card, naming the programs that hold the most:
`memory low: 96% used, 3.5 GB left - most: Code 9.8 GB, claude 3.1 GB`.
The tray says it once in a balloon, and not again within 15 minutes;
`overlay.log` gets a line as it goes low and as it comes back. It stays
low until 3 points under, so a figure on the line does not come and go,
and is looked at 10 seconds apart at most. `overlay.memoryWarn` sets the
percent; 0 turns it off.

**It says when a program keeps growing,** on Windows, memory low yet or
not: a level says nothing of a program taking half a GB a minute until
it is too late to close it. Once a minute it reads each process's
memory, and a process grown 2 GB or more since its figure 10 minutes
back is said - `WINWORD grew 6.1 GB in 10 min, now 15.8 GB (pid 33188) -
it may be leaking` - in `overlay.log`, in a tray balloon, and in an
amber line in the strip while it keeps growing. Each program once in 30 minutes. A
process each, not a program's sum, so more VS Code windows, chats or
compilers are not a leak; one not running 10 minutes back is not
counted. `overlay.leakGB` sets the amount; 0 turns it off.

**It starts again when it holds too much.** The overlay's own memory
climbs slowly over a day or two. After the heap compaction it runs every
5 minutes, at 300 MB or more, 50 MB over the least it held from 30
minutes in and an hour up, it restarts as it does for an update, once
nothing is under way, and `overlay.log` says why. That is the
PowerShell host's figure, macOS's; the Rust host, Windows's, holds far
less, so its own limit is 100 MB unless `overlay.restartMB` is set, with
the same 50 MB and the hour. Something under way holds the restart for
10 minutes at most, in both. That forgets the unread
dots, a reset ask's phone alert still waiting for you to be away, and
when the tray last spoke of memory. `overlay.restartMB` sets the figure;
0 turns it off.

**It pages your phone when it, or the drive, is dying,** on Windows. A
full drive stops everything that writes: the overlay cannot save its
snapshot, and the phone alerts that go through a file and PowerShell fail
with it, just when you need to know. A dying page uses neither. The host
reads your ntfy topic or JOIN key and device from `config.json` (reading
works on a full drive), and sends straight through `curl.exe`, 5 seconds
at most per try; the overlay's own passes never wait for it, and a page
that failed is tried again, up to 5 times a minute apart. It pages when:

- the drive the `data/` folder is on has under 5 GB free (a heads-up),
  and again under 1 GB (urgent); looked at every 10 seconds, and let go
  once it is 1 GB over the limit it passed;
- the overlay cannot save its snapshot: at once when the drive is full,
  otherwise on the third pass in a row that fails;
- the overlay host gives up (3 unasked ends in 10 minutes), stops
  because its panel will not stay up, or ends after 5 passes in a row
  that panicked; its watchdog ends it after 60 seconds with no pass; or
  it panics (the first time in a run);
- the panel hung for a minute: the host asks Windows whether one of the
  panel's windows still answers (no file read, so a full drive does not
  blind it), ends one that has not for 60 seconds, pages, and starts it
  again; that counts as an exit towards the 3 in 10 minutes after which
  the host stops. A panel with no window at all (hung before it made its
  first, or after its last went) is not caught;
- chatqd panics, its native watcher fails 3 times and is given up on
  (the PowerShell watcher carries on), or it will not start.

A stop, a close, a restart for an update and the memory restart page
nothing. A dying page ignores quiet hours, being at the PC, `liveAlerts`
and the events list, which gate news; it needs only a ntfy topic or a
JOIN key with a device. It goes at the top priority, the first disk
warning one step below. One page of each kind in 30 minutes, kept in
memory (a host that starts again may page again, bounded by its 3 starts
in 10 minutes; the give-up page is marked in `host-starts.json` once sent,
so the shells that try to start a given-up host page no more). `overlay.log` (chatqd's: `chatqd.log`)
says `pager: ready (ntfy, join)` or `pager: no ntfy topic or Join key set
- a dying page cannot go out` as the channels change, and each page's
kind and result, never the topic, key, token or the page's text. The
overlay follows `config.json` as it changes; chatqd reads its channel
once, when it starts. `overlay.diskWarnGB` and `overlay.diskUrgentGB` set the two limits; 0
turns one off. Not covered: a process killed outright, or a power cut,
leaves nothing to page from (FUTURE_WORK.md, "Dying
pages: what they do not catch").

**It stays out of the way.** As a panel it never takes focus; only while it
is the console (below) does it take the keyboard. The WPF panel lets clicks
go through it, all but its top strip, until it is unlocked (below); the
native panel takes every click on it, so what is under it is reached by
moving it, or hiding it. Along the top strip runs a bar, always there
while the panel is, with the buttons at its right end. Hold the bar
anywhere off its buttons
and drag to move the panel - the pointer shows the four-way arrow there,
and the plain one over a button, and a press on a button never drags. The
bar is drawn all but clear, so nothing hides the rows' look, and the
panel's opacity fades its buttons with the panel.

**Resize it by its top or bottom edge**: rest the pointer on the panel -
or on the bar, or just outside its edge - for a moment and the edges come;
a pointer just passing over on its way to the window underneath brings up
none. The width is fixed - as wide as a tile - so the sides and corners
size nothing. The pointer turns to the up-and-down arrows, and a line in
the accent colour marks the side it sizes. Outward, the edge first brings in the
open chats not drawn yet - past the row count, or cut by the screen's
foot - a row for each row's height of travel; once every open chat shows,
it adds Recent chats, newest first, a line for each line's height, up to
20, whatever Recent was set to, Off included. Past what there is, the
panel grows no further: it is never taller than what it has to show. Back
in takes Recent lines off first, then rows, down to one row; Recent can
go to none. The side across from the one you drag stays where it is: the
top edge grows the panel upward over its bottom, and by the screen's foot
brings back the rows, then the Recent lines, the foot had cut. Dragged
outward, it never ends with fewer rows, or Recent lines, than were set,
even with fewer chats open; with no chat open, dragging in takes Recent
lines away and leaves the row count as it was. Collapsed, there are no
edges. As you let go, the row count
(`maxRows`) and the Recent count (`recent`) are kept in `config.json`,
each only if it changed, and the panel's place in `overlay-state.json`.
`recent` is one setting: the console's Recent list, `chatoverlay -Print`
and the phone board show that many too. The edges reach 4 units out from
the panel and 3 in; while they are up, a click there lands on them, not on
the window underneath.

The bar's left end has a **grip**, six dots, and its tooltip reads `Grab to
drag`. The buttons, left to right, ending in the console's and × as on any
window's caption (the WPF panel, still shipped, also has a minimize button
and a × that closes):
- **collapse** (a chevron): folds the panel to one line - how many chats wait,
  work or sit idle, wrapped to the panel's width - with the usage gauges
  and the gauges under it, and back;
- **refresh** (a circular arrow): asks Claude, Codex and Copilot for usage
  now. It turns while it asks, and Claude's gauge's card - the gauge drawn
  while a Claude chat is open - reads `asking...`, then `checked 22:22:01`
  - or why it did not ask. The native panel has no such button: a click on a
  gauge asks (Character view, below). Codex is
  asked through `codex app-server`, a wait after a failure lifted; with
  `-CodexUsage off`, or no answer yet, its figure is what Codex wrote on
  its last run (`last run Mar 13`), and moves only when Codex runs;
- **settings** (two sliders): a box of five rows - **Opacity** and
  **Rows** (1-30) on sliders; the theme as Dark, Light or System (System
  follows Windows' own light or dark mode); **Recent**, off, 5 or 10 - a
  count a stretch set to anything else lights none of them; and **Cut
  off**, Continue, Ask or Leave - whether the chats the limit cut off are
  [continued by themselves](#auto-continue), [asked
  about](#when-the-limit-is-over) once it is over, or only marked
  (`autoContinue`). A slider applies as it moves, and `config.json` gets
  it a moment after it rests. Opened, the sliders show what the panel has
  now, whatever changed it. The box opens above the panel, its right end at
  the bar's, where the screen has room for it there, else under the bar,
  over the rows; it keeps that side while it is open, and shuts once the
  pointer has been off both the panel and the box for 0.7 s. On a screen
  too short for it either way, it goes to the side with more room and the
  rest runs off the screen;
- **the console** (a square with a line across its top, like a tab's icon;
  its tooltip starts `Open the console`): turns the panel into [the console](#the-console), in its place; Esc
  brings the panel back;
- **×**: minimizes the panel to the tray, and says once, in a balloon,
  how to bring it back - click the tray icon, or the hotkey. It no longer
  closes the overlay: **Exit**, in the tray icon's menu (the panel's own
  menus too), does, until you next sign in, and `chatoverlay` starts it
  again sooner (see [a close by hand](#the-overlay) above). With no tray
  icon (`CHATQ_NOTRAY`, or Windows gave it none) the panel could not be
  brought back from the tray, so × closes the overlay as it used to.

The rest of the panel never takes a click - until it turns into the
console. The bar, and the edges, are small windows of their own: the bar
shows and hides with the panel - to the tray and back, out of a full
screen's way and back, gone while the panel is the console - and the edges
go when the pointer leaves.

**Open a chat from its row.** On a Claude row the tile is the **open**,
and on a Recent line its dot and age, but the panel lets clicks through,
so they take none themselves. Move onto the row and rest the pointer
there for a moment - 400 ms, or what `chatoverlay -ChipDelay` set - and the
chip comes up over it, in a window of its own like the buttons, taking
no focus, in neither Alt+Tab nor the taskbar: a ring lights round the
tile in the accent's colour, its tooltip saying what a click does - open
the chat, or **watch** its run while a queued prompt runs in it - and
**delete**, the small bin always drawn at the tile's right end - faint
where it can't delete - lit under the pointer (the PowerShell panel's; the
Rust host's tile has no bin, it is swiped away: see Delete a chat from its row). Press a tile and move it a few pixels up or down to drag the panel, as
from the bar; let go without moving and it opens. A pointer sweeping
across brings up nothing, and it shows once per visit to a row. The ring
comes up on the very tile the pointer rested on, so the first click
opens, however soon. An answer word of the strip's lines (the ask's
**continue 3** and **leave them**, a reload's **reload** and **later**)
that comes up under the pointer does not count a click in its first
300 ms - it was on its way to what is under the panel before the word
could be seen - and **click again** shows in the word's place; one after
that counts, as does any once the pointer has been off it. (A cut-off
chat's answers are not chip words: they are replies in its card, below,
and need no wait - one lights under the pointer before it can be
clicked.) From the click on, till the open ends, the row's mark (a
Recent line's dot) is a turning wheel in Panel view, hovered or not, and a
line in the strip above the panel says on its card - and
the chat's own card says too -
`opening '<title>'`, then `now tracking '<title>'` for 5 s (its window
left behind others too: that is no warning), or
why not, in amber, for 20 s - held, a terminal's, no `code`, a crash of the
open's own PowerShell (its exit code), no answer in 60 s. Under every
row, no row moves as it comes and goes - a second click lands where the
first did; at the screen's foot its coming takes a Recent line, or the
last row, as any row past the room would. The tray says
the same for all but a plain open. The open runs inside the overlay, so
the chat's window is usually in front within a second, and the wheel
stops once it is (the console's Open runs the same way). `CHATQ_OPEN=ps`, set
before the overlay starts, runs it in a hidden PowerShell instead, as
before 1.3.21 (much slower). Clicked, it:
- asks the window that has the chat to open it in an editor tab of its
  own, or to bring forward the tab that already shows it
  ([the extension](#chats-open-in-vs-code-and-the-extension) does it). It
  ends no process. A new tab loads the chat from disk; a tab there already
  comes forward as it is, on the process it has. So a queued run that
  ended while that process lived is not in it yet: click the run's
  **Show it**, or close the tab and open the chat again;
- leaves a chat in the side bar where it is when it is working: nothing
  reaches the side bar's chat, and a tab would start a second process on
  it mid-answer. The window says so; click open again once it finishes. A
  working chat is opened only when exactly one Claude tab here carries its
  label and no other chat of its folder would, since a tab carries no
  session id: one of no title, one whose label another tab shares, and
  one whose title another chat of the folder has - or whose first 24
  characters it has, open or not - are left the same way until one of the
  two is renamed. On a Mac, where the window holding a chat cannot be
  told, so is any working chat with no tab of its own here. A chat idle in
  the side bar does get a tab, a second view with a second process, and
  the window says so and asks you to close the side bar's copy;
- unlocks the editor group holding the chat's tab, when it is the active
  group and holds Claude tabs alone. Claude Code locks the group it makes
  for its tabs (`claudeCode.lockEditorGroups`, on by default), and the next
  file you open would go to another group. A group holding other editors is
  left as it is, and so is every group when `claudeCode.lockEditorGroups`
  is set to `true` in any settings scope - that lock is your choice. Claude
  Code's own **Open in New Tab** still locks the group it starts;
  `"claudeCode.lockEditorGroups": false` in VS Code's settings stops that;
- asks at startup, while `claudeCode.preferredLocation` is unset in every
  settings scope, to set it to `panel` in your user settings, so Claude
  Code's own opens land in tabs too and no chat is held in the side bar.
  **Not now** asks again next start, **Don't ask again** stops it; a value
  you set yourself, `sidebar` too, is left alone;
- brings that window forward with `code -n <folder>`: VS Code raises its own
  window on that folder, or opens one, which shows the chat as it starts.
  `-n` keeps it from reusing an unrelated window. `code` is the one beside
  the VS Code that is running, else the one on PATH, else where VS Code's
  installers put it; `CHATQ_CODE` overrides all three. Nothing moves the
  pointer, types or activates a window;
- on a chat a queued prompt is running in, is **watch** - an eye in the
  console, the ring's tooltip on the panel - and opens the
  run's [live view](#a-queued-run-takes-the-tabs-place) instead - in the
  window its run took the tab of, else the one on its folder - and brings
  that window forward the same way. A tab would load the chat part way
  through the run, a second writer beside it. The tray says `its live
  view opens in VS Code`.

**On a cut-off row** the chip is the ring alone, and the card has the
answers, as two replies at its foot, whatever [auto-continue](#auto-continue)
is set to: **Don't continue** while a continue it queued waits - it
removes that continue, and this cut-off is not queued again - else
**Continue from where you left off.**, which queues one you asked for.
With auto-continue off or asking, its card keeps the plain `cut off -
resets 13:00` words, and the continue is still there. A chat a terminal's
`claude` holds gets no continue, in any mode: Claude Code's own wait
continues it there, and a continue queued too would be a second writer.
Nothing stands outside the panel for a cut-off row, so the card sits
beside the panel with only its usual gap. A reply is clicked when it goes
down and up on the same bubble - and so are the banner's two answers, still
chip words just outside the panel - and neither takes a chat's unread dot
away. The tray says what was done.

**What a chat is doing, from its row.** On Windows, as the chip comes up
on a row, a card comes up just beside the panel: level with the row, on
the panel's right where it fits there, else on its left, and on the
screen. A usage gauge's
card hangs under the gauge instead, or sits over it where the screen's
foot leaves no room. It goes as the chip
does, 500 ms after the pointer leaves the row and the card (back on either
within that, it stays). A queued prompt's own row
gets one too, and so does a line of the strip above the panel; none comes while the settings box
is open, the panel is being dragged, or the console is up, and folded to
one line only a gauge's or a strip line's does. Like the chip it takes no focus and is in neither Alt+Tab
nor the taskbar. It is read, and a click on it opens the chat - but for a
run of calls' chip and a reply, which do their own. It has the panel's look and opacity, and is shaped as a speech
bubble with its tail at the row's middle. It says:
- whose it is, the row being its tile alone: the chat's project, bold in
  the project colour, on a line of its own, and under it its title, two
  lines at most; under them, dim,
  what the row's words say that the line below does not - a queued
  prompt's place, say - then a rule;
- **TASKS**, how far its todo list has got - `1 of 3 · Writing the
  card` - while items are left;
- then the chat as it went, oldest first, in the phone's message
  bubbles in both views: Claude's at the left, yours at the right, each
  with its time beside it, small and faint: `14:05`, `Tue 14:05` within
  the week, `Oct 3` before. Your prompts are three lines at most,
  Claude's words five. Between them, in the order they happened, every
  tool call the card read (up to 40, the newest) in a small bubble of
  its own at the left, the tool and what the call said it was for (its
  `description`), else a file's name, else what it works on:
  `Bash  Show the changed files`. Two calls or more in a row are one chip,
  folded: `▸ 6 calls · Bash ×4 · Edit ×2 · Read`; click it to open the run
  out (`▾ 6 calls`, then a bubble each) and again to fold it. The click
  does not open the chat, and the runs fold again with the card;
- at the foot, the newest of it, what the chat does now, under a word
  in its state's colour: **NOW** and the tool call at work - a file by
  its path from the chat's folder - after a mark, with a clock for how
  long that call has run, or between calls the row's words; **WAITS**
  and what it waits on - `Allow Bash` and the command, `Asks` and the
  question, `Plan to approve` and the plan's first line - else the row's
  words; **RUNNING** for a queued prompt's run; **FINISHED**, or
  **STOPPED** where you stopped it, and when; **CUT OFF** and the
  reset; **QUEUED** and when it sends, these last in one small faint
  line;
- under all of it, pinned at the card's foot and never scrolling with
  the talk, a cut-off chat's answers as replies not sent yet: sent
  bubbles at the right, one over the next, each as wide as its words.
  **Continue from where you left off.** - what a continue queues - when
  the chat can be continued; while one is queued, that bubble with a tick
  and `queued` and its send time beside it (`queued · 10:31`; no time
  while it waits on the queue or on Claude being back), and **Don't
  continue** under it. At rest they
  are dressed as Claude's bubbles; the one under the pointer lights, as
  a sent bubble with a stronger fill, and both words light the same: the
  colour says what is chosen, not what the words do. A queued one never
  lights and takes no click. A click does what the chip's word did, and
  the card stays: the bubble clicked shows as sent with `sending…` beside
  it, and none other takes a click, until the chat's state moves on and
  the replies are drawn again. A chat with nothing to answer adds
  nothing: the card is that much shorter.
  Your prompt is what you typed: what VS Code sends with it - the file
  open in the editor, the lines selected - is left out, and so is a
  pasted picture; a picture alone shows no prompt, never an older one. A
  queued prompt's card shows what it will send.

What looks like a secret in a call's words, a question or a plan shows
as `***`, as on [the phone's permission
page](#approve-a-tool-call-from-the-phone) - and so does the word after
`token`, `password`, `session` and the like, even in a question. Your
prompt and Claude's words are as written. The card reads the end of the chat's
transcript as it comes up - the last 256 KB, or more while one line is
longer, up to 4 MB - and again on the panel's 2 s pass only while it
shows and the transcript grew. A Codex job's card has its prompt alone:
its rollout is not read. macOS has no card.

**Delete a chat from its row.** In the Rust host's Panel view, swipe it
away: press a tile or a Recent line anywhere and drag it sideways, either
way. The row slides
within its place with the pointer, and the space it uncovers shows two
blocks side by side from the first move: a grey one with three dots beside
the row, uncovered first, and a red one outermost with a black bin, as Gmail
shows a swipe to delete. Past 45% of the panel's width both are whole; let go
there and the row stays open on the two blocks. Click the red one and the
chat is deleted for good, as `chatrm` does, with no second ask - the
click is the decision - and the row slides out and the rows below close up
(with Windows' animations off it just goes). Anything else shuts the open
row and springs it back, nothing deleted: a press elsewhere on the panel,
Esc, or a swipe on another row. Let go short of the red and it springs
back at once. A chat at work, waiting on you, open in a terminal, or with a
queued prompt running swipes open too, but its bin is faint (locked),
dragged or open: a click on it deletes nothing and says IN USE at the
panel's foot for 5 seconds. Moving mostly up or
down still drags the panel, and a press that does not move still opens
the chat. The tile has no bin, so the panel is narrower by it.

**Start a new chat.** The Rust host's Panel view groups the chats by
folder, in Character view's order, under a faint divider naming the
folder, even when there is only one. A folder whose VS Code window has no
chats shows as a divider alone; with no room left, such a divider is left
out. Chats with no folder group under their project's name, or `OTHER`
with none; such a group cannot start a chat (its **+** is locked, and
Character view shows it no `(new chat)` row). Press a divider and drag it
up or down: a slot opens under it with a **+**, as a swipe opens a row's
menu. Let go past one row's height and it stays open, short of that it
springs back. Click **+** and an empty Claude Code tab opens in that
folder's VS Code window, where you type the prompt. Esc or a press
elsewhere closes the slot. In Character view, rest the pointer on a
project's title, or on a thin zone just under its last chat, and a faint
`(new chat)` row shows there; its card has one key, **NEW CHAT**, and a
click on the card opens the tab. While it opens, the row's box turns
into the open wheel. The row shows only where it fits. `code -n <folder>` brings the window forward, or
opens one. **Only a window on exactly that folder takes it:** a window on
a parent folder, or with several folders, does not, so a second window
opens on the folder itself, as when opening a chat. If no window takes
it in 30 seconds, the balloon says so (`24` in `overlay.log`, `no-taker`
in `watcher.log`; a window started later then opens nothing). With
VS Code's `code` command missing or failing it says so after about 3
seconds (`40`, `41`), and a folder gone from disk gives `50`. `27` is a
window that took it but reported no tab within 12 seconds (its Show log
says why). Esc is read whichever window has focus. One open runs at a
time. A chat started this way is an
ordinary Claude Code chat, listed and opened in tabs like any other. The
console's and the phone's **+ New chat** still queue a `claude -p` job.

The PowerShell panel and the console keep **delete**, the bin: beside
the panel for a tile, at the row's right end in the console - `chatrm`
without the typing. The first
click only asks: the bin turns red and **sure?** shows beside it for 4
seconds, and a second click on it deletes the chat and what it leaves
behind, as `chatrm` does. The second half of a double-click is no answer.
In the console the bin stays where it was clicked: **sure?** shows on its
side away from the row's edge, and **Delete** on the chat the keys stand
on does what a click on its bin does, twice to delete (a held key is one
press). On a chat at work, waiting on you, open in a terminal, or with a queued
prompt running in it, the bin is faint and takes no click - it stays in
its place, so it never moves. It is asked
again as the click lands: a chat that started working since, or that a
queued prompt holds, is kept (`chatrm -DropJobs` drops the prompt first). The
line at the panel's foot says what was done - `Deleted "<title>".` for 5 s, or why
it was kept, in amber for 20 s - and so does the tray. A VS Code tab
of the chat closes, and the window offers a reload, since its chat list is
cached, as after `chatrm` ([A deleted chat's tab](#a-deleted-chats-tab));
there is no undo - `chatarchive` is the way to put a chat away and keep
it.

**The row's menu.** Click the grey block's dots and a menu opens under
it, the row staying open: **Mark read** or **Mark unread** (the unread
dot, for a chat a Claude process holds that is not at work), **Snooze**
(1 hour, 4 hours, or until tomorrow, 08:00), **Open**, and **Archive**
(`chatarchive` for a Claude chat not in use; a chat open in a VS Code
window has its tab closed, as a delete does). What the row cannot take is
greyed, and its tip says why. Snooze and Archive slide the row out over
grey; Esc, a press outside or the dots again shut the menu and spring the
row back.

**Snooze.** A snoozed chat is off the panel's rows, the counts, the tray,
the HUD and the phone's board, and Recent fills its place, until it wakes:
when its time is up, when it starts waiting on you, or when it goes from
busy or waiting to idle. The list is `data/overlay-snooze.json`, so a
restart keeps it. Alerts and pushes for the chat still go out. The tray
menu's **Snoozed (n)** submenu lists them with when each wakes; a pick
brings that chat back now.

The tray says when it could not: someone's own `claude -p` running in that
chat, no job of chatq's (open it once it finishes), a chat open in a terminal, working or not (never
opened in VS Code as well, or there would be two writers), a window that
also has other folders open (shown there, but not brought forward -
`code -n` would open a second one; which windows are on exactly one
folder is read from their titles, a profile's name after the folder's
allowed for), a chat not started yet, or no `code` command. For a chat
Claude Code never lists - every one **+ New chat** made - it says the
window offers it in a terminal instead of a tab, and the unread dot stays;
if that window was not brought forward either - other folders open, no
`code` command, or `code` failing - it says that too, as a warning.
Clicking that chat again while its window's offer waits opens the
terminal at once, from the chip, Watch, the picker or Show it. When no
VS Code window takes the open within about 10 s (3 s with no `code`),
the overlay opens the chat itself with `claude --resume` in a console
window in its folder, and says so (Windows only).
What you pick in the native menu's Settings is kept in `config.json`, like a setting made with
`chatoverlay`; a collapsed panel stays collapsed across restarts.

In the WPF panel **Ctrl+Alt+Shift+O** or the tray icon's menu unlocks the whole panel to drag,
not just its bar and its tiles: it gets a red edge (blue in the light look) and an open padlock marker at its foot, whose card says how to lock it, and it locks itself again two
minutes after the pointer leaves. The native panel has no lock: it takes
the mouse always, a press on a tile or a Recent line opens it or swipes it
away, a press on its frame, bar or empty space drags it, and in Character
view the character is always draggable; **Ctrl+Alt+Shift+O**
hides and shows it. The tray icon is the skin's face - the
default skin's shard (a leaning red data shard with a cyan core, on a base plate; the extension's icon too), or the
pack picked in the native panel's Maintenance > Skin menu: its `stills/tray.png`, else its tray still
(`skin` in `data/overlay-state.json`) - with a dot at its bottom right in the
colour of the most urgent chat, ringed in cyan in the dark look; its tooltip, starting `Mk.5:`, counts
the chats - those the overlay asks about as `2 can
continue`, apart from the rest `cut off` - and gives Claude's 5 h
percent, with its reset when that is the window you wait on
(`5h 43%, resets 13:00`).
Left-click it to
hide or show the panel; right-click it for its menu.

The panel has one menu for both views. It opens from the tray icon,
from a right click on the panel, its bar or the character, and from the
gear in either view; the panel has no settings box. The overlay
draws the menu itself, in the panel's look: dark in Character view, and
the theme's in Panel view. Items show their tips, **Settings** and
**Maintenance** open submenus on hover, and a click on a head opens it too.
Up, Down, Left, Right, Enter and Esc work it; a click elsewhere, Esc,
losing focus, or the panel hiding closes it. The panel and the
character go on moving while it is open. From the top:
- the ask's two items, while there is one;
- **Open console** and **Phone alerts...**;
- the two views, the one on show dotted, with the chord
  **Ctrl+Alt+Shift+D** beside them (the chord switches between them from
  anywhere);
- **Settings**: Theme, Recent chats, Cut-off chats and **Crashed chats** (Continue or Ask), and the
  panel's opacity (100 to 50 %) and rows (3 to 20) in steps, and
  **Animations** (On, the default; Off; or As Windows, which follows
  Windows' own Animation effects): the panel and your chats, where the
  Skin menu (in Maintenance) is the character's;
- **Maintenance**, directly below Settings, which holds **Export
  setup...** and **Import setup...**, and, apart from them, **Skin** and
  **Demo mode** (more is to come into it; the panel-only build has the
  first two alone):
  - **Export setup...** and **Import setup...** open the Maintenance window
    (below);
  - **Skin**: the packs, then the skin's own choices - **Show lines in
    Panel view and folded** (off by default), which shows your skin's
    line in a card beside the panel instead of only a line in the strip above it, **Character
    size** (50, 100, 150 or 200 %, default 150), which scales the
    character, its tags and the bar over it, and **HUD size** (the same
    four), which scales Character view's speech box, card, gauges and
    quests - then Refresh, Import pack... and Export pack;
  - **Demo mode**, in a checkout only. A console of its own lists
    triggers, a key each, on this overlay as it is, with your real
    settings and skin (`tools/overlay_scene.py --menu --live`); **P**
    there plays the promo scene (`design/skippy/demo/promo.json`), and Q
    or Ctrl+C ends it. From a console you can also make the
    character say anything and trigger what normally comes by itself - a
    gauge moving, usage running out, a chat finishing - without waiting
    for it: `py tools/overlay_scene.py --lines on --usage claude 5h 91`,
    then `--end`. Every key has a command too (`--trigger 3`, `--triggers`,
    `--pause`, `--resume`, `--restart`, `--stop`, `--pick yes`, `--status`),
    and `--drive LINE` sends a pointer line such as `hover demo:house` or
    `key key:delete`, so a script or an agent can run a whole take with no
    console and no mouse. The manual is [docs/overlay-demo.md](docs/overlay-demo.md);
- the version and the hotkey;
- **Exit**, last, after a separator: closes the overlay until you next
  sign in (the native panel's × now hides it to the tray instead).

Collapse, the console and × (which hides the panel to the tray) are the
bar's buttons, a click on a gauge refreshes the usage, and the tray's
click and the hotkey hide and show the panel. `chatoverlay -Reset` moves it back to the top right.

**Skin packs as .zip files (Windows).** **Maintenance > Skin > Import pack...** opens a
Windows window for a .zip, checks it, adds the pack to the `data\skins\`
folder of the tool folder and puts it on the character; a pack that cannot
be taken is refused in a box that says why, and where fixing the zip helps,
offers the page that describes the format
([docs/skin-pack.md](docs/skin-pack.md)). A pack with the id of one you
already have is replaced only if you say Yes, and the old one is kept in
`data\skins\.replaced\`; a folder you have been editing by hand (a `.git`,
drafts, videos, a README) is never replaced. **Maintenance > Skin > Export pack** saves a
pack you have as a .zip to share or keep, and **Default (as a new pack)...**
saves the built-in skin as a starter named after the file you give it, to
import and then edit. The VS Code extension has the same two as **Skin pack:
import a .zip...** and **Skin pack: export as a .zip...** in the command
palette (Windows only).

**Export and Import your setup (Windows).** **Maintenance > Export
setup...** opens the Maintenance window on its Export page. It lists what
goes in and what is left out and why, then asks where to save one `.zip`,
to carry to another PC. In it: your `~/.claude` items (`CLAUDE.md`,
`settings.json`, `ollama.md`, hooks, skills, output styles, scripts,
memory, plans, agents, commands, rules and `keybindings.json`), each
project's memory, VS Code's user `settings.json`, `keybindings.json` and
snippets, the list of VS Code extensions and of npm globals, Codex's
`config.toml`, Claude Code's plugins, marketplaces and user-scope MCP
servers as a list to reinstall, the tools you tick (installed with
winget) and Chat Manager's own settings. Tick **Include chat history** to
carry the chats too, so `/resume` finds them; the window then warns that
memory and chats are private and hold whatever passed through a chat's
tools. Chat Manager never uploads the zip. Logins (`.credentials.json`,
`~/.ssh`, Codex's `auth.json`), caches and per-PC state are never taken.

Secrets are never copied. A value under a secret-looking name (`KEY`,
`TOKEN`, `SECRET`, `PASSWORD`, `AUTH`, `CREDENTIAL`, `COOKIE`, `SESSION`)
in `settings.json`'s `env`, an MCP server's `env`, `headers` and
arguments, VS Code's `claudeCode.environmentVariables` and Codex's `env`
tables, and a token found anywhere in a JSON, JSONC or TOML file, is
replaced with `<removed by Chat Manager>`, and the plan names each one.
Any other file with a token in it (a script, `CLAUDE.md`, a memory file)
is left out and listed with the kind of match and its line, never the
match; **Include anyway** puts it back if you tick it. Chat Manager's
phone pairing (`join`, `reply`) and every protected value stay behind.
When the export is done the window shows the zip's SHA-256, and the
import's plan shows the same for the zip it reads, so you can compare the
two by eye.

The zip carries `chatq-overlay.exe`, an `Import.cmd` and a README, so a PC
with nothing installed can import it: unzip, then run `Import.cmd`, which
opens the window on its Import page with the folder chosen. Chat Manager's
exe is not signed, so with Windows' Smart App Control on, Windows refuses
it before it runs; `Import.cmd` asks the exe its version first and, when
it gets no answer, says so on the console, with how to turn Smart App
Control off (Windows Security > App & browser control > Smart App Control
settings; some Windows builds cannot turn it back on without a reset), or
to restore the file if an antivirus took it. The reason is in
DEFERRED.md "Signing chatq-overlay.exe".

**Maintenance > Import setup...** opens the Import page: **Choose
.zip...** or **Choose folder...** (an extracted export). Before anything
is written the page lists every file it would write, every value it would
set and every install it would run, with its command line; a zip that tries to write outside its own folder, or is damaged, is
refused whole. Import and Undo import refuse while VS Code or a `claude`
process runs. `maps to` fields move a project's memory when your repo
lives at another path on this PC (`OLD=NEW`; `Import.cmd` takes
`--map=OLD=NEW` too), and the old home path is rewritten in the files it
writes (VS Code's and Claude's settings, hook scripts and so on), each
listed. `MEMORY.md` indexes, and the plugin and marketplace keys of
Claude's `settings.json`, are merged, not replaced. What Import would
replace is first copied into one dated folder,
`data\backups\import-<time>\`, and **Undo import** puts it back. Afterwards a
list says what to do by hand: sign in again, set the stripped keys, install
anything it could not. An export from your own script,
`VSCode_init.py`, is read as well. **Import only a zip you made
yourself:** it carries hooks, scripts and settings that run as you.
`chatuninstall -All` refuses while `data\backups\import-*` exists, as it
does while the chat archive holds anything; `-Force` deletes them.

Import writes the Windows privacy and update values you ticked when they
do not stand yet (see **Check and Apply** below; a machine-wide one asks
Windows once, and some installers ask Windows themselves). The token saver
you chose is switched on after your choices are saved (see **The token saver**
below); if that step is refused, the choice stays saved and the line says so.
The VS Code extension has the same
as **Chat Manager: Maintenance**, **Chat Manager: Export setup** and **Chat
Manager: Import setup** in the command palette, and the console's header
has a **Maintenance** chip that opens the window.

**Chat history backup (Windows).** Claude Code deletes chats after
`cleanupPeriodDays` (30 unless you set it), and a wrong delete or a dead disk
takes the rest. **Maintenance > Back up chat history now** copies what
changed in your chats since the last pass into a folder, a mirror: Claude's
`projects` (each chat's transcript, its subagent and tool-result folders and
its memory), the archive `chatrm` keeps, Codex's `sessions` and
`archived_sessions`, and, if you tick *Include rewind snapshots
(file-history)*, Claude's `file-history`. Logins (`.credentials.json`,
`.claude.json`, `auth.json`) are never copied, nothing is uploaded, and
Gemini CLI's chats are not in it (DEFERRED.md "History backup:
Gemini CLI chats"). A balloon says the outcome; the first pass copies it
all, a later one only what grew. A chat that was rewritten or cut shorter
in Claude never replaces the longer copy: the other version is kept once,
dated, under `.kept` in the mirror. A chat you deleted stays in the mirror,
marked gone. A pass over a chat Claude is writing copies it as it stands;
the next pass takes the rest.

**Maintenance > Chat history...** opens the History page: the folder in use
(**Pick folder...**, or **Use the default folder** to go back to
`data\backups\history`), a *Daily pass* tick, the *rewind snapshots* tick,
the last pass, **Back up now**, **Open folder**, and your chats newest first
with how each stands against Claude's own copy (*in Claude*, *in Codex*,
*only in the backup*, *shorter in Claude*). The daily pass is off until you tick it; with it on, the
overlay looks once an hour and starts one pass when the last was over 24 hours
ago. The VS Code extension has **Chat Manager: Back up chat history now** and
**Chat Manager: Chat history**, and `chatq-overlay.exe backup run` does the
pass from a command line.

**Pick a folder on another drive.** The default folder is in Chat Manager's
`data` folder, so it protects against a wrong delete, not a dead disk, and
`chatuninstall -All` takes it with the rest (see below). **Do not pick a
synced folder** (OneDrive, Dropbox, Google Drive): the transcripts hold
whatever passed through a chat's tools, secrets included, and the sync
service would upload every one. The page warns, in the warning colour, when
the folder is under one; the pick still stands, it is yours.

**Restore.** **Restore...** on a chat that is only in the backup, or shorter
in Claude, and **Restore all...** first show a plan, one row per chat with
what it would do; **Restore** then runs exactly that plan. A chat goes back
into the project folder your home path names (a repo that lives elsewhere on
this PC keeps its own key), with its subagent and tool-result files and its
modified time. A chat Claude has as long as the backup's copy, or longer, is
never written over (*Claude's copy is newer*); a shorter one is first moved to
`data\backups\restore-<time>\`. Chats show in the panel after a window
reload, as `chatrestore`'s do. A Codex chat goes back to the place it was
taken from, never over a file there, and its row says *unverified: Codex may
not list it*: whether Codex lists a session file put back by hand has not been
checked on a real PC. The archive's own copies (`chatq\archive` in the mirror)
are not restored by this button: the page's *Archived chats* row says how
(copy the chat's folder into `data\archive`, then `chatrestore`).

`chatuninstall -All` refuses while `data\backups\history` holds a chat
transcript, as it does for the archive and the import backups, and says how
many of each; `-Force` deletes them. A mirror in a folder you picked is not
in `data` and is never touched.

**Check and Apply (Windows).** **Maintenance > Check setup...** (in VS Code:
**Chat Manager: Check setup**) opens the Check page. Nothing is written by
looking: it reads this PC and lists one row per item with what is set now,
what you chose, and a state (*as chosen*, *differs*, *absent* when it is not
set yet, *unknown* when it cannot be read). A row you ticked is Windows
setup you chose; **Take this PC's values** on the Export page ticks the ones
this PC already has. Beside them Check lists other things that drifted:
`chatq-ask` (installed, or blocked by a managed-only hooks policy), your
hooks that name a script that is not there (read from `~/.claude/settings.json`
only; a relative path or one with a variable is not judged), old
`.pre-restore` copies left in Claude's and VS Code's folders, and the chat
history backup when its daily pass is on and the last one is over two days
old. The first two only report.

**Apply...** takes the rows that do not stand and first shows a plan: each
row's now and wanted, the files it would move, and whether Windows will ask
for permission. **Apply** then writes exactly that plan; if this PC changed
meanwhile it says so and plans again. Before the first write the old values
go into `data\backups\apply-<time>\backup.json`. They are recorded, not
undone: **Undo import** does not put registry values, services or PlatformIO's
setting back (DEFERRED.md "Undo import: registry values").
Old `.pre-restore` copies are moved into `data\backups\pre-restore-<time>\`,
never deleted.

**Privacy and update values: each one is opt-in.** Nothing here is applied
unless you ticked it, and each tick changes only what its name says:
- Your user account, no prompt: `.NET CLI sends no telemetry` and `PowerShell
  7 sends no telemetry` (user environment variables), No tips and ads from your
  diagnostic data, No advertising ID, feedback prompts, ink and typing
  collection, app launch tracking, the language list, suggested content,
  the finish-setup nag, cloud search, activity history and location, and
  PlatformIO's telemetry (`pio settings set enable_telemetry No`; it needs
  `pio.exe` installed, else there is nothing to write).
- The whole PC, one **UAC** prompt: Diagnostic data at its minimum (Windows
  Home keeps "Required" whatever it says), error reports off (the registry
  value and the Windows Error Reporting service), the telemetry services
  (`DiagTrack`, `dmwappushservice`) disabled and stopped, and the update
  policy: Windows Update downloads updates but installs them, security
  updates included, only when you choose to, and does not restart while you
  are signed in. Windows 11 builds 26100 and later are reported to ignore
  part of that policy, and the row says so.

**The UAC step.** Chat Manager does not run as administrator. When a plan
holds a machine-wide row, Apply starts `chatq-overlay.exe` once through
Windows' own permission prompt (its name is on the prompt) with the row names
and nothing else; that child writes only those catalog items and answers in a
file. Decline the prompt and the rows of your account still go in, the machine
rows are listed as not applied, and the outcome is *partly*. The child refuses
any name it does not know, and a backup folder that is a link.

**The setup view (Windows).** **Maintenance > Setup view...** (in VS Code:
**Chat Manager: Setup view**) opens the Setup page: what Claude Code is set
up with on this PC, and where each thing comes from. Looking writes nothing and
runs only `claude plugin list` and `claude plugin marketplace list`; the
switches below change things only when you press **Switch**. The seven sections are listed under Setup at
the window's left:
- **Plugins**: each plugin and marketplace, with its scope and whether it is
  in effect; **Details** shows what `claude plugin details` says.
- **Skills**: your own, the project's and those of enabled plugins.
- **Hooks**: each scope's hooks and each enabled plugin's, with event, matcher,
  command and timeout. Under a managed policy that allows managed hooks only,
  the others say *silenced by policy*.
- **MCP servers** (read from the files, not started), **Permissions** (allow,
  deny and ask rules), **VS Code** (your `claudeCode.*` and `chatManager.*`
  keys) and **Files** (each scope's `CLAUDE.md` and the memory files, each
  with **Open**: VS Code's `code` when it is found, else Explorer).

**Project** picks one of the folders your chats name, or none, which shows
your user settings and the managed policy only. Scopes rank managed, local,
project, user. A value that more than one scope sets is shown on each row:
*in effect* on the highest, *overridden by* the scope on the others; a rule
in one scope's allow and another's deny says *deny wins*. Secrets are not
shown: a key, token or password in a server, a hook command or a VS Code key
shows as a mark. The managed policy is read from files under
`C:\Program Files\ClaudeCode`; one that arrives through the registry or the
server is not shown yet.

**Switches on the Setup page (Windows).** A **plugin**, an **MCP server** or a
**hook** of your user scope has a tick on its row; ticked is on. Ticking shows
what the switch would do and writes nothing; **Switch** under the section head
then does exactly that. The change is for **new chats; open ones after Reload
Window**.
- A **plugin** goes through `claude plugin disable` and `enable`; it stays
  installed.
- An **MCP server** is taken out with `claude mcp remove`, and its settings are
  kept in `data/setup/mcp-off.json` so **Switch** can add it back. That file
  holds the server's keys in full, because that is what puts it back.
- A **hook** is cut out of `settings.json` as text, so every other byte of the
  file stays. The file is copied first into `data/backups/settings-<time>`, and
  the hook is kept in `data/setup/hooks-off.json`. A `settings.json` that is not
  valid JSON (comments count) is refused and left alone.
- A switched-off server or hook stays in the list, marked *off*, so it can be
  switched back on.
- Not switchable, with no tick: Chat Manager's own plugins (Check and the
  Maintenance menu own those, the token saver for one), plugins and servers
  of a project, and plugins not installed here. **Skills are read-only**: a
  skill has no off switch of its own, and the one way that might work
  (`claude plugin disable <name>@skills-dir`) has not been seen to work on a
  real Claude Code, so a switch could report success and change nothing.
- **Export setup** carries what is switched off (the server's keys left out, as
  everywhere in an export) and **Import** puts it into this PC's
  `data/setup/`, merged by entry with this PC's own kept, so a server or hook
  you turned off arrives off, not lost.

**The token saver (Windows).** Every time a chat wakes up it re-reads its
whole context, so a wait that wakes it again and again costs more than the
work it waits for: once a Monitor tailing a test log woke one chat 51 times
and read 11.9 million tokens to watch tests pass. The saver stops that kind
of wait and steers the model to a background wait, which wakes the chat once
when it ends. It stops **Monitor** always, and a foreground **Bash** command
that polls (`while` or `until` with a `sleep`), follows a file (`tail -f`,
`Get-Content -Wait`), waits on a process (`Wait-Process`, `Wait-Job`,
`Wait-Event`), `inotifywait`, `watch`, `chatqd run wait`, `chatrun -Wait`, or
sleeps 10 seconds or more. The same command started with
`run_in_background: true` passes. Pick it in **Maintenance > Token saver**
(Off, Warn, Deny; in VS Code **Chat Manager: Token saver**; also on the Setup
page's top).
- **Off** is the default, and nothing is installed for it.
- **Warn** (recommended) lets the call run and tells the model to wait in the
  background next time. Whether Claude Code passes that note to the model on
  a call it lets through has not been checked on a real run yet; if it does
  not, Warn only refuses Monitor.
- **Deny** refuses the call and says how to wait in the background. It has
  one known false positive: a command that merely names `while` and `sleep`
  as words (a commit message, a heredoc) is refused too, and there is no way
  past it for that call. Warn never refuses.

It is a hook in Chat Manager's Claude Code plugin `chatq-ask`, the same plugin
the phone's questions and the checkpoint use, and it runs
`chatq-overlay.exe` from a copy kept at `bin\current\` in the tool folder, so
no release moves it. Turning it on from Off installs or updates the plugin and
a chat started after that has it; a chat that is open needs **Reload Window**.
Warn to Deny and back is taken at once by every chat that has the hook, and
Off silences it at once and takes it out of the plugin. If your Claude Code
policy allows managed hooks only, the plugin cannot hold it: your choice stays
saved and **Check setup** shows the difference. Check also notes another
PreToolUse hook that waits (yours or another plugin's) while the saver is on,
so you keep one. It reads no command text of yours and shows only the script's
file name. If the exe is blocked (see "Signing chatq-overlay.exe" in
DEFERRED.md), Claude Code reports a failed hook and the call
goes through: the saver does nothing until the exe can run. A plain
`chatuninstall` leaves the saver as it is, and says so; `chatuninstall -All`
removes `chatq-ask` and the saver's hook with it. It is also part of **Export
and Import**: the mode you chose travels in the zip and Import switches it on.

**Panel view** - the view the first time the panel starts,
for when someone else can see your screen - is the tile panel alone, no
character, and the panel and the tray look and speak as the plain
built-in skin whatever skin you picked (its lines too, unless Maintenance → Skin →
Show lines in Panel view and folded is on, below). **Character view** is the HUD
below with your skin, the built-in one included, and the skin says how
long Panel view was on. Both work with every skin, the view stays as
you left it across restarts, and picking a skin from the Skin menu (in Maintenance)
switches to Character view so the pick shows.
Its lines are a line in the strip above the panel unless Maintenance → Skin → Show
lines in Panel view and folded is on; then the line shows in a card
beside the panel, toward the screen's middle, in the panel's frame with
its words only, every turn at once, one under the other, the card as tall
as they take (a click puts it away), and the strip's line steps aside
while it shows. The card keeps a line for its reading time, 30 s at the
most: one about a chat that waits goes back to the strip's line after
that, and stays there until the chat moves on.
The words are
your picked skin's voice, though everything else in Panel view stays the
built-in's, and they can name your chats.
Collapsed, the one line says how many cut-off
chats auto-continue will continue: `3 cut off (1 auto)`.
`chatoverlay -Unlock`, `-Lock`, `-Reset`,
`-Collapse`, `-Expand` and `-Refresh` do the same from a shell;
with the overlay not running, `-Unlock` and `-Lock` set the WPF panel's
lock for its next start; the native panel ignores them.

**Character view.** In Character view, the native panel is not a
panel of tiles but a HUD with no frame: the skin's character in the
middle - the built-in skin's badge, or your pack's - with no tags round
it (AUTO, ASK, the notes and MUTE live in the panel, the tray and the
notes) and the panel's bar of buttons along its top. To the right of the
bars (or alone, with no gauges) stand status boxes, a square tile
with two corners cut, an icon in it and a short text above it, its lit
share sweeping clockwise round its edge, in the order MEM, RLD, SVC, `!`:
**memory** when Windows' memory is above 85% used (the lit share the
share used, the text `NN%`, red above 90%) or while a program leaks (the
icon red, the text `LEAK` at or under 85%); a window's **reload ask** for
the 30 seconds it is up (the lit share the time gone, the text the
seconds left; the box goes when it is whole); the **service** box, a
pulse icon in a full ring with no text, while Claude Code or Claude API
(or Codex's CLI or API) is not operational on its status page, red only
for a major outage and never raising `!` ([the badge](#a-service-incident-badge));
and **`!`**, a red tile for
a stopped watcher or an error. Resting on a box brings its hover card, a
few words: memory's the percent used, then what leaks; the reload's the
window; `!`'s the note. While Character view shows, the overlay's own
tray balloons are dropped as well, logged as
`ui: balloon <kind> (character view, dropped)`; Panel view shows them.
Two windows of their own sit at the screen's edges, on the monitor the HUD is on, over whatever is there, and let
clicks through to what is under them; resting on a gauge card or a quest
brings its hover card, with keys under it; the keys' letters work on the
keyboard while the pointer is on the card or on what brought it up. A
gauge brings only its keys, ASK (F) among them: the gauge already says
the rest. **The gauges** are at the top left: one
card per provider with usage, Claude's first, stacked edge to edge. A
card has a bar per window, its words at its right: a grey line on top,
the **EXP** line, lit cyan by the share of the 5 h window gone
(`resets at 10:53`; the 5 h reset while one is ahead, else the week's
only in the week's last 5 h, still on the 5 h scale, and no line - the
5 h fully available - otherwise; with no 5 h window, Antigravity's, the
week's reset on the week's scale). When that reset comes the badge levels up as the game's does: it punches, its
letters give way to a rising white chevron, then it floods cyan with
its letters dark, and after about 7 s fades back; a red bar with a cut corner,
**health**, the 5 h window's share left (`5H 70%`); a row of 36 teal pips,
**RAM**, the week's (`WEEK 19%`); and a gold line, **stamina**, per model
week (`FABLE 60%`), none when there is none. When a share moves its bar
drops as the game's does: a pale block over the last 10 % lost closes to
a white sliver and fades, and the pips it took go red from the top, one
after another. At 0 % the health bar flatlines (`CRITICAL SYSTEM
FAILURE`, then a skull and `FLATLINED`), and when a 5 h window runs out
the whole screen plays the game's FLATLINED, with a menu: **REBOOT AT
RESET** (auto-continue on), **ASK PER CHAT** (auto-continue asks) or
**JACK OUT** (close, nothing changed). A click off the menu is JACK OUT;
after 60 s it closes by itself and the setting stays. The stamina line
starts under the badge, a gold bolt at its left. While usage is asked the cards
vanish and come back in, as the dialog options do. Red drawings stand
at each card's left, as in the game. **The quests** are at the right, below the top: a
yellow caps header with a crosshair per project (a chat's folder, else
its project, else `OTHER`; the project with the most urgent chat
first) and a row per chat under it - a badge and the title in up to two
lines, with the time Panel view's tile shows at its right in smaller red
figures, always. After those, a header alone stands for each folder of
a VS Code window that has no chat in the list (the `folders` of
`data/open-tabs/`, below), so a window open on a project with no chat
still shows its name. A list taller than the screen ends in `+N more`,
and then draws no header alone. Recent lines are not in it.

The HUD curves like the game's: the gauges, the quest list, the speech box
and the bar of buttons are bent as if drawn on a curved visor. At the
middle of the screen they are flat; toward the left and right edges they
lean toward the screen's middle row, a little at a quarter of the way out
and about 9% at the edge. The text keeps its size and stays sharp, moving
in small steps instead of tilting, and everything stays on the screen. The
character is moved with the bend but not bent, and Panel view and the menus
are flat, and so is the hover card, which stands beside the row as it is
drawn. A click lands on what is drawn.

At start a red ring and loading bar stand at the bottom centre of the
screen the overlay is on until the first data is in (1.5 s at least); a `BREACHING...` chip takes
their place for a moment, then the HUD boots in. The HUD boots in on start and on show, a label that is new or changed
decodes out of random glyphs, and a finished job or a new alert tag
brings a short glitch; none of them plays with Windows' animations off,
or from a click. The hover card is in the HUD's style, with the HUD's
colours on either theme. A chat's card and a gauge's appear as the speech
box's dialog does, from the left, with Windows' animations on or off: the
titles play the line's appear, and a card that expands (or a gauge's
bars) plays the reply picker's entrance; a strip line's card slides in.
In Character view a chat's card heads like a quest tracker in the style
of Cyberpunk 2077's: the project as the quest title in yellow capitals,
the chat's title under it as the objective, in up to two lines. No word
names the chat's state; the badge left of the objective does: a yellow
filled `!` at work, a red empty box when it needs you or is cut off, a
green badge with a tick when done, a dim empty box and the objective in
the same red, unlit, queued or idle. Resting on
a row brings this head alone; moving the pointer onto the card expands
it with the chat's todo list, a row per todo, until the pointer leaves
the row and the card. The
one in progress is yellow with a filled badge
and a `!`, a pending one red with an empty outlined box, a done one
plain green. A todo that turns done blinks green for two seconds and
settles; a new one slides in from the right. Past seven rows the done
ones drop off first and `+N more` counts the rest. Panel view's card
keeps its `TASKS` line.

Under that, in either view, the open card shows the chat's talk: up to
ten turns, your prompts and Claude's reply to each, as far back as the
transcript's last 256 KB reaches, as the phone's messages, Claude's at
the left and yours at the right, with the tool calls among them in time
order. The talk is always the same height, however few or many messages
and calls it holds: it opens on the newest, at its foot, with a scroll
bar at the right (in Character view the game's, a red thumb on a dim red
line); **turn the wheel over the card** to scroll back to older
turns, and down again to the newest. **Turn it up once more at the
top** for ten earlier messages, back to the chat's start: `Loading
earlier messages…`, then the earlier ones above what you were reading,
which stays where it was; `Start of chat` at the end. Leaving the row
goes back to the ten newest. Each message shows whole, its paragraphs
kept; a code block shows as one line, `[code, 3 lines]`. Where Claude
Code compacted the chat, a centred line gives its own words and time,
`Conversation compacted · 13:02`; the talk reads straight across it,
since a compaction keeps every earlier message in the transcript. A
Codex job has no transcript here, so no earlier talk.

A cut-off chat's card has its answers at its foot, under the talk and
what the chat is doing now, as the phone's reply options: sent bubbles
at the right, unsent, **Continue from where you left off.** and, while
that is queued, **Don't continue** under it. The one under the pointer
lights green and a small cyan disc with its place's number, 1 or 2,
stands left of it - a marker only, the number keys do nothing yet; a
click sends it. The keys stay under the card, as before.

**The quest list takes no click.** It is large, so the pointer goes
through it to whatever is under it, rests and all; resting on a quest
row still brings its card. **Click the card** to open the chat in VS
Code, as a tile's open does, and the row blinks again (a click on a
reply sends it instead). Under the card is
a row of keys in the game's style, a cyan disc with a letter and the
name in red capitals: **OPEN**, **READ** or **UNREAD**, **ARCHIVE** and
**DELETE** - Panel view's row menu without Snooze, and the bin. Delete
is for good, with what the chat leaves behind, no second ask. A key the
chat cannot take now (DELETE or ARCHIVE while it works, waits on you or
runs in a terminal; READ on a chat that is neither running nor open in
a VS Code tab) sends
nothing: it blinks three times, fast, and stays dim while the card is
up. A stage tag's card has the same keys.

The keys' letters are the game's and the keyboard's: **F** OPEN (ASK on
a gauge's card), **R** READ or UNREAD, **Z** ARCHIVE, **X** DELETE.
While the pointer rests on the card, those keys press them; anywhere
else they type as ever. ARCHIVE and DELETE are **held**, by the mouse or
the key, for 0.8 s: a cyan ring fills round the disc, and the chat goes
as it closes. Let go before, and nothing is done. If another program
already holds one of those letters as its own shortcut, that key does
not work on the card; the click and hold still do.

A deleted quest brings a **QUEST COMPLETE** banner at the screen's left
edge, a little above the middle, for about 8 seconds, as the game ends
a job: a red `CONNECTION` header types out, a gold data shard flies
together piece by piece, a green shield pops in large and settles, the
words type out behind a green block and the chat's title comes under
them in glowing green capitals (two lines at most); it holds, then
flickers out in steps, the shard and the header going last. A second delete replaces it, and a
switch to Panel view ends it. With Animations off the banner shows still
for the same time. Only a quest's DELETE key brings it: a delete from
Panel view's bin, a refused key, or `chatrm` from a shell does not. It never
takes the pointer: a click on it lands on what is under it.

A chat new to the quest list brings a **NEW QUEST** banner in the same
place, for about 6 seconds, as the game starts a job: a red
`CONNECTION` header types out (its number is the chat's own, the same
each time), a gold data shard flies together piece by piece, a plus
pops in and an outlined shield closes round it, the words type out
behind a yellow block and the chat's title comes under them in white
capitals; it holds, then the title flickers out, a block eats the words,
a red bar eats the header back and the shard goes last. The chats there
when the overlay starts or Character view comes back bring none. Either
banner replaces the other, and a switch to Panel view ends it; with
Animations off it shows still for the same time.

A quest archived with the ARCHIVE key under its card brings a **QUEST
FAILED** banner in the same place, for about 6 seconds, as the game fails
a job: NEW QUEST's banner in red, a cross in its shield. An archive from
Panel view's row menu brings none.

Rest the pointer on a quest row for its card, or on a tag for its
chip and card, as on a tile. The character's lines float beside it in a box with a line
to its mouth, `Name:` first in cyan and the words in a warm white (a
warning's name in red); click the box to hurry it on. With no line
up, the box says the host's status, or asks about the chats the limit
cut off with **Continue 2** and **Leave them** under it: click one, or
click the box once and then press **1** or **2** (or the up and down
arrows) and **Enter**. The HUD never takes the keyboard by itself - it
has the keys only after that click, and only while the box waits on a
choice; click any other window and the keys are that window's again.
The ask's hover card is the game's confirm dialog: the question, a timer
in its foot, and two answers, `1 CONTINUE 3` and `2 LEAVE THEM`, that only
show the keys - answer in the speech box. Right-click the
character for the menu (Panel view, Settings and the rest). The
panel's bar of buttons stands along the HUD's top, always, in the HUD's
style: collapse, the gear (it opens the menu, which has
the settings, as it does in Panel view), the console's
button and close (which minimizes to the tray). Drag
the character to move the HUD; there is no lock to pin it (an older
`stageLocked` in `data/overlay-state.json` is ignored). There is no edge to drag
for rows (the menu's Settings has them); folded, it is the tile panel's strip. Switching to Character
view, or back to Panel view, is a short fade, always. With the menu's
Settings → **Animations** Off - or As Windows, and Windows' **Animation
effects** off (Settings, Accessibility, Visual effects) - the box comes
and goes at once and the HUD holds still. On, the default, ignores
Windows' setting. "Windows' animations off" below means either.

The line for **all chats idle** (nothing at work or waiting for 5 minutes)
is said at most 6 times a day, 45 minutes apart.

Click the character - press and let go without moving - and it talks with
you: its box shows up to five questions, gold ones about your work and blue
ones just for fun. Click a question, or click the box once and press its
number (**1** to **5**) and **Enter**. Usage reads every usage window with
when it resets, chats names the ones that need you, are cut off or are
working, and the machine reads its memory and the data folder's drive.
Tokens reads what you spent today, this week against last week, what the
prompt cache saved, the busiest hour, the top project and model, and the
next 30 days at this week's pace. The question you pick stays lit a moment and is cut, the box stays empty a
moment, and then the character talks on by itself, one box after another, without
asking anything more: a box is held as long as it takes to read and carries
no Next; a click on it hurries it. When the talk's last box is done it
closes. Esc, a click anywhere else or another click on the character closes
it early, and a second click on the character opens the questions again.
The built-in skin asks the first four plainly; a skin pack can write its
own, with the user's own lines in them (docs/skin-pack.md, `dialog`).

The token figures are summed from the Claude transcripts by the native
host, so a PowerShell-hosted panel, and a host until its first sum is in,
have none, and the character says so. A cost is Anthropic's list
price for the same tokens: what they would cost on the API, a comparison
and never your bill, since a plan is a flat fee. The prices are built in; to
change one, or add a model the table lacks, put a `data/prices.json` in the
data folder (the shape is in docs/skin-pack.md, `tokens`). A model with no
price leaves its period's cost unsaid, and a prices.json that does not
parse leaves every cost unsaid until it is fixed. Unasked, the character
also says the day's first figure, a heavy day (twice the rest of the week's
mean day) and the day's end, each at most once a day. A skin pack's small
talk can name the same figures at random moments (docs/skin-pack.md,
`talk[]`).

Every line the character says by itself or at a poke is written to
`data/logs/lines.log`: the day and time, the skin and its version, the
event (`talk` for small talk) and the words as shown. Past 1 MB it is
erased and begun again. The words can name a chat by its title; a talk opened by a click
is not logged.

**How live "live" is.** Claude Code caches its usage in `~/.claude.json`, but
only when a window opens its usage view. So that copy can be hours old: on the
machine this was written on it said 55% while the account stood at 79%. The
overlay asks Claude's usage endpoint itself, the same one `/usage` asks:
- every five minutes while any chat is working;
- every fifteen while all are idle, since nothing moves the figure then;
- straight after a window resets;
- when you press refresh, click a usage gauge (native panel), pick the
  WPF panel's menu's Refresh usage, or run `chatoverlay -Refresh`.

In the native panel, a click on a gauge asks - press and let go without
moving; drag from it and the panel moves instead. That is Panel view; in
Character view the gauge cards let clicks through, and the ASK key under
a gauge card's hover card asks. While the ask is out Panel view's
gauges' fills pulse, fading between about half and full over a second, and
stand still when the answer is in; Character view's gauge cards vanish
and come back in instead. A gauge's hover says it is a click to ask.

The endpoint is meant for a `/usage` opened now and then. Asked once a minute,
it refused after about an hour, and then said to wait 48 minutes. When it
says how long to wait, the overlay waits that long and says so (`13:25, retry
14:13` at the end of Claude's line on its gauge's card), refresh or not, since asking early only
earns another refusal. The last live figure and that wait survive a
restart. Meanwhile it shows the newest figure it has: its own last answer, or
Claude Code's cached one, with its age.

It uses the login Claude Code saved. The token is read for that one request and
is never stored, logged or refreshed: a refresh would sign Claude Code out. If
the login has expired, the overlay shows the cached figure with its age until
Claude Code next runs and renews it. `chatoverlay -LiveUsage off` keeps it to
the cache.

Codex's figure is asked live too, of `codex app-server` - the server the
Codex panel itself runs - with `account/rateLimits/read`. That starts no
model turn and spends nothing: codex reads its own login and asks, so the
overlay never sees a token, and the login file is left as it was. It is
asked every five minutes while a Codex job of chatq's runs or a Codex chat
wrote in the last five, every fifteen while Codex is idle, straight after a
window resets, and on refresh. The line ends in the time it was asked, not
`last run`, and the snapshot carries the plan (`free`, `plus`...); a free
plan's one window is a month, and reads `month`. Each Codex home is asked
under its own name. The newest usage snapshot in the session files Codex
wrote to last - it writes one every turn - stays the fallback: shown when it
is newer than the last answer, or when there is none. With no `codex`, no
Codex home, or a codex older than the app-server floor, the overlay asks
again only every half hour or on refresh, and says nothing; another failure
waits 2, 4, 8, 16, then 30 minutes and is logged; a codex updated in place
is seen on the next ask. `chatoverlay -CodexUsage off` never starts it, and
ends an ask already out. `chatqlist`, the phone and the alerts take the
overlay's live figure where it is newer than the rollout's, and only when it
was asked under their own Codex home - the overlay keeps the `CODEX_HOME` of
the shell that started it; the limit check asks for itself
([When it sends](#when-it-sends)).

Copilot's comes from GitHub, through the GitHub CLI: `gh api
copilot_internal/user`, the answer VS Code's own Copilot status shows, every
fifteen minutes and on refresh. `gh` keeps its own login, so the overlay never
sees a token. With no `gh`, or one not logged in (`gh auth login`), there is
simply no Copilot line; `chatoverlay -CopilotUsage off` stops asking. That
endpoint is GitHub's own, not a documented one, so it may change under it.

Antigravity's comes from its CLI: `agy usage --json`, every 15 minutes
(three times `usageSeconds`, which is 300), again once the bucket's reset
has passed, and on refresh. It starts no model turn and no chat, and agy
uses its own login, so the overlay never sees a token. Only the weekly
bucket is kept, as `week`; the figure is the percent used (100 less the
percent left) and the reset, to the nearest minute. The overlay reads
nothing else of agy's answer (no chat names or ids) and logs only a fixed
word: with no `agy` there is no line and nothing logged, and the next look
is 30 minutes away; a failure holds the next ask for 2, 4, 8, 16, then
30 minutes (Codex's steps) but never asks sooner than the 15 minute
cadence, so the gaps are 15, 15, 15, 16, then 30 minutes. It logs
`antigravity usage: agy did not start`, `agy gave no answer in 20 s`,
`agy exited <n>` or `no usage in its answer`, never agy's own text. A stuck agy is ended with its whole process tree after 20
seconds. The agy is the one in `CHATQ_ANTIGRAVITY`, else
`~/.gemini/bin/agy.exe`. `chatoverlay -AntigravityUsage off` never starts
it, and ends an ask already out. The same figure is what holds a queued
Antigravity job when the week is used up ([Antigravity CLI
chats](#antigravity-cli-chats)).

**What it costs.** One process, `chatq-overlay.exe`, which starts itself
again at 100 MB unless `overlay.restartMB` says otherwise (the PowerShell
host's 250 to 290 MB and 5% of a core, on macOS still, are the old figure).
It reads a file again only once that file has changed, and a transcript only from
where it last stopped. The first look at a 20 MB chat reads the last 256 KB.

Settings live in `data/config.json` under `overlay`. `chatoverlay -Theme`,
`-Opacity`, `-Width`, `-Rows`, `-Compact`, `-ChipDelay`, `-Recent`,
`-UsageView`, `-Hotkey`, `-ConsoleHotkey`, `-AutoStart`, `-LiveUsage`,
`-CopilotUsage`, `-CodexUsage` and `-AntigravityUsage` set theirs and apply
them at once; after editing the file by hand, `chatoverlay -Stop` and start it again. `-Width`, `-Rows`,
`-ChipDelay` and `-Recent` refuse a value out of range and save nothing
from that line, as `-Opacity` does; one out of range in the file is held
to the range.

**The panel and host in Rust.** On Windows the overlay is
`chatq-overlay.exe` (native/SPEC.md 3.10 and 8): one
process that collects the chats, carries out what you click and draws the
panel in Rust and Slint, with the character's art in Character view
(7.5 MiB for the built-in skin, up to 64 MiB for a pack, held only while
that view shows it). Since 0.12.0 it is the only overlay on Windows: the
PowerShell host and the WPF panel it replaced are gone, with `-Host`,
`-Panel`, `CHATQ_RUST_HOST=0` and the fuses that fell back to them. What
is still PowerShell: the launcher (a hidden `powershell.exe` that starts
the exe and ends once it holds the lock), the host's restart through it,
and the short steps it runs for the work not yet ported. The console and the
phone setup window are the exe's own, with no WPF twin (the phone setup's
went in 1.5.7, the console's in 1.6.0: [The console](#the-console)). Measured
on this PC, the console's process takes about 8 MB while it is open (the
WPF console took about 262 MB). `"host"` and
`"panel"` under `overlay` in `config.json` are read as before on macOS,
which stays PowerShell, and ignored on Windows: `overlay.log` says so once
a version where `ps` or `shadow` is set, or `CHATQ_RUST_HOST=0` is in the
environment.

The VS Code extension carries the exe, with its licence notices, and puts
both at `bin/<version>/x86_64-pc-windows-msvc/` beside `data/`, the
version being the script's - removing other versions' folders there at the
next update, keeping any an exe still runs from.

A git checkout has no `bin/` of its own, and the overlay does not start
a cargo build of its own: it runs the exe staged at `bin/<version>/`. Build
and stage it from the repo's root with `powershell -File native\stage.ps1`,
which builds both exes and puts them there. The overlay then runs from
that file, so stop it before you stage again: Windows will not let the
script replace a running exe. After a version bump there is no overlay
until it is staged again.

**No exe for the version, no overlay.** A zip install
([install.ps1](install.ps1)) or `chatinstall` has no exe, and a checkout
not staged since a version bump, or a `bin/` that holds only another
version's, has none for this one. Nothing starts: `data/logs/overlay.log`
gets one line a version (`data/native/panel-missing.json` keeps which),
with `native\stage.ps1`'s command, or the extension to install, or the path to put
`chatq-overlay.exe` at; `chatoverlay` and `chatinstall` print the same
line, and the automatic start with a shell or VS Code window stays quiet
about it. Auto-continue, live phone alerts and the usage heads-ups run in
the host, so they stop with it.

**A host or panel that fails gives up.** A Rust host that ends unasked 3
times in 10 minutes under one version logs the time it may start again and
starts nothing; a native panel that will not start, or exits 3 times in 10
minutes, stops the host with a line saying so (an antivirus or AppLocker
blocking the exe, which is unsigned, looks like that). A
new shell or VS Code window tries again once the 10 minutes have passed,
the next version starts with a clean count, and `chatoverlay` by name
always tries. A start that dies before it takes the lock is one line in
`overlay.log` and no more. When the act lane's looks fail 3 times in a
row, the host says so once, in the log and in one balloon, and keeps
running.

`"hostCheck": true` (`chatoverlay -HostCheck on`) starts a PowerShell
checker beside the host, about 130 MB while it runs, whose look the host
compares with its own and logs to `data/logs/overlay-check.log`.

**Skins and the Brain are on their way** for the native panel, and the
panel loads neither yet. A skin pack - the mascot's faces, lines and
voice - will go in `data/skins/<id>/` and come out by deleting that
folder; its format is [docs/skin-pack.md](docs/skin-pack.md), and
`skins/default/` is the plain one built in. The Brain,
`chatq-brain.exe` in `data/brain/` (native/brain/README.md),
asks Google's Gemini a few questions about a chat's last turns - did the
assistant do more than asked, is a reply unread, is a prompt too thin -
with your Gemini API key in `data/brain/gemini-key`, at about $0.17 per
1,000 questions. `data/brain/brain.json` can pick Claude Haiku instead
(key in `data/brain/anthropic-key`) or a local llama.cpp model the menu
downloads; Gemini stays the default, as the local models were slower and
weaker on this PC. When the model does not answer in time, that question
is dropped, with nothing said.

One setting the overlay reads sits at the top of `data/config.json`, not
under `overlay`, like `liveIdle`: `autoContinue`, `"ask"` (the default),
`"on"` or `"off"` - whether, once the limit is over, the overlay asks to
continue the chats it cut off ([When the limit is over](#when-the-limit-is-over)),
chatq continues each by itself ([Auto-continue](#auto-continue)), or they
are only marked. The settings box's **Cut off** row, the native menu's Cut-off chats, or
`chatq -AutoContinue ask|on|off` sets it and tells a running overlay.
`false` reads as `"off"`; anything else, `true` included, as `"ask"`: only
the word `"on"` turns the automatic mode on. Beside it, `autoContinueCrash`:
`true` (or `"on"`) continues the chats VS Code's running out of memory or
crashing cut off, with no ask ([When a reload cut chats
off](#when-a-reload-cut-chats-off)); anything else, and no key at all,
leaves them to `autoContinue`, as a reload's. The tray's **Crashed
chats** (Continue or Ask) sets it.

```powershell
chatoverlay -Rows 12              # up to 12 chats before "+N more"
chatoverlay -Compact on           # no prompt lines (macOS, -Print)
chatoverlay -ChipDelay 250        # the open chip and card after a 250 ms rest
chatoverlay -Recent 10            # ten chats not open under the rest; 0 for none
```

| key | default | |
|---|---|---|
| `width` | 380 | macOS: pixels at 100% scaling, 260–800; `chatoverlay -Width 460`. The Windows panel is as wide as a tile, whatever this says |
| `maxRows` | 8 | 1–30; the rest become `+3 more · 2 idle`, and so do the rows that would run past the screen's bottom from wherever the panel sits. The panel's top or bottom edge (kept as you let go), the settings box or the native menu's Settings, or `chatoverlay -Rows 12` |
| `opacity` | 0.94 | 0.3–1; the settings box's slider, the native menu's Settings (steps), or `chatoverlay -Opacity 85`. In Character view it fades the gauge and quest windows, the tags and the bar, never the character |
| `hudSize` | 150 | 50–200 (%); the native menu's Maintenance → Skin → HUD size offers 50, 100, 150 and 200. Scales Character view's HUD (card, speech box, gauges, quests, QUEST COMPLETE, NEW QUEST and QUEST FAILED banners) against the monitor's scale; 150 is the game's size. Panel view, menus and chips are not scaled |
| `characterSize` | 150 | 50–200 (%); Maintenance → Skin → Character size, the same four. Scales Character view's stage (the character and its tags), as `hudSize` does the HUD; the bar over it stays at the default size |
| `animations` | `on` | `on`, `off` or `windows`; the native menu's Settings → Animations. Whether the native panel moves: `on` whatever Windows says, `off` never, `windows` as Windows' own Animation effects. The look switch's short fade plays either way |
| `panelLines` | `off` | `on` or `off`; the native menu's Maintenance → Skin → Show lines in Panel view and folded (Settings in a panel-only build, whose Maintenance menu has no Skin). `on` shows your picked skin's line (in Panel view too, where the rest stays the built-in's) in a card beside the tile panel, folded or in Panel view, every part of the line at once; a click on it puts it away. Character view opened out is not changed. Lines can name your chats |
| `theme` | `dark` | `dark` is the cyber look: blue-black with cyan lines, project names and accent (a faint cyan under the pointer), warm white text, gold for what waits on you and warns, red for cut off and errors, mint green for work in Panel view (cyan in Character view), the chats' titles in a condensed face (Bahnschrift) in the console; `light` is the plain one, and `system` follows the OS; `chatoverlay -Theme system` |
| `prompts` | `true` | `false`: compact rows - on macOS and in `-Print` no prompt lines, one line a chat, good for screen sharing. The Windows panel's row is its tile alone either way. Named from when every full row showed its prompt. `chatoverlay -Compact on` |
| `chipDelayMs` | 400 | 100–3000; how long the pointer rests on a row before its open chip and card come (the short card; it expands when the pointer moves onto it); `chatoverlay -ChipDelay 250` |
| `recent` | 5 | 0–20; how many chats not open the Recent list shows, 0 for none - in the panel, the console, `-Print` and the phone board alike; the panel's top or bottom edge stretched past the open chats (kept as you let go), the settings box (off, 5, 10) or the native menu's Settings, or `chatoverlay -Recent 10` |
| `hotkey` | `Ctrl+Alt+Shift+O` | `chatoverlay -Hotkey Ctrl+Win+F9`; `none` for no key |
| `consoleHotkey` | `Ctrl+Alt+Shift+Q` | opens the console, or brings it forward when another window covers it; again while it is in front, the panel; `chatoverlay -ConsoleHotkey none` for no key |
| `cutOff` | `true` | `false`: no cut-off rows; the scan for them still runs while `autoContinue` asks, or auto-continue is on for anything, and stops with all off |
| `autoStart` | `true` on Windows, `false` on macOS | with every new shell and VS Code window; `"vscode"`: with every VS Code window, never a shell; `chatoverlay -AutoStart on\|off\|vscode`, or **Chat Manager: Overlay: start by itself...** in VS Code's command palette |
| `usageView` | `lines` | macOS and `-Print`: `bars` for a bar and reset countdown per window; `chatoverlay -UsageView bars`. The Windows panel draws a gauge, its figures on its card, whatever this says |
| `liveUsage` | `true`, `false` on macOS | `chatoverlay -LiveUsage off` |
| `copilotUsage` | `true` | `chatoverlay -CopilotUsage off`: no Copilot line, and `gh` never run for it |
| `codexUsage` | `true` | `chatoverlay -CodexUsage off`: Codex's line only from its rollouts, and `codex app-server` never started for it |
| `antigravityUsage` | `true` | `chatoverlay -AntigravityUsage off`: no Antigravity line, and `agy` never run for usage; a queued Antigravity job is then never held for a used-up week |
| `serviceStatus` | `true` | Windows: the overlay asks status.claude.com (and status.openai.com with Codex installed) about every 2 minutes and shows a badge when a component chatq runs is not operational ([the badge](#a-service-incident-badge)). `chatoverlay -ServiceStatus off`: nothing is asked. Read from the file at start and whenever it changes, so the switch needs no restart |
| `panel` | `native` | Ignored on Windows since 0.12.0, where the panel is `chatq-overlay.exe` alone ([the panel and host in Rust](#the-overlay)); macOS has no choice either. Still read from the file as before: `ps` is logged once a version as ignored |
| `host` | `rust` on Windows, `ps` elsewhere | Windows: always the Rust host, `chatq-overlay.exe --host`; `ps` and `shadow` in the file are ignored there, with one line in `data/logs/overlay.log` a version. macOS: `ps`, PowerShell's host, the only one; anything else reads as the default |
| `hostCheck` | `false` | With the Rust host: a PowerShell checker runs beside it (about 130 MB) and its look is compared with the host's, logged to `data/logs/overlay-check.log`. Read at start. `chatoverlay -HostCheck on` |
| `stepPowerShell` | none | the full path to a `pwsh.exe` not on the PATH, for the host's one-minute PowerShell steps; without it, pwsh on the PATH or in its standard install, else Windows PowerShell 5.1 |
| `usageSeconds` | 300 | how often usage is asked while a chat works - Codex's while Codex works (three times that while idle, and for Copilot and Antigravity); 60 at least |
| `memoryWarn` | 95 | 0–99; the percent of Windows' commit limit in use at which the panel and the tray say memory runs short ([it says so](#the-overlay)); 0 for never (the status box's percent is still read, and shows above 85) |
| `leakGB` | 2 | 0–64, parts of a GB too; how much one process grows in 10 minutes before the panel and the tray say it keeps growing, memory low or not ([it says so](#the-overlay)); 0 for never |
| `restartMB` | 300 (macOS's PowerShell host; the Rust host's, Windows, is 100 unless set) | 0–4096; the overlay's own private MB (after a compaction, for PowerShell's host) at which it starts again, given 50 MB over where the run settled and an hour up, and held 10 minutes at most by something under way ([it says so](#the-overlay)); 0 for never |
| `diskWarnGB` | 5 | 0–100000, parts of a GB too; the free space on the drive `data/` is on under which the host pages the phone that the disk is low (the Rust host, Windows; [it says so](#the-overlay)); 0 for never. Read from the file every 10 seconds; not in the snapshot or the settings windows |
| `diskUrgentGB` | 1 | as `diskWarnGB`, for the urgent page: the drive is nearly full and the overlay's files cannot be saved; 0 for never |
| `askAutoSeconds` | 0 | 0–3600; the cut-off ask left unanswered this many seconds continues the chats by itself ([When the limit is over](#when-the-limit-is-over)); 0 for never |

- **Only Claude chats get live rows.** Codex and Copilot write nothing that says a
  chat is open or working, so theirs show only as queued prompts.
- **A full screen app or a presentation** hides it on Windows until it
  ends ([it steps aside](#the-overlay)); a game Windows does not report as
  full screen draws over it, as it does over anything.
- **macOS** (untested): a floating panel and a `CQ` menu bar item, with no
  hotkey, no bar of buttons, no stretching into Recent and no collapsed
  view; the menu has
  Unlock, Hide, Move, **Auto-continue cut-off chats** and Quit - and, at
  its top while the overlay asks
  about the chats the limit cut off, **Continue N cut-off chats** and
  **Leave them**, with a notification once per ask; a cut-off row says what
  auto-continue does with it - and `-Theme`, `-Opacity`, `-Rows`,
  `-Compact` and `-Refresh` apply there too; `-Width` from its next start.
  A row is a dot, its newest prompt under it, with no tile or clock. A
  terminal's chat has `>_` before its title, and one a queued prompt
  runs in a hollow play triangle; there is no Recent list,
  no open chip, no card and no unread dot. Live usage
  reads the login from the keychain there, and the first read by another
  program asks for your password, so it stays off until
  `chatoverlay -LiveUsage on`.
- **Linux:** `chatoverlay -Print`.

## The console

`chatconsole` - or the console button on the overlay's bar, **Open console**
in the tray menu, or **Ctrl+Alt+Shift+Q** - turns the overlay's panel into
chatq's console, in the panel's own place: it grows from the panel's top-right
corner, its right edge and top where the panel's were, to the size it was last
left - 980 x 680 the first time - and stays on the panel's screen. It is the
overlay's own window, so `chatconsole` starts the overlay if that is not
running. With the native panel (**The panel in Rust**, under
[The overlay](#the-overlay)), the console is the overlay's own program run
again as a console (`chatq-overlay.exe --console`), with no PowerShell window
behind it; the overlay starts it each time the console is asked for, and it
ends as the console goes back to the panel. Its window is up in about 0.3 s
cold and 0.2 s warm, and it holds about 8 MB while open (measured 2026-12-01
on the build that made it the default; the WPF console it replaced took 2.1
to 2.2 s and about 262 MB). A job button or a send that the console does not
write itself still starts Windows PowerShell behind it, about 2 s. The panel
hides once the console shows. If the console cannot start, the overlay says
so (a balloon and a line in `overlay.log`, "the console could not start -
data/logs/overlay-console.log says why") after one more try, and starts nothing
in its place: there is no older console to fall back to, and
`CHATQ_CONSOLE`, which once chose between them, is no longer read (a leftover
one does nothing, and you can delete it). It shows the usage the overlay last read and asks for none itself.
While it is the console it is an ordinary window: it takes the
keyboard, has a taskbar button and a place in Alt+Tab, and is not kept on top,
so other windows can cover it and files can be dragged in from Explorer. Its
header moves it - press anywhere on it but its controls and drag - and the
grip at its bottom-right corner resizes it; its size stays as it is
until you drag its border - there is no Maximize and a double-click on the
header does nothing. The button that goes back to the panel carries a
restore mark, two squares stacked. The header has the panel's opacity
slider too, with no words beside it (its tooltip names it), the same setting as the panel's box, and the console follows the
panel's **Theme** (Dark, Light or System, chosen in the panel's menu: the
console has no picker of its own), so it opens at the panel's opacity and
look, and a change made in either is the other's. A console state saved
maximized (by the old WPF console) opens at its normal size. The overlay's bar
of buttons and the open chip stay away meanwhile, and the bar is back with
the panel. 
**Back to the panel:** **Esc**, **Back** (the restore mark and the word) at the header's right, the console
hotkey again while the console is in front, or Alt+F4. The panel comes back
exactly where it was, as wide, with its rows and its fold - to the tray, if it
was hidden there - and what you were writing is kept for next time. On a
console another window covers, the console hotkey brings it forward instead.
The tray's item and `chatconsole` only ever bring it forward, never back to
the panel: a command from a shell can arrive a couple of seconds late. Hide,
collapse, lock, unlock, Move to top right and Quit go back to the panel first,
then do what they say; the panel's own hotkey (Ctrl+Alt+Shift+O) only goes
back. While the folder picker is open over the console, or its header is being
dragged, those wait until it is closed or let go.

**On the left, the chats**, with a search over titles and projects, each drawn
on one line by a smaller tile than the panel's - the tile, with where it runs and its
clock, project and title, what its state says past the tile, the unread dot,
the **delete** bin - on one line, the one picked with an accent bar at its
left. Here they take the click themselves, with no chip: project and title
turn into the open button the moment the pointer is on them and open the
chat as the chip's does, and the bin asks as it does, red for 4 seconds. A
click anywhere else on the row - the tile, the words, the room after a
short title - picks it. The list's groups:
- **Cut off** - the chats the limit or a 529 stopped, each with **Continue**,
  and **Continue all** for every one of them - queued ahead of the prompts
  waiting, whatever **When** says, and continued side by side, up to
  `parallel` at once, in the list's order. While the overlay asks about
  them, the header says so - `Cut off (4) · limit over at 13:00 - 3 can
  continue` - and **Leave them** sits beside **Continue all**. Continue
  there answers the ask for the chats that got a job, so the banner and
  the tray's items go. With [auto-continue](#auto-continue) on, the header
  counts those it will continue (`Cut off (3) · 1 auto-continues`), and
  each of those has **Don't continue** instead - one click, since Continue
  undoes it; the same in the queue, where such a job reads
  `auto-continues 13:01` and its detail says when the limit cut the chat
  off;
- **Open in VS Code** - what the overlay's rows show, with what each is doing;
- **Recent** - the 30 newest Claude and Codex chats from the index, faint as
  in the panel's Recent;
- **+ New chat** - a Claude chat that does not exist yet, in a folder you pick
  (Browse, a recent one, or drop the folder on the box), under a name you give
  it or the prompt's first line.

**On the right, the prompt.** The line above it says which chat it goes to,
in which mode that chat last ran, and in which folder; under it, for a
Claude chat, **Auto-continue after a limit** - **Default (ask)** (or on, or
off, as the switch is), **Always** or **Never** - that chat's own
[auto-continue](#auto-continue) setting, Never also removing a continue
it queued. Type, or paste
anything; **drop files** on the box, or **paste a screenshot** or files copied
in Explorer with **Ctrl+V** - each becomes a chip you can × out, copied into
`data/console/draft/` straight away, so the original can move. Then:
- **When** - **Next** puts it at the front, so it goes next: within seconds,
  or once a slot frees - a job runs beside other chats' jobs, never beside
  one on its own chat. **In turn** behind what is queued; **At**
  13:00 or **In** 2h. When is for Send alone: **Continue** and **Continue
  all** always go ahead of the prompts waiting. It is a list; with its box
  focused, the arrow keys step it without opening it.
- **Mode** and **Model** (**Sandbox** for a Codex chat), two lists on one
  line - as the chat last ran, or one of chatq's modes and
  opus, sonnet, haiku for this one prompt. The line under them says what the
  mode means with nobody there to answer.
- A line saying what **Send** will do - within seconds; once the job running
  now ends; after the limit resets at 13:00; once that chat is idle, if it is
  working in VS Code (looked at every 30 s); that the VS Code window shows the
  reply once it is shown fresh.
- **Send** (with Next) or **Queue**, or **Ctrl+Enter**.

Send makes the same job `chatq` makes, and the watcher runs it the same way:
in the background with `claude -p --resume`, into the chat's own history. A
chat open idle in a VS Code tab has the run take the tab's place with its
live view, and comes back up to date as the run ends; open anywhere else,
it shows the reply once that window shows it fresh - the extension does
it, or offers it. A **new chat** runs `claude -p --session-id <id> --name <name>` in
its folder: the id is chosen when it is queued, so a retry after a limit
continues that same chat and never starts a second one. VS Code's chat
list never shows a chat `claude -p` started (**Chats Claude Code hides**,
in the next section), so a window on that folder is only told it started:
the console's **Write to this chat**, or `claude --resume <id>` in a
terminal, reaches it, and the overlay's open chip offers the terminal.
Until its first run has made it, the console says so rather than sending
to it. From a shell, `chatq -New <folder> [<name>]` queues the same job
([A new chat](#a-new-chat)).

**Below, the queue** - the jobs still to go and those that ended in the last
day, each saying where it stands (`sends 13:01`, `after #9`, `running since
12:04`, `running since 12:04, with Ultracode, at effort max`, `waits for a
background command (since 14:02)`, `needs you - Edit denied`, `done
12:10`). Pick one for its outcome, the reply, its last states, and what can
be done to it now:
- waiting - **Try now** (stop waiting for a reset), **First**, **Remove**,
  the bin (twice, to be sure: the first click turns it red with **sure?**
  beside it for 5 s, and the status line says so; a click in that time
  removes the job - its prompt and files, never the chat - and after it,
  it is back to the bin. The second half of a double-click is no
  answer, and says so. **Delete** in the queue list does the same to the
  job the keys stand on, picking it first), and its prompt, editable until it sends; for a
  Claude chat, its **Mode** and **Model** as lists, the same as under the
  prompt box - a pick changes them for this job before it sends;
- running - **Cancel**, and for a Claude chat **Watch in VS Code**, which
  opens the run's [live view](#a-queued-run-takes-the-tabs-place) in its
  window as the overlay's chip does;
- ended - **Requeue** (as "continue" if its prompt already reached the chat),
  **Remove**, **Log** for everything the run did;
- waiting or ended, for a Claude chat that has a transcript - **Open in VS
  Code**, which opens it in its window as the overlay's open chip does;
- and **Write to this chat**, to pick its chat for the next prompt.

An answer to the overlay's ask that comes after the cut-off chats changed -
from the tray, say - does nothing; the console redraws the list and its
status line says `the chats changed - here they are now`.

The console's size, recent folders, and the draft -
the chat, the text, the files, the choices - are kept in
`data/console-state.json`, so a restart loses nothing; where it opens comes
from the panel. The size is kept in the screen's units, not its pixels, so a
console sized on a 150% monitor holds as much on a 100% one. Windows only
for now; on macOS `chatq`, `chatqlist` and `chatqrm` do the same from a
shell.

## Chats open in VS Code, and the extension

The panel shows one chat, but each VS Code window keeps a `claude` process alive
for every chat opened in it, and clicking one switches back to that process
rather than re-reading the transcript. The side bar also keeps each chat's
messages in its own page, and picking a chat again from its history shows
that copy - even once the process is gone. So a chat still alive in a window
won't show what chatq ran until the window shows it anew — the run *is* in the
transcript.

- **The chat is busy** (you are typing in it, or Claude's own auto-continue is
  running it): chatq waits, checking every 5 minutes. So it does while the
  chat's own process has an agent or a workflow out, or a background
  command running ([When it sends](#when-it-sends)).
- **The chat is idle in a tab of a window with the extension:** the run
  takes the tab's place. The window closes the tab - Claude Code ends that
  process itself - and shows the run's live view there; as the run ends,
  the chat comes back in its place, loaded from disk
  ([below](#a-queued-run-takes-the-tabs-place)).
- **The chat is idle anywhere else** - the side bar, a tab that could not
  be told apart, a window with no extension or the handover off: it runs
  beside it, and asks that window to show the chat fresh — or shows it by
  itself (below). The old idle process is ended by **Show it**, which the
  window runs by itself for a chat it has open, and only once the chat's
  tab is closed, so the next message starts from the transcript on disk.
  The run's end never ends it. With `"liveIdle": "stop"` in
  `data/config.json` it is ended before the run instead - after the
  handover was asked, and only if it is still there.

Nothing outside VS Code can show a chat in a window: the window reload and
the Claude Code extension's own command for opening a chat by its id run
from inside an extension only. **Chat Session Agent Mk.5**,
the Marketplace extension that also installs the scripts
([Install](#install)), is that extension; `extension/` is its source. It also starts
[the overlay](#the-overlay) as a window opens. Without it the terminal
commands work as ever, and only this part is missing.

It replaces the one that used to be copied into `~/.vscode/extensions/` by
hand, `phal40lax78.chat-manager-reload`. While that one is still installed
the new one leaves every request to it - both would act, and a window would
reload twice - and offers to uninstall it; a window reload finishes the move.

**After a queued run into a chat the window still holds** - one that ran
beside it, with no handover - the window is
asked to **show that chat fresh**. The request names the chat, so it goes to
the window whose Claude process held it, wherever that window's folder is;
failing that, to the window on the job's folder. The chat opens in an
editor tab of its own, loaded from disk; terminals, editors, other chats and
other extensions keep running. If the chat already has a tab, that tab only
comes forward with the old view, so it is closed and opened again - only
when it is certainly that chat's tab: the one Claude Code brings forward
for the chat's id, labelled with the chat's title, or with the title as
Claude shortens it on a tab (the first 24 characters and `…` once it is
over 25). A chat with no title is never certain, since every such tab
reads "Claude Code"; and where nothing new came forward - the tab in front
was in front already - neither is a label another Claude tab shares, or
another chat of the folder would carry, open or not - two chats whose
titles begin alike - since closing the wrong tab would cut off the other
chat. Nor is a chat that began to work meanwhile. If it is not certain,
the tab and its process are left as they are, and you are told to close
the tab and open the chat again. Where the window had the
chat outside its tabs - in the side bar - it says that copy is stale now
and can be closed. The tab's group is unlocked as the chip's is.

**It shows the chat by itself** while the run's word on it is at most 20
seconds old, in two cases:
- **The chat is open here on an idle process** — its tab, or the side bar:
  the window does **Show it** (below) as if you had clicked it, at the PC or
  not, and whatever other chats do, since it touches that chat alone. Left
  stale, the tab would fork the chat: a message typed into it goes on from
  the tab's own memory, and the run's turn stays on a branch that tab never
  shows.
- **You are away** — nobody has used the PC for `quietMinutes` (5, the same
  clock that decides whether the phone gets an alert) — and the window is on
  exactly that folder. A chat nothing holds by then opens in a tab, whatever
  other chats do; where only a reload shows it, it reloads only while no
  other chat in the folder is working or was written in that time.

So you come back to a window that already shows the run. It asks instead:
- at the PC, for a chat no process here holds — you may be typing in that
  very window; an idle clock that cannot be read, or `quietMinutes` 0,
  counts as at the PC;
- in a window with more than one folder, or opened on a parent folder — only
  the chat's own folder was judged;
- before a reload, after a chat in the folder was written in the last
  `quietMinutes` — someone may be driving it from the phone, which the idle
  clock never sees.

Asking, it offers **Show it**. The click checks the chats again, right then
- a line in the status bar says so while it runs - and **closes before it
ends anything**. The check only judges. For a chat open here on an idle
process, the chat's own tab is brought forward by its id and closed, and
Claude Code ends that process itself as its tab goes. A process still
there 8 seconds later is ended then - only one of this window's, started
before the click. Then the chat opens again in the tab's place, loaded from
disk. It used to end the process first and look for the tab after: Claude
Code let go of the tab the moment its process died, the open made a second
tab, and the old one stayed, reading *Claude Code process exited with code
1*. A tab it cannot be sure of is now left open with its process under it,
and nothing is ended. Where the chat had no tab here - it was in the side
bar - a new tab comes up, and the side bar's copy is said to be stale.
After VS Code restarts its extensions (**Developer: Restart Extension
Host**, or **Restart Extensions** after an update) Claude Code reopens the
tabs it lost by itself, and such a tab looks the same as the new one. Most
come back within 5 to 10 seconds; one behind other tabs comes back only
once you select it, and one whose chat is busy elsewhere is tried again
every minute or so. So for 30 seconds after a restart a new tab ends
nothing, and the notice says to close the side bar's copy if there is one.
A tab Claude Code reopens later than that is not caught. A restart is told
from a reload as Claude Code tells it - the window's session id is the
same as at the last start.
Where the old process could not be ended, only a reload shows the run, and
it offers **Reload**. If the chat itself was still working as the run
ended, or the check finds it working, it warns instead, with **Reload
anyway** for once that finishes; where only a reload would show the run,
another chat in the folder working gets the same warning - a reload now
would cut it off. A chat open here only closes its own tab, so other
chats' work does not hold it up. If a queued prompt is going into the chat by the time you click, or
goes in while Show it works, its live view opens instead; that run's own
end puts the chat back.

On Windows Show it's checks run in the overlay's exe
(`chatq-overlay.exe --show-it`) with no PowerShell started, and say the
same as PowerShell's. The extension's output has one line per check,
`Show it check: native` or `Show it check: PowerShell (<why>)`: PowerShell
runs where the exe is not there, cannot answer before it ended anything
(it exits 2 on an argument it cannot read, or a process list it cannot
get), or is from before this check (exit 101, remembered until VS Code's
extension host restarts). A check that ended a process and then failed is
not run again. When `taskkill` cannot end the process and it is still
running, the check says `kept` and the log `could not end idle chat
process`, where PowerShell said `ended`.

| | |
|---|---|
| `CHATQ_SHOWIT=ps` | every Show it check runs in PowerShell, as before 1.3.29. Read from VS Code's own environment when its extension host starts, so it takes effect only after VS Code is **restarted** with it set; `CHATQ_SHOWIT` unset, or any other value, is the native check |

**Never ended:** only a VS Code window's `claude` is ever ended - its entry in
`~/.claude/sessions/` says `claude-vscode` and its parent process is
`Code.exe` - and never one busy, waiting, or with a workflow or background
agent in flight. Whose that work is comes from the transcript, where every
record names its writer: a workflow the window's own chat started holds it,
even one started while a queued run went on; one a finished queued run
(`claude -p`) left behind died with that run and holds nothing. A chat a
terminal's `claude` holds is not shown in VS Code at all, since that would
make two writers; the alert and the window say to type in the terminal. Nor
is one a queued prompt or any `claude -p` is going into right now. Never
before its tab is closed, where it has one here: Show it closes first, and
the end of a queued run ends nothing any more, away or not. Ending a
process, or closing its tab, ends the background shells it runs too - a dev
server a chat started goes with it. The handover leaves the tab of a chat
with one running under its process - on Windows, where they can be
counted.

**Never beside a run:** after a request to show a chat, the next queued run
into it waits 30 seconds while the window shows it, and so does the next
run after one that took the chat's tab, while the window puts the chat
back. And a window that opened the chat while a run went into it - loaded
part way through - gets the same Show it after the run as one that held it
from before.

`chatManager.showFresh: false`, or no Claude Code extension, brings back
0.5.0's window reload. `chatManager.autoReloadAfterRun: false` makes it
always ask. `chatManager.watchRuns: false` turns the handover off in one
window, and `"handover": false` at the top of `data/config.json` for every
window ([below](#a-queued-run-takes-the-tabs-place)). A window opened after the run already shows it, and neither asks
nor acts. `chatManager.keepSessionSettings: false` stops Ultracode and a
session-only level being carried into a chat chatq opens again, and puts
the `/effort` to send in its input box instead. The overlay's [open chip](#the-overlay) asks through a file of its
own, `data/open-request`, and never falls back to a reload, whatever
`showFresh` says: it gets a tab, or the tab already showing the chat, and
nothing for a chat working outside the tabs; with no Claude Code extension
the window says it cannot open the chat there. The one exception is a chat
whose **Show it** that window offered after a run and nobody took - **Not
now**, or the notice left alone: its tab still shows the chat from before
the run, so while that tab's process still idles in the window the chip
goes Show it's way, closing the tab and opening the chat again from disk.
Where Show it would ask to reload instead - the chat working by then, or
its check failing - the chip opens as ever. The window forgets such an
offer as it reloads, as Show it runs, as a run takes the chat's tab, when
a newer run's request for the chat comes, or when the chip finds no
process holding the chat (its tab closed) or one working in it (typed
into since, so a reopen would show the same). Where no window can be
told apart, as on a Mac, the chip opens as ever. Once the chip has gone
Show it's way, that run's notice still in the notification centre does
nothing more if its **Show it** is clicked. Two
requests inside one of the window's 2-second looks - a delete right after
a queued run, two clicks of the chip - are both acted on: each file holds
the newest request, whole, and the few written in the minute before it,
and each window remembers the last ids it took. An extension older than
this reads the newest alone, as it always did; the first look after
updating from one takes what the file carries up to the last request
that one took as seen, so nothing it acted on is asked again. A command the extension
runs for any of these - an open, a tab closed, a reload - is given 15
seconds; one that never answers is logged under **Chat Manager: Show log**
and taken as failed, and the next show still runs.

**Chats Claude Code hides.** Claude Code leaves a chat out of its session
lists - the side bar's history, and `claude --resume`'s - when it takes it
for one an SDK started: when the first `entrypoint` in its transcript's
first 64 KB, or with none there the last one in its last 64 KB, is
`sdk-cli`, `sdk-ts` or `sdk-py`. Nor will it open such a chat in a tab:
asked to, it starts a blank chat. chatq's runs are `claude -p`, which
stamps `sdk-cli`, so a chat whose first prompt was a pasted screenshot -
64 KB with no entrypoint in it - fell out of the list after one queued
prompt or phone reply. It is mended as the run ends, and again as the
chip, **Open chat...** or **Show it** opens it: one line goes at its end,
`{"type":"chatq-listed","entrypoint":"claude-vscode","sessionId":...}`, a
type Claude Code's loaders pass over, as Claude Code's own rename adds a
line there. The file keeps its write time. Not while a process is busy or
waiting in the chat, as its entry in `~/.claude/sessions/` says; nor where
the line cannot be written. Either way the window says so rather than open
a blank tab. A chat hidden before 0.8.1, or by a watcher that died
mid-run, and neither run into nor opened since: `chatclean` lists it
again, and every other such Claude chat with it. A chat whose first
records say an SDK started it - every one **+ New chat** made, or your
own `claude -p` - can never be listed; instead of a blank tab, the window
offers it in a terminal, `claude --resume <id>`, once it checks nothing
else runs the chat by then.

**Chat Manager: Open chat...** in the command palette does what the chip
does, without the overlay. It lists this window's Claude chats - the
transcripts in its folders' project folders under `~/.claude/projects/`
(or `CLAUDE_CONFIG_DIR`), newest first, 200 at most - each by its title as
Claude would give it: a rename, else Claude's own title, else the first
prompt typed. A rename or a title is looked for in a transcript's last
256 KB, and where that holds none, in its first 256 KB too, as `chatfind`'s
index does - so a long chat renamed early keeps its name. Beside each, how
long ago it was written and what runs it, from `~/.claude/sessions/`:
**open** in VS Code, **working**, **in a terminal**, or **a queued prompt
running**; in a window of several folders, the folder too. Side
transcripts and empty ones are left out. On Windows each process those
entries name is looked at too, in one PowerShell for all of them, beside
the titles' reads: an entry whose pid is now some other process's - a
claude that crashed, its pid handed on - runs nothing, so its chat reads
closed; and a panel's process says its window, by its parent, the window's
extension host, as for the chip - **open in this window**, **working in
another window**. The list comes up at once; titles not read within a
quarter of a second show the chat's id and are filled in as they come, and
titles are kept until a file changes. A `$(` in a title shows as typed,
never as an icon. Picked, what runs the chat is read again, then:
- **in a terminal**: not opened - type there, or close it first;
- **a queued prompt running** - chatq's, from its handover to its end:
  its [live view](#a-queued-run-takes-the-tabs-place) opens instead. Any
  other print-mode run, someone's own `claude -p`: not opened, since a
  second copy would start mid-run; open it once that run finishes. A
  print-mode run is told by its registry entry's SDK `entrypoint`
  (`sdk-cli`), since Claude Code registers it as `interactive`;
- **working**: only its one tab here is brought forward. With none, it is
  not opened here, since a second copy would start mid-answer. Working in
  another window, it is handed to that window through `data/open-request`,
  as the chip hands one: there its tab comes forward, or that window says
  it works outside its tabs. Switch to it yourself - one window cannot
  raise another. Working in this window's side bar, or where that cannot
  be told, it is refused: open it once it finishes;
- **open** and idle, with its one tab here: that tab comes forward. With
  none, it is open elsewhere, and a second copy here would answer on its
  own, so it asks first - **Open here too** or **Cancel**, and where it is
  open in another window, **Show it there** first, which hands it to that
  window as above. Gone from that window by the time you answer - to this
  window's side bar, say - Show it there does nothing and says so, since a
  second copy here was not asked for; closed meanwhile, so nothing holds it
  any more, it opens here from disk, as a closed chat does, that being the
  only place left to show it;
- **closed**: a new tab, loaded from disk.

Its one tab here is one Claude tab of its label, as for the chip, and only
while no other chat of its folder would carry that label - the same title,
or the same first 24 characters, open or not. Otherwise that tab may be the
other chat's, so the chat counts as having no tab here: working, it is
refused; idle, it asks. Renaming one of the two tells them apart. The
chats looked at are the newest 200 of each of the window's folders and of
the chat's own, and a look not done in 1.5 seconds counts as shared. What
runs the chat is read once more after **Open here too**, which may sit
unanswered for minutes, and again right before the open, which may wait
behind another show: a chat that began to work, or that a terminal took,
meanwhile is refused as it would have been at once, and one a queued
prompt took opens its live view.
The tab's group is unlocked as the chip's is, and the log says what was
picked and how it ended. Off Windows no process is looked at: the
registry's word stands, and a chat open elsewhere is asked about with no
**Show it there**.

The Claude Code extension also opens a chat from a
`vscode://anthropic.claude-code/open?session=<id>` link, but VS Code asks
before letting an outside program open one - a dialog on every run - so chatq
goes through this extension instead.

**After a delete or an archive in its folder,** *that* window — matched by
its workspace folder — offers a **Reload** button, as before. A window
that had a deleted chat as a tab closes it first, and an offer in that
window says so ([A deleted chat's tab](#a-deleted-chats-tab)); a reload
asked for meanwhile, by a newer request, waits for the close. If a chat in the project was still working when the delete ran
([what counts](#reloading-safely)), it warns instead: *A chat in this workspace
is still working, and reloading now would cut it off*, with **Reload anyway**.
`chatManager.folder` points it elsewhere if the script does not live in
`~/Tools/Chat-Session-Agent-Mk5` (a per-PC setting: Settings Sync leaves
it out); `chatManager.autoReload` skips the question
after a delete — never while a chat is working, and never after a queued run
or a new chat, which have rules of their own. The old extension's
`chatManagerReload.*` settings are still read where the new ones are unset,
its `signalFile` standing in for the folder.

A new chat a queued run started is only said: the window on its folder names
it, and offers no reload - Claude Code's list leaves out a chat `claude -p`
started, so a reload would cut off what works there and show nothing
(**Chats Claude Code hides**, above).

**Every reload looks at the window's chats first.** The script's word on a
request is of one folder, given as the request went out; a reload ends
every chat of the window, whatever its folder, and one may have begun
since. So right before a reload the window takes by itself - after a delete
with `autoReload`, or after a queued run - and before a plain **Reload**
you click, the window asks the script which of its own chats work (below).
One working, and it says which and asks, with **Reload anyway**. A look
that fails stops a reload the window would take by itself, and lets one you
clicked go ahead. **Reload anyway**, the answer to a warning, is taken as
it is within a minute; clicked later - the warning is no dialog, and can
wait for hours - the window's chats are looked at again, and a chat the
warning did not name that is working by then is asked about first.

**A reload asked for shows on the overlay too.** VS Code's notice slides
into the notification centre after a few seconds, easy to miss. So while
any of chatq's reload questions is unanswered in a window, the overlay
(Windows) has a dim line in the strip above the panel, its card saying **RELOAD?** and
*projA needs a reload - "Old chat" deleted - the chat list still shows
it*, then the notice's own words, which its tooltip has too. Rest on it and the chip offers,
beside the line,
**reload** - **reload anyway** where the notice's button is that - which
is the notice's button, clicked, with the same checks; and **later**,
which takes it off the overlay and leaves the notice to answer in VS
Code. The window reads the answer within 2 s. Left unanswered, the
line goes by itself 30 s after it came, as **later** would, the
notice still waiting in VS Code. VS Code cannot take a
notice down, so one answered from the overlay stays up; its button still
does what it says. Answered in VS Code, the
line goes at the next look. Collapsed, the panel counts it (`1 reload
asked`), and so does the tray's tooltip; `chatoverlay -Print` and the
macOS panel show it as a line, with no chip. The window lists its
questions in `data/reload-pending/<its extension host's pid>.json` and
reads the answer from `data/reload-answer/`; a file a crashed window
left is dropped some 10 s after its process goes.

**Tabs with no process show on the overlay too.** A Claude tab a reload
brought back can have no `claude` process behind it, so the Claude
registry the overlay reads does not list it, and its chat sat in Recent
as if closed. So each window lists its Claude tabs in
`data/open-tabs/<its extension host's pid>.json` - `{v:1, pid, started,
window, folders, tabs:[{sessionId, cwd, label}]}`, `folders` being the
window's workspace folders - and the overlay, reading it
every 2 s, gives each tab whose chat no process holds an idle row of its
own, on the phone board too. A tab carries no session id, only its
label, so a tab is listed only when no other Claude tab of the window
has its label and exactly one chat among each workspace folder's 200
newest gives it: an untitled `Claude Code` tab, two of one label, and a
label two chats would give are left out. The window looks 2 s after
activation and after the tabs change, and every 30 s besides, since a
chat's title can come after its tab's label; it writes only when the
list changed, and removes the file when the window has neither a
workspace folder nor a listed tab, and as the window closes (a window
with a folder and no tab keeps its file, `tabs` empty). A look that cannot read the chats within 1.5 s leaves the
file as it was and looks again 2 s on, with what it read kept; late
again, it waits for the 30 s look. Activation also clears the files of
windows that are gone, as the overlay does, some 10 s on, for any whose
process is gone or was started again since. A chatq job's watch tab
(the one with **Log** and **Open chat**) is listed the same way once the
job has ended, by the job's own chat id and under the tab's title: the
run's process goes with its end, so the chat used to drop to Recent
while its tab was still open. The row stays until you close the watch
tab, and says how the job ended in place of "idle" ("done 5m",
"failed"). The window's entry for it carries the job's provider, id,
state, title and end time (`provider`, `job`, `state`, `title`,
`endedAt`). A Codex job's watch tab gives its chat a row the same way,
titled with the job's title; opening that row brings the watch tab
forward, and it cannot be deleted from the overlay nor is it on the
phone board, since chatq has no Codex chat to open or delete. While a
job is queued or running only its job row shows. These rows act on
nothing a process would: auto-continue, the unread dot and the background count never
look at them.

**When chatq itself updates.** A new version of the extension runs in a
window only after that window reloads - and a reload ends every `claude`
process the Claude extension started there: a turn in flight, a permission
prompt waiting, a workflow or a background agent, in every Claude tab of
the window, and a Claude session driving other agents loses them all. So the version still running
watches for the new one - VS Code's own event, and its list of installed
extensions (`~/.vscode/extensions/extensions.json`) changing, which also
tells the same version installed again - and says so once per install:

- **Nothing working here:** *Chat Session Agent Mk.5 0.9.0
  is installed - reload the window to load it*, with **Reload the window** and
  **Later**. The chats are looked at again as you click, since the notice
  may have waited for hours; one working by then gets the question below.
- **Chats working here:** *... Loading it reloads this window, which stops
  the 2 chats working here: "Refactor the parser" and "Nightly build"
  (background work running)*, with **Reload when they're idle**, **Reload
  now** and **Later**.

**Reload when they're idle** puts *Chat Manager: reloads when 2 chats are
idle* in the status bar - a click there cancels it - and looks again every
25 seconds. Once every chat of the window has been idle for a minute
straight, and no queued prompt is going into one of them - a chatq job
running counts even into a chat no process of the window holds any more,
and so does any `claude -p` going into a chat whose idle process here
chatq ended, or whose tab a queued run's handover closed (noted in
`data/idle-ended.json` for seven days, and while that window lives) -
it reads the Claude registry once more, and then reloads the window
(**Developer: Reload Window**), which loads the new version; terminals
survive it. Not **Developer: Restart Extension Host**: that starts the
extensions again from the ones VS Code already had, and a version
installed from the command line never loads through it. A window that
came back up that way, older than the version installed, gets the same
notice about five seconds after it starts (not in a VS Code profile
other than the default one). A reload that
fails is said, with **Try again**. The wait is kept in memory only: a
window closed meanwhile does nothing. **Later** does nothing, and the same
install is not said again; the next reload loads it. VS Code's own
**Restart Extensions** button, in the Extensions view, asks nothing - it
is VS Code's, not chatq's. If the tool folder's scripts are older than
0.9.0 (a git checkout, say), the chats cannot be looked at: the log and
the status bar say so. A reload that goes ahead under working chats -
**Reload now**, say - leaves the last look's note behind, and the overlay
then offers to continue what it cut off
([When a reload cut chats off](#when-a-reload-cut-chats-off)).

A chat is this window's when its `claude` process runs under this window's
extension host, the process a reload ends - its parents, read from one
Windows process list, lead there - and working when it is busy, waiting on
a prompt, has a workflow or background agent it started still out, has a
queued prompt or any `claude -p` going into it, or had a turn written to
its transcript in the last minute - named *(written in the last minute)*
in the notice: the judgement chatq makes of a folder before
it calls a reload safe ([Reloading safely](#reloading-safely)), made of
one window. A background shell still does not count - it is as often a
server that never ends. Off Windows the parents cannot be read, and every
VS Code chat counts as this window's, other windows' too, so a reload
there waits on them as well.

### A queued run takes the tab's place

A chat open idle in a VS Code tab cannot be sent a prompt from outside:
Claude Code's command that opens a chat by its id only fills in a new
tab's input, and a tab already open refuses it. So a run into such a chat
went in beside the tab, out of sight - nothing showed it going, and a
message typed into the tab meanwhile forked the chat. Now the run takes
the tab's place.

As a job starts into a chat idle in a tab of a window with the extension,
the watcher asks that window - through `data/run-states/<jobId>.json`, and
the one slot `data/run-state` older windows read - to hand the tab
over, and waits 3 seconds for its answer in `data/run-ack/`. The window
opens the run's live view in the tab's group, then closes the chat's tab;
Claude Code ends that process itself, and the watcher gives it 15 seconds
to leave before the run goes in (`watcher.log`: `handover 7dcbfa13: tab
closed after 2.1 s`). Nothing is killed. When the run ends - done, needs
input, failed, cancelled, back in the queue at the limit or after a 529 -
the live view turns back into the chat's tab, loaded from disk: at once
while the view is the tab in front, or nobody is at the PC; otherwise the
view shows how it ended, with **Open chat**. A live view you closed
meanwhile: away, the chat opens again where its tab was; at the PC, the
window asks. Away is judged as the run ends, not as it starts: a prompt
queued for the night opens its chat again by itself only if nobody has
come back by the time it is done.

- **The tab in front of you too.** Since 1.6.10 a chat's tab in front of
  a focused window is closed like any other: a window left focused cannot
  tell you at the PC from nobody there, and a prompt queued from the phone
  waited behind it until someone moved the mouse. A draft typed into the
  tab goes with it. A window not yet reloaded to this version still
  waits for you to leave the tab, and its job reads `waits for you to
  leave its tab`.
- **Never a chat mid-turn.** A job whose chat is working in its tab as
  the run would start waits, reads `waits for its chat's turn to end`,
  and looks again after a minute, then 2, then every 5; the window asks
  the watcher to look again as the turn ends. It counts toward the 2-hour
  alert and the 24-hour give-up as a busy chat does.
- **A Codex chat VS Code's Codex extension holds.** Once you open a Codex
  chat in the Codex sidebar, the extension keeps it until that window is
  reloaded, and codex refuses a run on it at once. The job goes back in
  the queue, its try not counted, and reads `held by VS Code's Codex
  extension - reload its window`; one alert says so. It looks again after
  a minute, then 2, then every 5, with the same 2-hour alert and 24-hour
  give-up. Reload the window and it goes in within 5 minutes.
- **An Antigravity chat another agy has open.** A chat an interactive
  `agy` (or any other agy process) has open holds its presence lock; the
  job is not started, stays in the queue with its try not counted, and
  reads `open in another Antigravity session - close it there`; one alert
  says so. The same 1, 2, then 5-minute looks, 2-hour alert and 24-hour
  give-up ("an open Antigravity session held it for 24 h"). Close that
  session and it goes in within 5 minutes.
- **Never a tab it cannot be sure of.** The tab is found by its label, as
  the chip finds one: opening the chat by its id where it has no tab here
  would start a second process on it mid-run. A chat of no title, two
  tabs of one label, or a label another chat of the folder would carry:
  the run goes in beside the tab, its live view opens beside it, and the
  window says the old view is stale - do not type there until the run
  ends.
- **A tab behind others in its group** is closed with no live view put
  over what you were looking at; a notice says so, with **Watch**.
- **A chat with a background command running** under its process - a dev
  server - keeps its tab, since closing it would end the server. The run
  waits for the command 20 minutes at most, then goes in beside the tab,
  with the same stale warning ([When it sends](#when-it-sends)).
- **Off:** `chatManager.watchRuns: false` in one window, or `"handover":
  false` at the top of `data/config.json` for every window. The run goes
  in beside the tab, its live view beside it, and the old view is said to
  be stale. An extension older than this one does not answer; after 3
  seconds the run goes in beside the tab, as it always did.
- **Beside a view of the chat, the alert says so.** Whenever the run goes
  in with the chat still open - beside a tab, in the side bar, in a
  window with no extension, or in a terminal - the `started` alert ends
  `open in VS Code: do not type in it until done` (`open in a terminal
  too: do not type there until done`). A message typed there starts a
  second agent on the chat, working on the same files. A tab the
  handover closed leaves nothing to type in, and the alert says nothing.

**The live view** is an editor tab of its own, `▶ #15 <title>` - a tick
once it is done, a square once it stopped otherwise - that follows the
run's log, `data/logs/<id>.jsonl`, as it is written:
- a header: `#15`, the chat's title, how long it has run and when it last
  wrote, `Ultracode` and `effort max` for a run started with them, and
  the prompt's first lines - or
  `continue (after the limit)`;
- Claude's text; each tool with what it was given - a command's first
  line, the file, the pattern - and a clock while it runs; results cut to
  3 lines; a subagent's rows indented under it; an edit's `+2 -1`; errors
  in the error colour;
- the todo being done, pinned: `Now: run the tests (3/7)`;
- a permission the run asks the phone for: `waits for your answer on the
  phone: Bash, until 14:05`, in the warning colour;
- the end, with **Open chat** - none for Codex, which no Claude tab shows.
  A run back in the queue at the limit says `stopped at the limit - back
  in the queue, continues at 14:05`, and its next run fills the same view.

**Cancel** asks first, in a dialog, and stops the run as the console's
Cancel does; **Log** opens the whole log. It takes VS Code's theme, comes
back after a window reload, and keeps the last 5000 rows - **Log** has the
rest, and the pinned todo stays the latest however far back it came; a
log over 2 MB is read from its last 2 MB, and the header says so.

It opens from: the handover; a status bar item in every window on the
job's folder, `chatq #15 running` (`chatq #9 #11 running` where two of this
window's go side by side) - `chatq #15 waits for your answer`, in
the warning colour, while the phone is asked; **Chat Manager: Watch the
running queued prompt** in the command palette; the overlay's chip on the
chat's row, which reads **watch** then; the console's **Watch in VS
Code**; **Chat Manager: Open chat...** on that chat; and **Show it** on a
chat a run has gone into.

**What could surprise you:**
- **Ultracode and a session-only effort are carried over.** Claude Code
  keeps them only in the chat's process, so a tab chatq closes and opens
  again - the chat put back after a run, Show it, or the live view's
  **Open chat** - is a new process. chatq hands that process both as it
  starts, so the tab comes up with them on, the effort chip saying so,
  and nothing to type; the log says `carried`. A run that ends while
  you are here, with its live view closed or behind other tabs, leaves
  the chat unopened - chatq asks, or the view offers **Open chat** - and
  for 30 minutes the chat takes them however it is opened again: from
  Claude Code's **Session history** or its side bar too, not only from
  chatq's button. Only what that tab's process had comes along: Ultracode switched on before a VS Code restart
  or a Claude Code update, and not since, is gone already and stays so.
  Where they did not go in
  within a minute - a tab only revealed, not started again (one here
  whose process had exited), or a Claude Code that starts claude another
  way - the window then names the `/effort ultracode` or `/effort max` to
  type (Ctrl+Enter with `claudeCode.useCtrlEnterToSend`). A remote window
  (WSL, SSH) starts claude on the other machine, out of chatq's reach, so
  there nothing is carried and the new tab's input box holds that command
  at once, as with `chatManager.keepSessionSettings: false`: press Enter
  there; with both lost, type
  `/effort <level>` after it - typed, it leaves Ultracode on, where the
  tab's effort menu would save a level below max as every new session's
  default. A switch made in the tab's effort menu with no prompt since is
  not seen: Claude Code writes it to the transcript only with the next
  prompt. The queued run itself kept them ([When it
  sends](#when-it-sends)).
- **A draft in a tab behind others** goes with the tab when the handover
  closes it. The tab in front of you waits; one behind it does not.
- **A chat opened again mid-run** from Claude Code's own session list
  loads part way through the run. As the run ends, the window shows it
  fresh through Show it rather than opening a second tab.
- **A run beside a tab** leaves that tab stale until the run ends, and
  the warning comes once a run - a job run again after the limit is
  warned about again.
- **A live view VS Code keeps but never shows again** - a tab behind
  others after a window reload - holds the chat's put-back until it is
  shown or closed, for 10 minutes at most from when the window sees the
  run ended. Then the chat is put back as for a closed view: opened where
  its tab was if nobody is at the PC, else asked. The tab, shown later,
  says how the run ended.
- **No extension, or the handover off or failed:** the end of a run no
  longer ends the tab's process, so with no extension - or with
  `chatManager.autoReloadAfterRun: false`, which only asks - the tab
  stays live and stale until **Show it**.
- **The next run into the same chat** waits 30 seconds after a run that
  took its tab ends, while the window puts the chat back.

## Codex

- A thread is found by its name in `~/.codex/session_index.jsonl`, the name the
  panel shows.
- It is resumed with `codex exec resume <id>` in its own folder and sandbox
  mode, or the one `chatq -Sandbox` / `chatqrun -Sandbox` (the console's
  **Sandbox** list) gave the job: `read-only`, `workspace-write` or
  `danger-full-access`. The network flag goes only with `workspace-write`.
- A chat whose last turn recorded a sandbox no `codex exec` takes - the
  desktop app's `managed`, say - runs in `workspace-write`, and the job's
  history says so. Without that, `codex` would refuse the run at config load.
- **A wider sandbox sticks.** Codex writes the sandbox a run had into the
  chat's next turn, so a job given a wider one than the chat's leaves the
  chat in it, and later jobs for it run there too unless given `-Sandbox`.
  `chatq`, `chatqrun` and the console warn when that happens; nothing undoes it.
- The model and reasoning effort the chat last ran on are shown with the
  pick (`gpt-5.6 at effort medium (as the chat last ran)`) and in the job's
  history. They are shown only: the run is not given the effort, so it
  takes whatever `codex exec resume` picks.
- `codex exec` never asks for approval, so a Codex job ends done or failed, never
  needs-input.

## chatq in Claude Desktop

`chatq.mcpb` is a Desktop Extension that lets Claude in Claude Desktop
(or any MCP client) read what chatq knows. Build it with
`powershell -NoProfile -File native\mcp.ps1` (it writes
`bin\<version>\chatq.mcpb`), then in Desktop open Settings, Extensions,
Install Extension and pick the file. The 'chatq folder' setting is where
chatq is installed, `~\Tools\Chat-Session-Agent-Mk5` unless you changed
it; with no chatq there every tool says so in the chat.

Five tools, all read-only: `chat_board` (what chats are running: project,
title, state, counts), `usage` (each limit's percent and reset),
`find_chats` (words in a chat's title or first and last prompts, newest
first), `queue_list` (open and failed jobs; `all` adds finished ones),
`job_log` (the last entries of a run's log).

- The board and the usage are what the overlay last wrote; with the
  overlay stopped the answer carries a note saying so and when. The chat
  list is the index the last sync wrote, and only titles and prompt
  previews are searched, not transcripts.
- Nothing is sent anywhere, no file is written, and a chat cannot queue,
  delete or continue anything through it.
- Windows only for now.

## Where it looks, and what it writes

| | |
|---|---|
| Claude Code | `~/.claude/projects/<slug>/<uuid>.jsonl` (`CLAUDE_CONFIG_DIR` honoured) |
| Copilot Chat | `<Code user>/workspaceStorage/<hash>/chatSessions/<uuid>.json` |
| Codex | `~/.codex/sessions/**/rollout-*.jsonl` (`CODEX_HOME` honoured, as it was when chatq loaded: the index, the Codex usage and the archive all read that one home) |
| Gemini CLI | `~/.gemini/tmp/<project>/chats/session-*.jsonl` (`GEMINI_CLI_HOME` honoured as the folder that holds `.gemini`, as the CLI does); the project's folder is read from `~/.gemini/projects.json`, else the `.project_root` file in its tmp folder. Read-only: found, searched, listed and deleted, not archived or queued ([Gemini CLI chats](#gemini-cli-chats)) |
| Antigravity CLI | `~/.gemini/antigravity-cli/brain/<uuid>/.system_generated/logs/transcript.jsonl` (`GEMINI_CLI_HOME` honoured by chatq's reads, as the folder that holds `.gemini`); title and folder from `conversation_summaries.db` (read through `winsqlite3.dll`, from a copy), else the first prompt and `cache/last_conversations.json`. Found, searched and listed, queued into (a run is `agy -p ... --conversation <id>`, held while another agy has the chat open) and deleted by `chatrm` through `agy conversations clean`; never archived ([Antigravity CLI chats](#antigravity-cli-chats)) |
| the CLIs | `claude` / `codex` on PATH, else the copy bundled in the VS Code extension; `CHATQ_CLAUDE` / `CHATQ_CODEX` override. PATH wins even when the copy there is older than the extension's - an npm install left behind, say - so `chatinstall` and `chatproviders` name the one picked, its version and where it came from, and warn when a PATH one is older than the extension's |
| running chats (overlay) | `~/.claude/sessions/<pid>.json`, the list Claude Code keeps of what runs; the `<pid>.<hash>.key` beside each is never opened |
| usage (overlay) | Claude's usage endpoint, with the login in `~/.claude/.credentials.json` (the keychain on macOS); the `cachedUsageUtilization` block of `~/.claude.json` as the fallback. Copilot's through `gh api copilot_internal/user` - `gh` with its own login (`CHATQ_GH` names another `gh`) |
| why a VS Code window went (overlay, Windows) | VS Code's own `main.log` in `%APPDATA%/Code/logs/<session>/` and `Code - Insiders`', read only - out of memory, a crash, or neither |

`<Code user>` is `%APPDATA%/Code/User` on Windows, `~/Library/Application
Support/Code/User` on macOS, `~/.config/Code/User` on Linux.

Everything it writes is in `data/` beside the script — the index
(`chat-index.csv`: about 30 seconds to build, 1.5 after, a file re-read only
when its size or date changes; `chatindex -Force` rebuilds), tombstones,
the archive, the queue (each job a `queue/<id>.json` and its prompt as
`queue/#<n> <title>.md`) and its logs, the board, `config.json`,
auto-continue's `auto-continue.json` and the markers in `auto/` that it
and the reset ask share, the
overlay's `overlay.json` and `overlay-state.json`, and the console's
`console-state.json` and the files waiting to go in `console/draft/`, and
the extension's `reload-request` and `open-request` (and `signal.lock`,
held while either is written), the notes of each VS Code window's chats
at work in `host-work/`, the running job's
`run-states/` (a file for each job that has run, and `run-state`, the last
write, for older windows - not the long commands' `runs/`, which `chatruns`
lists) and the windows' answers to them in `run-ack/`, the reloads a
window asks about in `reload-pending/` and the overlay's answers in
`reload-answer/`, the Claude tabs each window has open in `open-tabs/`,
the chats a window's idle process was ended for in
`idle-ended.json`, the C# compiler's files in `tmp/` while it builds the
Windows calls chatq makes, a native watcher's records in `native/` once
a build of it has run, and the installer's `download/` while it
unpacks. No
registry keys,
no AppData, no scheduled task; the one line in `$PROFILE` is the only thing
outside the folder.

## How it compares

As of September 2026 — corrections welcome.

| | queues during a limit | picks by title | several chats in turn | phone alerts | waits out a 529 | find & delete | Windows |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **this** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Claude Code's own auto-continue | the open terminal session, reset within 24 h; a VS Code panel not seen doing it (2.1.283) | – | – | – | – | – | ✓ |
| [claude-code-queue](https://github.com/JCSnap/claude-code-queue) | ✓ | by id | ✓ | – | – | – | ? |
| [claude-auto-resume](https://github.com/terryso/claude-auto-resume) | the last task | – | – | – | – | – | via bash |
| `codex queue` (official) | – | exact name | – | – | – | – | ✓ |
| [claude-chats-delete](https://github.com/ataleckij/claude-chats-delete) | – | – | – | – | – | ✓ | – |
| [ClaudeSessionManager](https://github.com/RudraP272812/ClaudeSessionManager) | – | – | – | – | – | ✓ | ✓ |

## Things to know

- **API keys:** `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `OPENAI_API_KEY` and
  `CODEX_API_KEY` are kept out of the runs, so they use your subscription.
- **Accounts:** a job queued from a shell with `CLAUDE_CONFIG_DIR` or
  `CODEX_HOME` set runs, and is limited, in that account. Changing
  `CODEX_HOME` in a shell after chatq loaded changes only the jobs queued
  from it: the chats listed, their usage and their archive stay on the home
  chatq loaded with - load it again to move them.
- **A limit on one model** (an Opus-only weekly limit) holds up no other model.
- **Plan mode:** a chat last in plan mode only produces a plan; `-Mode auto` lets
  it act.
- **Hooks:** your hooks, guards and `settings.json` allowlist apply to the runs,
  exactly as in the panel.
- **StrictMode** in your profile is fine; the commands turn it off for
  themselves only.
- **A shell's start:** the profile line loads only a stand-in for each
  command, the aliases and the keys, and the rest of the tool the first
  time you run a command or press Tab or Enter on its line - a shell that
  never uses it stays some 35 MB lighter. A queued job with no watcher,
  the phone's listening or the overlay to start loads it as the shell
  opens, as before. Until then `Get-Help` says the tool loads on first
  use, and on a parameter's name Ctrl+Space's menu - and Tab too, with
  `$ChatNoKeyBindings` set - offers only the common parameters.
- **Files held open:** transcripts are read `FileShare.ReadWrite | Delete`, since
  Codex holds every rollout open for the life of its window.

## Uninstall

```powershell
chatuninstall        # drop the profile line, stop the watcher and the overlay, keep the folder
chatuninstall -All   # and delete the folder - not while the archive, the history backup or an import backup holds a chat
chatuninstall -All -Force   # also deletes data/archive/, data/backups/history/ and the import backups
```

In VS Code, **Chat Manager: Uninstall everything...** is `chatuninstall -All`
plus the extension in one step, with the same refusals: a folder that is still
there afterwards stops it and the extension stays. Uninstalling the extension
in the Extensions view runs a plain `chatuninstall` at VS Code's next start and
keeps the folder. `chatuninstall` from a terminal warns while the extension is
still installed, since its next window would put the scripts back (`-All`) and
start the overlay. On Windows it drops the line from both Windows PowerShell's
and PowerShell 7's profile, whichever one you run it in.

With [`-Ask on`](#answer-claudes-questions-from-the-phone), `chatuninstall
-All` removes the Claude Code plugin `chatq-ask` first - it runs a file in
the tool folder from every chat - and deletes nothing if it cannot: run
`chatnotify -Ask off`, then again. With `-Manual`, take the hook out of your
Claude settings first; it stops until you have. The token saver's hook is in
the same plugin, so with the saver on `-All` removes it too and its words name
the plugin, not the question hook; if the plugin cannot be removed, nothing is
deleted, and **Maintenance > Token saver > Off** is the way to take the saver
out first.

## Requirements

- Windows PowerShell 5.1 or PowerShell 7. macOS and Linux need PowerShell 7, and
  are untested so far.
- The overlay, `chatq-overlay.exe`, needs Windows 10 or 11 on x64, and a zip
  install has none (the VS Code extension carries it). It draws the
  console and the phone setup window itself, and each runs its work in a
  Windows PowerShell, which every Windows has, even when started from
  PowerShell 7. Neither has a WPF fallback (the phone setup's went in 1.5.7, the
  console's in 1.6.0): without the exe there is no console, and
  `chatnotify -?` lists the phone settings as switches.
- Claude Code 2.1.259 or later for the queue (`--permission-prompts none`).

## Sponsorship

Not set up yet — the badge above is a placeholder. No sponsor account has
been picked yet.

## Licence

MIT
