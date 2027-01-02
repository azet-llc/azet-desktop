# AZET Desktop guide

AZET Desktop runs coding agents side by side, each in its own workspace, with a terminal, an editor, a
browser and review tools around them. This page is where the app's "Docs" and "Learn more" links land.

## Workspaces

<a id="worktrees"></a>
Each task gets its own workspace: a git worktree with its own branch, terminals and agents. Nothing is
stashed and no branch is juggled. Start several agents on the same task, compare what they did, and keep
the best result. New workspaces are created under `~/azet-desktop/workspaces` unless you choose another
folder in Settings.

<a id="secrets-and-environment"></a>
**Secrets.** A project's settings have a Secrets list: variables such as `DATABASE_URL` that its terminals and
agents get. The value is kept on the computer or server that uses it, or read from 1Password or AWS Secrets
Manager, each time a terminal or agent starts there.

<a id="quick-open"></a>
**Keyboard.** Jump between workspaces, open files by name and remap every shortcut in Settings → Shortcuts.

## Agents

<a id="supported"></a>
azet, Claude Code, Codex, Cursor CLI, Gemini, Copilot, OpenCode and Pi are preconfigured. An agent has to
be installed and signed in on the machine before AZET Desktop can start it; the app launches it and
shows its status.

<a id="status-hooks"></a>
**Status hooks.** To show what each agent is doing, the app adds a status hook to the agents' own settings
files in your home folder when it starts, for example `~/.claude/settings.json`, `~/.codex/hooks.json` and
`~/.gemini/settings.json`. It does this for the agents it knows, installed or not. The hook scripts are
kept in `~/.azet-desktop/azet-hooks`.

<a id="usage-tracking"></a>
**Usage.** The app shows Claude and Codex usage and when a rate limit resets, and can switch between
saved Codex accounts without signing in again. To get the numbers it reads the sign-in that Claude Code
and Codex keep on this computer and asks Anthropic and OpenAI with it.

<a id="mini-bar"></a>
**Mini bar.** Click AZET in the menu bar to see, without opening the app, how this computer is, what was used
today and in seven days, which conversations are at work or wait for you, and what is left of each account,
when it resets and how long it lasts at this pace. The menu is on a right click. On Windows and Linux, Open
Mini Bar is in the tray menu.

## Terminal

<a id="terminal"></a>
A GPU-rendered terminal with splits, scrollback that survives a restart and search across the scrollback.

<a id="windows-administrator-mode"></a>
**Windows administrator mode.** On Windows, terminals can be restarted elevated from Settings → Terminal.

## Editor and files

<a id="file-explorer"></a>
The Monaco editor with autosave, a file explorer and quick-open that includes hidden files. Drag a file,
or an image from Finder, into an agent's prompt.

<a id="viewers"></a>
**Viewers.** PDFs, images (with diff modes), CSV tables and Markdown with wiki links open in the app.

## Review

<a id="annotate-ai-diff"></a>
Comment on any line of a diff, collect the comments and send them back to the agent in one batch. CI
results, merge conflicts and pull requests are handled in the same view.

<a id="linear"></a>
**GitHub and Linear.** Connected GitHub and Linear work shows up under Tasks; open an item to read its
context and start a workspace from it.

## Browser

<a id="design-mode"></a>
Every workspace has its own Chromium window. In Design Mode, click an element to send its HTML, its CSS
and a cropped screenshot to the agent.

## Remote workspaces

<a id="ssh"></a>
Agents can run on another machine over SSH with the same editing, git and terminal workflow.

<a id="install-only-the-server-on-linux"></a>
**Update a Linux server by hand.** When a server is too old to be updated from your desktop, do it once on the
server: install the newest `.deb`, `.rpm` or `azet-linux.AppImage` from the
[releases](https://github.com/azet-llc/azet-desktop/releases/latest) and restart `azet-desktop serve`, or the
service that runs it. From then on your desktop updates it.

## This computer

<a id="keep-awake"></a>
**Keep it awake.** Settings → Agents → "Keep computer awake" stops this computer from sleeping, always or only
while agents work. With "Also with the lid closed" a Windows laptop keeps running when you close it, plugged in
or on battery, and one press of the power button turns it off with your windows kept; a Mac does so on its
charger. Press the button before the laptop goes in a bag. Turned off, or with AZET closed or uninstalled, the
lid and the button do what they did before.

<a id="uninstall-windows"></a>
**Uninstall on Windows.** Windows Settings → Apps lists AZET Desktop, and AZET Browser, which it installs. Your
settings, conversations and browser data stay on the computer.

## Command line

<a id="overview"></a>
The app comes with a command line tool, `azet-desktop`, that agents and scripts use to drive it: create
workspaces, read terminals, take snapshots of the browser, click and fill in pages. Settings → Command
line puts it on your PATH; `azet-desktop --help` lists the commands.

## Plugins

<a id="plugins"></a>
Plugins add themes, panels, commands and language packs. Turn plugins on in Settings → Plugins and AZET
Desktop adds two catalogs: AZET's own (`orca-catalog.json` in this repository) and the community catalog.
Another catalog is added by its link. A plugin from a catalog runs only after you install it, and plugins
listed in `plugins/kill-list.json` here are blocked. To list a plugin in AZET's catalog, open a pull
request that adds its `azet-desktop plugin release-entry` output to `orca-catalog.json`.

## Mobile

<a id="mobile"></a>
<a id="android-apk"></a>
The AZET phone app is on the [App Store](https://apps.apple.com/app/id6834321894) and
[Google Play](https://play.google.com/store/apps/details?id=io.azet.agent). Pair it from Settings → Mobile
in the desktop app: scan the code on the phone, and the phone reaches this computer over your network or,
away from it, through AZET's relay.

## Feedback

<a id="feedback"></a>
Help → Send Feedback, the crash report dialog and the phone's network diagnostics open a prefilled issue
in this repository in your browser. Tokens are removed and your home folder is shortened to `~`; you read
it and post it from your own GitHub account. Screenshots and logs are saved to a folder that opens next
to it, for you to drag in.

## Privacy

<a id="telemetry"></a>
**Usage and errors.** While "Share anonymous usage data" is on under Settings → Privacy, as it is on a new
install, the app sends which features are used and the errors it runs into to AZET's own server,
`diag.azet.io`. An error report holds the message and its technical trace, the app's version, the kind of
computer and a random install number; the name of your home folder is taken out. Turn the switch off, or set
`DO_NOT_TRACK=1`, and neither is sent.

**Other connections.** The app looks for updates at `github.com/azet-llc/azet-desktop` and `updates.azet.io`.
Signing in, AZET Pass, reaching this computer from your phone and pages you share go through AZET's servers
(`*.azet.io`) when you use them. Agents you start talk to their own providers under their own terms.

## Licences

AZET Desktop includes open-source software. The licence notices ship inside the app.
