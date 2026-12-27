# Portable Hermes

Run the official **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** by Nous Research
completely from a USB SSD, a USB stick or any folder on Windows. You can plug it into another PC and
keep working, and update it with Hermes' own updater.

**This is not Hermes itself.** It is a set of PowerShell/batch scripts around the unmodified official
Hermes Agent. The scripts download Hermes with Nous Research's official installer, keep everything
inside one folder and fix the things that break when Hermes lives on a removable exFAT drive. The
Hermes source in the folder is never changed, so official updates apply cleanly. The only difference is
one switch in the temporary build copy of the Webapp (see [Local models](#local-models)).

> Not affiliated with Nous Research, Tailscale or any app mentioned here. All credit for Hermes Agent
> goes to Nous Research and its contributors.

## What you get

- **One folder holds everything:** Hermes' source, Python, Node, Git, the browser it uses, settings,
  API keys, chats, memory, skills, plugins, caches and temp files. Nothing goes to `%APPDATA%`,
  `%LOCALAPPDATA%`, the registry or PATH, and no administrator rights are needed.
- **A small start window** (`Hermes.bat`): starts Hermes in the background, opens the Webapp in its
  own app window and has Update, Repair, Restart and Stop buttons. Closing the app window stops
  Hermes. Minimizing sends it to the tray.
- **Updates** with Hermes' own updater (`Update.bat`). Settings and chats stay where they are.
- **Desktop apps for every bot:** [agent-desktop](https://github.com/vercel-labs/agent-desktop) from
  Vercel and its official skill. The agent reads a window's controls through the Windows accessibility
  tree and clicks them in the background: no screenshots, no mouse, works with any model (local
  ones too). It stays on the newest release by itself (see [Add-ons](#add-ons)).
- **Works on exFAT** (the usual format of USB SSDs): the interfaces that cannot be built on exFAT are
  built in a temporary copy on the system drive and copied back.
- **Any PC:** a drive letter change on another PC is handled for you (see [Drive letters](#drive-letters)).
- **Optional remote access** from your phone or laptop over [Tailscale](https://tailscale.com),
  also fully portable: no Tailscale installation, no service, no network adapter.

## Requirements

- Windows 10 or 11, 64-bit (x64)
- About 8 GB of free space, more for local models
- Internet during setup and updates
- A drive formatted as **NTFS or exFAT**. FAT32 cannot hold files over 4 GB (local models).

Last tested with **Hermes Agent v1.1.1** (`main` channel, December 2026). Hermes changes quickly and
these scripts rely on its installer stages and build scripts, so a newer Hermes version can break setup
or updates. If that happens, please [open an issue](https://github.com/Toprr/portable-hermes/issues).

## Install

**Option A: one command.** Open PowerShell and run this (replace `E:\Hermes` with your folder).
It installs the newest [release](https://github.com/Toprr/portable-hermes/releases); add `-Ref main`
for the latest development state.

```powershell
powershell -ExecutionPolicy Bypass -c "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/Toprr/portable-hermes/main/install.ps1))) -Path E:\Hermes"
```

**Option B: by hand.**

1. Download the newest release ZIP from [Releases](https://github.com/Toprr/portable-hermes/releases)
   and unpack it into an empty folder on your drive,
   for example `E:\Hermes`. Use a path without spaces.
2. Right-click the ZIP → Properties → **Unblock** before unpacking, or Windows may block the scripts.
3. Run `Setup.bat`.

Setup takes about 10–20 minutes. It runs the official Hermes installer stage by stage into this folder
and builds the interfaces. Then start Hermes with **`Hermes.bat`** and set up a model provider in the
Webapp, the same way as in a normal Hermes install.

## Files

| File | What it does |
|---|---|
| `Hermes.bat` | Opens the start window and starts Hermes in the background. After 60 s without a click, the Webapp opens by itself. |
| `Hermes-Terminal.bat` | Hermes in the terminal (TUI). |
| `Stop-Hermes.bat` | Stops Hermes (the background gateway and remote access). |
| `Update.bat` | Updates Hermes to the newest official version and rebuilds the interfaces. |
| `Setup.bat` | First-time setup, or repair (safe to run again). |
| `Remote-Access.bat` | Turns on remote access over Tailscale (optional). |
| `Webapp-Password.bat` | Sets the username and password the Webapp asks for on other devices. |
| `install.ps1` | The one-command installer from [Install](#install). Not needed once Portable Hermes is set up. |

The Webapp runs at `http://127.0.0.1:9120`. Other interfaces: `scripts\start.ps1 -Ui dashboard` for
the admin dashboard, `-Ui cli` for the classic command line. `scripts\hermes.ps1 <args>` is the
portable `hermes` command, for example `scripts\hermes.ps1 doctor`.

## Drive letters

Hermes binds every chat to the exact path of its data folder, for example `E:\Hermes\data`. This is a
Hermes security feature that protects your saved credentials. If the same chats run from `F:\Hermes`
on another PC, Hermes refuses to continue them.

So Portable Hermes always runs from one fixed drive letter, the **home drive**, saved in
`data\home-drive.txt`. A new setup uses **`Y:`**, because it is almost never taken (`D:`, `E:` and
`F:` often are, by card readers, DVD drives or other USB drives). Only if `Y:` is already used on the
PC you set up on does it keep the current letter.

- On a PC where your drive has another letter (also right after setup), `Hermes.bat` asks once for
  administrator rights (UAC) and gives the drive its home letter. Windows remembers that letter for
  this drive on that PC.
- If you decline, or another drive already uses that letter on that PC, Hermes does not start and
  tells you why.

To use another letter, write it (for example `P:`) into `data\home-drive.txt` before your first chat.
`scripts\relocate.ps1` also repairs Hermes' install paths and keeps the update channel when the folder
is started from another location anyway. It also points the chats' working folders at the new location;
the binding to the data folder's path described above stays, so keep using the home drive.

## Remote access (optional)

Run `Remote-Access.bat` once:

1. It downloads the official Tailscale for Windows and unpacks only `tailscale.exe` and
   `tailscaled.exe` into `tools\tailscale`. Nothing is installed.
2. It prints a sign-in link. Sign in with your Tailscale account (free for personal use).
3. It publishes the Webapp inside your tailnet at `https://hermes.<your-tailnet>.ts.net` and asks for
   a Webapp password.
4. Restart Hermes.

On your phone or laptop, install the Tailscale app with the same account and open that address. Any
browser works. On iPhone/iPad, the third-party app [Hermex](https://hermexapp.com) can be used as a
client for the Hermes Webapp (not affiliated with this project or with Nous Research).

Tailscale only runs while Hermes runs. It uses userspace networking, so this PC itself cannot open the
`ts.net` address; test it from another device. Turn remote access off with
`scripts\tailscale.ps1 disable`, and update Tailscale with `scripts\tailscale.ps1 install`.
HTTPS certificates (and MagicDNS) must be enabled in your Tailscale admin console; `tailscale serve`
shows a link if they are not.

> If the phone shows the Webapp as offline: iOS allows only one VPN at a time. Other VPN apps turn
> Tailscale off.

## Local models

Hermes' built-in **Local Models** feature works as well (Settings → Providers → Local Models, or
`scripts\hermes.ps1 model` → Local models). With this setup it stays portable: the engine
(llama.cpp) goes to `data\tools`, models to `data\models`, server state to `data\runtimes`. The model
server starts when Hermes needs it and unloads idle models by itself. It needs a GPU with enough
memory; NVIDIA uses the CUDA build.

Hermes shows the Local Models settings and downloads only in its Desktop App. `scripts\build-webapp.ps1`
turns them on for the Webapp too, only in the temporary build copy: the Hermes checkout stays untouched.
If a new Hermes version changes that line, the build prints a warning and goes on without the switch.

## Updates

`Update.bat` (or the Update button) runs the official `hermes update` on the channel chosen at setup
(`main` = every new commit of the official repository), then rebuilds the terminal UI, the dashboard
and the Webapp. Only check: `scripts\update.ps1 -Check`. To follow published releases instead:
`scripts\hermes.ps1 update --set-channel stable`.

A Hermes update can require a newer llama.cpp but leaves the installed engine as it is, and new model
formats may then fail to load. `Update.bat` therefore also installs the matching version of every
outdated local model engine. If you never installed one, nothing is downloaded.

On exFAT, Hermes' own in-place Node build reports a symlink error during the update. That is
expected: the scripts build the same interfaces in a temporary copy right after it.

If an update or setup was interrupted (drive unplugged, PC switched off), Git leaves
`hermes-agent\.git\index.lock` behind, and every later Git command fails with "File exists".
`Update.bat` and `Setup.bat` remove such a stale lock themselves (`scripts\clear-git-locks.ps1`) when
no Git from this folder is running.

An update does not touch `data\` (settings, `.env` with your keys, chats, memory, skills, plugins),
`workspace\`, `cache\` or `scripts\`. Hermes makes its own backup before every update.

## Add-ons

`scripts\addons.ps1` keeps what Hermes' own updater does not cover up to date. It runs at the end of
`Setup.bat`, with every `Update.bat`, and once a day hidden in the background after Hermes starts
(log: `data\logs\addons.log`).

- **agent-desktop** (`tools\agent-desktop`): always the newest
  [release](https://github.com/vercel-labs/agent-desktop/releases), checked against the sha256 digest
  GitHub publishes for it.
- **Skills from registries:** the official `agent-desktop` skill is installed on every bot (profile)
  that lacks it, and `hermes skills update` runs for every bot (with Hermes' security scan).
- **Plugins from the catalog or Git:** Hermes' own unattended plugin update (`plugins.auto_apply`,
  checked daily by the gateway) is switched on for every bot, and `Update.bat` also runs
  `hermes plugins update`.
- **Optional, the Hermex push plugin:** it imports `fcntl`, which Windows lacks
  ([upstream issue](https://github.com/uzairansaruzi/hermex-push/issues/36)). If you keep your own fix
  as a patch in `data\addons\hermex-push.patch` (a `git diff` relative to the plugin folder), every new
  upstream version gets the patch, is checked with `hermes plugins doctor` and goes live at the next
  start, never under a running gateway. If the patch no longer fits, the working version stays and the
  log says so.

Tip: tell your bots when to use it, for example in `data\SOUL.md`:

```
DESKTOP APPS
To see or operate a desktop app on this PC, use the `agent-desktop` skill and its CLI first. Find the
target with `agent-desktop list-windows` and pass its id with `--window-id`: a window title such as
Calculator is not an app name (apps are named by their process, for example CalculatorApp.exe). Use
`computer_use` only to check how something looks, or for apps without accessibility info (games).
```

agent-desktop refuses a state folder whose owner it cannot verify, and exFAT records no owners. On
exFAT its short-lived state (references to the controls it last read) therefore lives in
`%LOCALAPPDATA%\Temp\hermes-portable-agent-desktop` and is deleted at every start and stop. On NTFS it
stays in `data\agent-desktop`.

## Folder layout

```
Hermes.bat, Setup.bat, Update.bat, ...  start/maintenance (from this repository)
scripts\        the portable scripts (from this repository)
hermes-agent\   the official Hermes source (git checkout, updated by Update.bat)
data\           HERMES_HOME: config.yaml, .env (API keys), chats, memory, skills, plugins, tools
workspace\      the agent's working folder
cache\          caches and temp files (safe to delete while Hermes is stopped)
tools\          agent-desktop, portable Tailscale (only with remote access)
```

How it works in detail, and the problems it solves: [docs/how-it-works.md](docs/how-it-works.md).

## Security

- `data\.env` holds your API keys, and `data\` holds your chats. Anyone with the drive has them.
  Consider encrypting the drive (BitLocker To Go or VeraCrypt).
- The Webapp listens on `127.0.0.1` only. Remote access goes through your private tailnet and asks
  for the Webapp password, which is stored only as a hash.
- Hermes is an agent that runs commands on the PC it is plugged into. Use it on PCs where that is OK.

## Limitations

- Windows x64 only. Paths with spaces are not tested.
- The PC must allow running PowerShell scripts (the `.bat` files use `-ExecutionPolicy Bypass`
  for the scripts only).
- Only one Portable Hermes can run on a PC at a time (fixed Webapp port 9120).

## Credits

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** © Nous Research, MIT License.
  This project only downloads and runs it with Nous Research's official installer and updater.
- **[Tailscale](https://tailscale.com)** © Tailscale Inc., under its own license. Downloaded from
  `pkgs.tailscale.com` only when you turn on remote access.
- Python, Node.js, Git for Windows, Chromium, llama.cpp and other tools are installed by Hermes'
  own package manager under their respective licenses.
- The scripts in this repository: MIT License, see [LICENSE](LICENSE). It covers only these scripts:
  Hermes Agent, Tailscale and every other program the scripts download keep their own licenses.
