# ccstay: never lose a Claude Code session (probably)

**Keep [Claude Code](https://claude.com/claude-code) sessions running after you close the terminal, and get them back after you restart your Mac. ccstay is a session manager that also sleeps idle sessions to free memory and reopens closed ones, even from your phone.**

[繁體中文](README.zh-TW.md)

![ccstay keeping sessions through a closed tab and a restart, sleeping idle ones and reopening closed ones](docs/demo.gif)

<p>
  <img src="docs/phone-bento.png" width="300" alt="The ccstay phone page in the Bento theme: each session is a small food with a face">
  <img src="docs/phone-mates.png" width="300" alt="The ccstay phone page in the Desk Mates theme, in dark mode">
</p>

## Why ccstay

If you run many Claude Code sessions at once, you know these problems:

| Problem | What ccstay does |
|---|---|
| You close a terminal tab and the Claude Code session ends with it | The session keeps running on a private tmux server. You never see tmux: no status bar, no prefix key, and your own tmux setup is left alone. |
| You restart your Mac and lose track of what was open, and in which folder | `ccstay restore` brings back what was running, in the same windows and tab order. Asleep sessions stay asleep. |
| A dozen idle sessions hold memory | Sleep turns a session of 100 MB or more into an idle shell of about 3 MB. The tab stays; press Enter to resume the same conversation. Sessions idle for 24 hours sleep on their own. |
| You closed a session and can't find it again | Every session keeps a record. `ccstay closed <text>` searches by title or folder and `ccstay reopen` brings it back. |
| You are away from your computer | Do all of this from the Claude app through Remote Control. |

No daemon. Needs only Python and tmux.

One session is also worth more than it used to be. Anthropic now suggests [folding subagents into one agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) so that "the context from several different tasks" sits in the main context window. The longer a session runs, the more you lose if it disappears.

| | iTerm + tmux | Ghostty + tmux | Terminal + tmux | iTerm, no tmux | herdr |
|---|---|---|---|---|---|
| `ccstay new <folder>` plus | nothing | `-t ghostty` | `-t terminal` | `--no-tmux` | `-t herdr` |
| Keeps running after you close the tab | ✅ | ✅ | ✅ | ❌ | ✅ |
| Listed in `ccstay ls` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Sleep, wake, press Enter to resume | ✅ | ✅ | ✅ | ✅ | ✅ |
| Auto-sleep when idle | ✅ | ✅ | ✅ | ❌ | ✅ |
| Restart in place after an update | ✅ | ✅ | ✅ | ✅ | ✅ |
| Restore after a reboot | ✅ | ✅ | ✅ | ✅ | ✅ |
| Show it again with `attach` or `open` | ✅ | ✅ | ✅ | ❌ | ✅ |
| Find and reopen closed sessions | ✅ | ✅ | ✅ | ✅ | ✅ |
| All of it from your phone with Remote Control | ✅ | ✅ | ✅ | ✅ | ✅ |

`ccstay ls` also finds Claude Code sessions already running in iTerm tabs or herdr terminals.

| You want to | Run |
|---|---|
| Start a session | `ccstay new <folder> [name]` |
| See everything | `ccstay ls` |
| Show a session here, or in a new tab | `ccstay attach <name>`, `ccstay open <name>` |
| Bring its window to the front of the computer | `ccstay popup [name]` |
| See what is using memory and swap, and which sessions to sleep first | `ccstay mem`, `ccstay mem --sleep` |
| Free a session's memory, keep its tab | `ccstay sleep <name>`; press Enter or `ccstay wake <name>` |
| Update Claude Code, restart idle sessions in place | `ccstay reload`, then `ccstay reload -y` |
| Bring everything back after a reboot | `ccstay restore [--tabs]` |
| End a session on purpose | `ccstay close <name>` |
| Find sessions that ended | `ccstay closed [text]` |
| Reopen one | `ccstay reopen <name or id>` |
| Overview of projects | `ccstay board [days]` |
| Phone-friendly list of sessions | `ccstay folders` |
| Choose where new sessions open, or see the choice | `ccstay terminal [auto\|iterm\|ghostty\|terminal\|herdr\|none]` |
| Keep the published page up to date | `ccstay page on` |
| Start new sessions in a folder from your phone | `ccstay serve <folder>` (`--off` to stop) |

## Install

For macOS, with [Homebrew](https://brew.sh) and [Claude Code](https://claude.com/claude-code) signed in:

```sh
brew install ttcat/tap/ccstay
ccstay setup
```

`ccstay setup` asks first, including which terminal to use if you have both iTerm and Ghostty, or want the built-in Terminal, then starts a timer that records state and auto-sleeps idle sessions every minute, adds two Claude Code hooks that notice `/exit` at once, and checks that everything works.

From now on:

- Start sessions with `ccstay new <folder>` instead of `claude`.
- After a reboot, sessions come back in their tabs by themselves if you said yes to that during setup; otherwise run `ccstay restore --tabs`. Change it later with `ccstay autorestore on` or `off`.

The first tab opened in each terminal triggers a macOS Automation permission prompt. Click OK.

ccstay needs Python 3.9+ and tmux 3.2+. Opening sessions on screen needs macOS with iTerm2, Ghostty 1.4+ or the built-in Terminal, where each session gets its own window instead of a tab; anywhere else sessions run detached and you use `ccstay attach`. Without Homebrew, clone this repo and run `./install.sh`, or use `uv tool install .` or `pipx install .`.

## From your phone

You never have to go back to your computer. Open any session in the Claude app through Remote Control and ask:

- "What did I close yesterday?" Claude runs `ccstay closed`.
- "Reopen the checkout session." Claude runs `ccstay reopen`.
- "Put the idle ones to sleep." Claude runs `ccstay sleep`.
- `/ccstay popup` brings that session's window to the front of your computer. `/ccstay page` refreshes the page below and gives you its link. Every ccstay command works the same way, such as `/ccstay ls` or `/ccstay closed`.

`ccstay folders` writes a page of running sessions grouped by folder, plus recently closed ones. Tap a running session to open it. The page comes in two looks, Bento and Desk Mates, picked from the Look button and remembered on that phone; `ccstay folders --theme mates` starts with the other one from then on, `ccstay themes` lists them, and [themes/README.md](themes/README.md) explains how to add your own. It reads in English or Traditional Chinese, following the phone's language.

Once the page has a link, `ccstay page on` keeps it current: within about two minutes of a session starting, ending, sleeping, waking or changing state, the same link shows the new list. Only an interactive Claude Code session can publish an Artifact, so ccstay runs a small helper session (Haiku, on its own hidden tmux server, allowed to use only the Artifact tool) and tells it to publish when something changed. Each publish costs a fraction of a cent. `ccstay page off` stops the helper.

## Close the tab, or sleep?

| | Tab closed | Asleep |
|---|---|---|
| Claude keeps running | Yes | No |
| Memory | Unchanged, 100 MB or more | About 3 MB |
| Tab stays open | No | Yes |
| Come back with | `ccstay attach` or `ccstay open` | Enter in the tab, or `ccstay wake` |

Closing a tab frees almost nothing, because Claude keeps running in tmux. To free memory and keep the tab, use sleep.

Sessions sleep by themselves after 24 idle hours. To make it two days:

```sh
export CCSTAY_IDLE_HOURS=48    # add this to ~/.zshrc
ccstay timer on
```

## Light by design

- **No daemon.** A timer runs `ccstay tick` and exits: launchd on macOS, systemd on Linux.
- **One tmux server** for all sessions, about 3 MB.
- **Sleeping costs almost nothing.** A running session holds 100 MB or more; asleep it is one idle `/bin/sh` of about 3 MB. Sessions idle for 24 hours sleep on their own.
- **Restores are staggered** and only start what was awake.

## What is remembered

Every session keeps a record for good. Nothing is dropped when a session ends.

| State | Meaning | After a reboot |
|---|---|---|
| `open` | Running | Nothing to do |
| `suspect` | Just vanished, checked again a minute later | Nothing to do |
| `closed` | You ended it | Stays closed; use `ccstay reopen` |
| `interrupted` | A reboot, a crash or quitting iTerm took it down | `ccstay restore` brings it back |
| `gone` | Claude Code has deleted the conversation (see `cleanupPeriodDays`) | Listed only |

Shutdown ends sessions without notice, so ccstay judges afterwards: a session counts as closed only if the machine and its terminal are still the same a check later. A wrong guess only moves it to the other list.

`ccstay hooks on` is optional: it adds two hooks to Claude Code's `settings.json` so `/exit` counts as closed at once, and `ccstay hooks off` removes them. Everything works without them, a check later.

Window and tab positions are recorded every minute, and `restore` uses them to put tabs back in their windows.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `CCSTAY_IDLE_HOURS` | `24` | Auto-sleep after this many idle hours, `0` turns it off |
| `CCSTAY_TERMINAL` | detected | `iterm`, `ghostty`, `herdr` or `none` |
| `CCSTAY_REMOTE` | unset | `1` forces Remote Control on; otherwise Claude Code's own setting decides |
| `CCSTAY_SOCKET` | `ccstay` | tmux socket name |

The timer does not read your shell setup, so after changing one of these, run `ccstay timer on` again to carry it over.

Add your own tmux settings in `$XDG_CONFIG_HOME/ccstay/tmux.conf`, by default `~/.config/ccstay/tmux.conf`.

`ccstay keep <name>` exempts a session from auto-sleep. Sessions that are working, waiting for you, or have no messages yet are never put to sleep.

## What ccstay touches

Nothing outside its own state folder changes unless you ask. It makes no network calls of its own; `ccstay reload -y` runs Claude Code's own updater.

| Place | When | Undo |
|---|---|---|
| `~/.local/bin/ccstay` | `./install.sh` | `ccstay uninstall` |
| `~/.local/state/ccstay/` | Always, for records and tmux config | `ccstay uninstall --purge` |
| `~/Library/LaunchAgents/dev.ccstay.tick.plist` or a systemd user timer | `ccstay timer on` | `ccstay timer off` |
| `~/.claude/settings.json`, backed up once beside it | `ccstay hooks on` | `ccstay hooks off` |
| `~/.claude/commands/ccstay.md`, the `/ccstay` command | `ccstay setup` | `ccstay uninstall` |
| herdr: a tab or space per session in the herdr window, and a `ccstay=1` label on the terminals it starts | `ccstay new -t herdr`, or from inside herdr | `ccstay close <name>` |

Claude Code's own background sessions stop when idle and do not stay in your terminal tabs. ccstay manages ordinary interactive sessions and keeps your tabs, sleep and reboot restore under your control.

## Uninstall

```sh
ccstay uninstall           # removes the timer, hooks and link
ccstay uninstall --purge   # also deletes ccstay's records, once no sessions run under it
```

Conversations stay in Claude Code. If you used uv or pipx, then run `uv tool uninstall ccstay` or `pipx uninstall ccstay`.

## FAQ

**How do I keep a Claude Code session running after closing the terminal?**
Start it with `ccstay new <folder>`. It runs in tmux, so closing the tab does not end it. Show it again with `ccstay attach <name>` or `ccstay open <name>`.

**How do I restore Claude Code sessions after a restart?**
On a Mac, say yes when `ccstay setup` asks, or run `ccstay autorestore on`, and they come back by themselves at login. Or run `ccstay restore --tabs`. Either way it reopens what was running in the same order, as long as the timer from `ccstay setup` was on, and the Claude app lists them in the order they had before.

**How do I reduce Claude Code memory use with many sessions?**
Run `ccstay sleep <name>`, or let idle sessions sleep on their own. A session of 100 MB or more drops to about 3 MB and resumes with Enter.

**How do I find a Claude Code session I closed?**
Run `ccstay closed <text>` to search by title or folder, then `ccstay reopen <name or id>`. Sessions started from the phone in a served folder are found too. The title the phone shows never reaches your computer, so search for one by the id at the end of its link: `ccstay reopen session_01Abc…`. After a restart they stay closed until you reopen them.

**Can I manage Claude Code sessions from my phone?**
Yes. Open a session in the Claude app through Remote Control and ask Claude to run any `ccstay` command.

**Can I use a second Claude account, for example when one runs out of usage?**
Log the second account in to its own config folder with `CLAUDE_CONFIG_DIR=~/.claude-second claude auth login`. Then run ccstay with the same variable, such as `CLAUDE_CONFIG_DIR=~/.claude-second ccstay new <folder>` or `... ccstay wake <name>`, and that session uses the second account. Symlink `projects` and `sessions` from `~/.claude` into that folder so both accounts see the same conversations in `ccstay ls`. In the Claude app, switch to the same account to see those sessions.

**Does closing a tab free memory?**
No. Claude keeps running in tmux. Use sleep to free memory.

**Which terminals work?**
iTerm2, Ghostty 1.4+ and the built-in Terminal on macOS, so you do not need to install a terminal. Terminal opens each session in its own window, a restore does not put windows back in their old order, and a closed session leaves its window open until you close it. Elsewhere sessions run detached and you use `ccstay attach`.

[herdr](https://herdr.dev) works too, in place of tmux: `-t herdr`, or run ccstay inside a herdr terminal and new sessions open there by themselves. To have every new session open in herdr, also when started from your phone or from a session outside herdr, run `ccstay terminal herdr`; `ccstay terminal auto` goes back to following the terminal ccstay runs in, and `ccstay terminal` shows the current choice. Each session gets a shell of its own in a herdr terminal, shown as a tab of the space for its folder when the herdr window is open and hidden otherwise; `ccstay open` or `popup` gives it a tab and brings the window forward. Sessions you started by hand in herdr are listed and can sleep too, as long as a shell runs underneath claude. `ccstay close` ends the terminal only when ccstay started it. After a reboot, restored sessions run hidden until the window is open and you `ccstay open` them.

## Contributing

Your Claude can do the work. Tell it what you want, for example:

> Fix `<problem>` in ttcat/ccstay. Follow its CLAUDE.md and show me the change before opening a pull request.

> Make a ccstay theme about `<idea>`. Follow themes/README.md and show me a preview before opening a pull request.

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md).

## Development

```sh
python3 -m unittest discover -s tests
```

Tests drive a real tmux with a fake claude and need no account.

MIT License.
