<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.png"><img src="docs/banner-light.png" alt="Zodiark Launcher" width="720"></picture></p>

# Zodiark Launcher

**A small Windows launcher that updates FINAL FANTASY XIV 1.0 to version 1.23b and starts it on a private server.**

Part of the FFXIV 1.0 restoration project: **Zodiark Launcher** · Zodiark Server (private for now) · [Zodiark Manager](https://github.com/forty4ngels/zodiark-manager)

**At a glance**

- **What it is:** A launcher for FINAL FANTASY XIV 1.23b ("1.0") private servers that run Project Meteor or a compatible server.
- **Who it's for:** Players joining such a server. Server owners can point their players here.
- **Start here:** [Quick start](#quick-start), seven steps from an installed game to playing.
- **Version:** 1.2.1 (tag `v1.2.1`), 24 December 2026, on the [Releases page](https://github.com/forty4ngels/zodiark-launcher/releases/latest). Signing in and playing with 1.2.1 works (tried on 26 December 2026). See [Changes](#changes).
- **Formerly:** Calamity Launcher, up to version 1.1.1. Same program, new name ([why](docs/FAQ.md#other-questions)).
- **Requirements:** Windows 10 or 11, the game installed from disc, the official patch files ([details](#requirements)).
- **License:** [MIT](#license)

## Contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Requirements](#requirements)
- [Build](#build)
- [The installer](#the-installer)
- [The main window](#the-main-window)
- [Updating the game](#updating-the-game)
- [What the launcher does when you press Play](#what-the-launcher-does-when-you-press-play)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Changes](#changes)
- [Known issues](#known-issues)
- [Good to know](#good-to-know)
- [License](#license)

## What it does

The launcher does two things:

- **Updates your installed game to 1.23b** from the official patch files you already have.
- **Signs you in and starts the game** connected to the server you choose.

> [!IMPORTANT]
> **This repository contains the launcher only.** It includes no game files and no patch files, and it downloads none. You need your own legitimately obtained copy of the game and your own copy of the patch files.

## Quick start

You need three things: the game installed from your disc, the patch files, and the address of the server you want to join.

1. **Install the game** from your disc by running `ffxivsetup.exe`, if you have not already. A copy of the disc's files is not an installation: the launcher needs the installed folder. A fresh installation only contains `ffxivboot.exe`, `ffxivconfig.exe` and `ffxivupdater.exe`; that is normal. `ffxivgame.exe` is added by the first patch.
2. **Get the launcher:** from the Releases page, either run the installer `ZodiarkLauncherSetup-<version>.exe`, which adds a Start Menu shortcut and an uninstaller, or download `ZodiarkLauncher.exe` on its own, a single file you can put anywhere. You can also build both yourself (see [Build](#build) below). If Windows SmartScreen warns about an unknown publisher, choose **More info** and then **Run anyway**.
3. **Start the launcher** and check **Game folder**. If the game was installed with its own setup program, the launcher finds the folder itself (since 1.1.1). Otherwise press **Browse...** and pick `ffxivboot.exe` or `ffxivgame.exe` in your installation.
4. **Update the game.** If the line under the game folder says the game needs updating, press **Update...**, choose your patch files (the zip file as you downloaded it, or the folder you unpacked it to) and press **Update**. This takes from a few minutes on an SSD to about half an hour on a slow disk, and needs about 8 GB of free disk space. When it says the game is at version 1.23b, close the window.
5. **Enter the server address** the server's owner gave you. The login page fills itself in.
6. **Create your account:** click **Create an account on this server**, which opens the server's sign-up page in your browser. Then enter the username and password in the launcher.
7. Press **Play**.

> [!TIP]
> After the first time, only your password and step 7 are needed: the launcher remembers everything else.

## Requirements

- Windows 10 or 11 with .NET Framework 4.7.2 or later (already installed on current Windows).
- FINAL FANTASY XIV 1.x installed.
- The official patch files, 52 in total: one boot patch (`D2010.09.18.0000.patch`) and 51 game patches (`D2010.09.19.0000.patch` to `D2012.09.19.0001.patch`), about 6 GB. Keep the file names as they are. They can sit in any folder layout, or inside one zip file.
- A server to connect to, and an account on it.

## Build

No Visual Studio is needed:

```powershell
.\build.bat
```

This creates `bin\ZodiarkLauncher.exe` and runs its self-test. The build runs the compiler twice: the first pass makes a copy of the launcher that draws the application icon and the installer's pictures (in `obj`), and the second pass builds the launcher with that icon. The icon, like all the launcher's artwork, is drawn in code. The only images kept in the repository are the README's two banners, `docs/banner-light.png` and `docs/banner-dark.png`, which the launcher also draws: after a change to the art, run `bin\ZodiarkLauncher.exe --makebanner docs` and commit the new files. The art itself is in `src/ZodiarkArt.cs`, which the Zodiark Manager uses too.

If [Inno Setup 6](https://jrsoftware.org/isinfo.php) is installed (free; `winget install JRSoftware.InnoSetup`), `build.bat` also builds the installer, `bin\ZodiarkLauncherSetup-<version>.exe`, from `installer\ZodiarkLauncher.iss`. Without Inno Setup the installer step is skipped and the launcher is built as usual.

## The installer

`ZodiarkLauncherSetup-<version>.exe` installs the launcher for your Windows user only, into `%LOCALAPPDATA%\Programs\Zodiark Launcher`, without an administrator prompt. Before the wizard opens it asks whether to install for you only or for all users; all users needs administrator rights and installs into Program Files. It adds a Start Menu shortcut, optionally a desktop shortcut, and an entry under **Settings > Apps** to uninstall it. Running a newer installer updates the existing installation in place. That includes an installation of the Calamity Launcher (1.1.0 or 1.1.1): it stays in its folder, and its shortcuts and program file are replaced by the new ones.

Uninstalling removes the launcher and its shortcuts. Your settings in `%APPDATA%\ZodiarkLauncher` are kept, so a reinstall remembers them; delete that folder by hand to remove them too, and `%APPDATA%\CalamityLauncher` if you have it from an older version. A `banner.png` you put in the install folder is also left behind.

The installer does not change what the launcher needs at run time: updating a game installed under `C:\Program Files (x86)` still needs **Run as administrator**.

## The main window

- **Server address:** the host name or IPv4 address of the server, for example `127.0.0.1` for a server on your own PC, without `http://` and without a port. At most 19 characters; use the IP address if the host name is longer.
- **Username** and **Password:** your account on that server.
- **Game folder:** the folder the game is installed in. On the first start the launcher looks for it: next to the launcher, then where the game's own setup program recorded it in Windows, then in the default `SquareEnix\FINAL FANTASY XIV` folders. The line below it shows the installed version (green when it is 1.23b and ready), and an **Update...** button when the game is not at 1.23b yet.
- **Advanced settings:** a link that opens two settings most people never change. The link itself shows what they are set to.
  - **Login page:** filled in for you as `http://<server address>/login.php`. Change it only if the server's owner gave you a different address. Clear the box to make it follow the server address again. If you set a login page of your own, the advanced settings start opened.
  - **Limit the game to N CPU cores:** see [below](#limit-the-game-to-n-cpu-cores).
- **Play:** signs in, starts the game and closes the launcher.

Settings are saved in `%APPDATA%\ZodiarkLauncher\settings.xml`. The password is never saved. If the settings file is damaged, the launcher starts with its defaults and keeps the damaged file as `settings.xml.bak`. If you used the Calamity Launcher before, the first start copies its settings (and a `banner.png` of your own) from `%APPDATA%\CalamityLauncher`; the old folder is left as it is.

### Limit the game to N CPU cores

This box is under **Advanced settings**. The 1.23b client closes itself right after you press the login button when it is allowed to use 16 or more logical CPU cores. With this box ticked, the launcher restricts the game to the number of cores you choose (1 to 15) before the game begins to run, which avoids the crash. It is ticked automatically on PCs with 16 or more logical cores. The game does not benefit from more than a few cores, so the default of 8 costs nothing.

The client itself asks Windows for every CPU as soon as it starts. On PCs with 32 or more logical cores Windows allows that, which used to undo the limit, so the game could still close now and then. Since 1.1.1 the launcher skips that one request in the game's memory while it is suspended, so the limit stays. The game file on disk is not changed.

### Your own banner image

The banner at the top of the window (the name "Zodiark Launcher", and the project's emblem in front of a dark moon) is original artwork drawn by the launcher. To show an image of your own instead, put a file named `banner.png` next to `ZodiarkLauncher.exe` or in `%APPDATA%\ZodiarkLauncher`. It is fitted inside the banner over the dark violet background, keeping its proportions; a PNG with a transparent background looks best (about 520 x 140 pixels or larger). Remove the file to get the standard banner back. The launcher never ships or downloads such an image.

## Updating the game

The game records its version in two small text files in the game folder: `boot.ver` and `game.ver`. A fresh installation from the disc is at `2010.07.10.0000`; version 1.23b is `game.ver` = `2012.09.19.0001` with `boot.ver` = `2010.09.18.0000`. The patch that leads to a version carries its name, for example `D2012.09.19.0001.patch`.

The launcher reads the two files, works out which patches are still needed, and applies them in order:

- Before anything is changed it checks that every needed patch file is present and has exactly the size of the official file, so a truncated download or a wrong file is named before the update starts.
- Every needed patch file is then read and checked completely, block by block and file by file, against the checksums inside it. If one is damaged, the launcher names it and changes nothing.
- While applying, each block is carried out only after its checksum was right again. A new file is written to a temporary file and swapped in only after it passed.
- The files of a patch are written through to the disk before its version is recorded. After each patch the version file is updated. If the update is stopped or fails, press **Update** again and it continues from the last completed patch.
- A patch only ever writes inside the game folder, and a folder is removed only when it is empty (the official patches always empty it first).
- Only one launcher at a time can update a game folder. Close all of the game's programs first, the configuration tool too.
- If `ffxivgame.exe` is missing from a game at 1.23b, for example because a virus scanner took it, **Update** puts it back with the last patch.

If the game is installed under `C:\Program Files (x86)`, Windows only allows changes there for an administrator: right-click the launcher, choose **Run as administrator**, and update again.

To check a set of patch files without touching any game:

```powershell
.\ZodiarkLauncher.exe --checkpatches "C:\path\to\patches-or-zip" result.txt
```

This reads all 52 patches (about 6 GB) and verifies everything in them. The prompt comes back at once and nothing is shown meanwhile; `result.txt` appears when the check has finished, with `PASS`, or `FAIL` and the reason.

For scripts: the exit code is 0 for a pass, 1 for a fail, 2 for a switch the launcher doesn't know or that lacks something, and 3 when all went well but the result file could not be written.

## What the launcher does when you press Play

1. It sends your username and password to the server's login page (an HTTP form post) and reads the session id from the answer. Both kinds of Meteor login page are understood: `login.php` (answers with `ffxiv://login_success?sessionId=...`) and `login/index.php` (answers with an `<x-sqexauth>` tag). **Create an account on this server** opens `create_user.php` in the same folder as the login page. Meteor ships that file beside `login.php` only; with `login/index.php`, ask the server's owner where to sign up.
2. It starts `ffxivgame.exe` from your game folder in a suspended state, with the launch argument the client expects (session id, language and region, encrypted with Blowfish).
3. While the game is suspended it sets two values **in the memory of the running game**: the lobby server address (the client only knows `lobby01.ffxiv.com`) and the clock value used for the lobby handshake. It first checks that both places contain what the 1.23b client has there, and refuses any other file.
4. If the CPU core limit is ticked, it applies the limit and skips the client's own request for every CPU (a 2-byte jump in memory, made only when the 15 bytes there are exactly what 1.23b has), then lets the game run.

Starting the game changes nothing on disk. Game files are only ever changed by the update, and only with the official patch files.

## Security notes

- Your password is sent to the login page you entered. With an `http://` address it travels unencrypted; that is fine for a server on your own PC or home network, but use a password you use nowhere else. A server reachable over the internet should offer `https://`.
- The password is never written to disk.
- Before the password is sent to an `http://` login page on another computer, the launcher asks once for that server, and remembers the answer **Yes** in its settings. Login pages on this PC (`localhost`, `127.0.0.1`) and `https://` pages are not asked about.
- The password goes only to that login page. If the page redirects, the launcher follows it only on the same server, over the same connection or from `http://` to `https://`. For any other address it stops and shows you the new one.

## Troubleshooting

For the causes and step-by-step fixes of the most common problems (game folder not found, patch sizes, the unencrypted-login question, the game closing after login, error 30002, a very busy graphics card, the game's 2 GB memory limit, ports and firewall), see [Troubleshooting and FAQ](docs/FAQ.md).

| What you see | What to do |
|---|---|
| "The game is not in this folder." / "Choose the folder the game is installed in." | Press **Browse...** and pick `ffxivgame.exe` or `ffxivboot.exe` in your game folder ([more](docs/FAQ.md#the-launcher-cant-find-my-game-folder)). |
| "Could not reach the login page" | The server's web server is not running, the address is wrong, or a firewall blocks it. Open the login page address in a browser to check. |
| "The login page answered with an error (HTTP ...)" | The web server runs, but refused the request or didn't find the page. 403: it probably allows only its own PC, so tell the server's owner. 404: the login page address is wrong. 500 and above: the server has a problem. |
| "The server answered: Error while connecting to the database" | The web server runs, but its database doesn't. Tell the server's owner. |
| "The login page has moved to ..." | The login page sent the launcher to another address, and your password was not sent there. If you trust that address, enter it as the login page under **Advanced settings**. |
| "The server address is too long" / "Enter the server address without http:// and without a port" | The game takes only a name or an IPv4 address of at most 19 characters. |
| "Incorrect username." / "Incorrect password." | These come from the server. Create the account first if you have none. |
| "The page answered, but it did not return a session id" | The address is not the server's login page. |
| "This ffxivgame.exe is not the 1.23b client" | The version file says 1.23b, but `ffxivgame.exe` is another build or was modified. Nothing was changed. Put the original 1.23b `ffxivgame.exe` back, or install the game again and update it. With `--checkgame` it can also mean that the game isn't updated yet. |
| "Patch files have the wrong size" | Those files are incomplete or not the official patch files. Get them again; nothing was changed. |
| "Patch files are missing from the patch location" | The folder or zip does not hold all the patches that are still needed. The message names them. |
| "... does not match its checksum" | The patch file named in the message is damaged. Get it again, then press **Update**. The files are checked before anything is changed. |
| "Another launcher is already updating this game folder" | Wait until the other launcher has finished, or close it. |
| "A program of the game is running" | Close the game, its configuration tool and its own launcher, then press **Update** again. |
| "ffxivgame.exe is missing" / "ffxivgame.exe is damaged" | Missing: press **Update...** to put it back; if it disappears again, look at your virus scanner. Damaged: put the original 1.23b file back. |
| "Windows does not allow changes in the game folder" | Run the launcher as administrator for the update. |
| "Windows wants administrator rights" | Right-click the launcher and choose **Run as administrator**. |
| The game starts, then says the lobby cannot be reached | The server's Lobby Server is not running or port 54994 is blocked. |
| The game closes right after the login button | Tick the [CPU core limit](#limit-the-game-to-n-cpu-cores). On a PC with 32 or more logical cores the limit only holds from 1.1.1 on, so update the launcher if yours is older ([more](docs/FAQ.md#the-game-closes-right-after-i-log-in)). |
| The graphics card runs at 100%, or the game stutters | Turn off background recording such as AMD's or Nvidia's **Instant Replay**, then check **Frame Rate Limit** in the game's own settings ([more](docs/FAQ.md#the-game-keeps-my-graphics-card-very-busy-or-doesnt-run-smoothly)). |
| Error 30002 when you choose a character | A server setting: the server owner sets `public_address` in the Lobby Server's config ([more](docs/FAQ.md#error-30002-when-i-choose-a-character)). |
| You reach character select, pick a character, and nothing more happens | The World Server is not running or port 54992 is blocked. On a Meteor server without the `public_address` setting, its `servers` table may point at an address your PC cannot reach (see the server's setup guide). |

To test a game folder without starting the game:

```powershell
.\ZodiarkLauncher.exe --checkgame "C:\path\to\FINAL FANTASY XIV" result.txt
```

This prepares the client exactly as for a real start, confirms the values arrived, and ends the process before it runs. The result is written to `result.txt`.

## Changes

Every version's changes, and how each was tested, are in the [change log](https://github.com/forty4ngels/zodiark-launcher/blob/main/CHANGELOG.md).

### 1.2.1 (24 December 2026)

Fixes from an audit of the whole launcher:

- **Updating:** a damaged patch file can no longer harm the game folder. Every patch file is checked completely before anything is changed.
- **Signing in:** the password stays with the login page you see, also when that page redirects.
- **Starting:** a start no longer fails now and then without a message.

If an update with an older version ever stopped with a checksum message, install the game again and update it afresh to be sure.

## Known issues

- **Nothing tells you when the game is already running.** The client allows only one copy of itself: a second start waits up to 10 seconds for the first one to end and then closes without a message.
- **The program and its installer are not code-signed,** so Windows SmartScreen may warn about an unknown publisher. Choose **More info** and then **Run anyway**. Only a code-signing certificate removes this warning.
- **A login page that accepts only TLS 1.3 cannot be reached** (tried on Windows 10). TLS 1.2 works, and nearly every web server offers it.
- **Some parts stay in the light Windows style:** the arrows of the CPU core box, message boxes, and the file and folder pickers. On Windows 10 before version 2004 the title bar stays light too.
- **Not tested yet:** an installation for all users, and a real high-resolution screen.

## Good to know

These are not faults of the launcher, or are meant to be this way:

- **No patch download.** The launcher only applies patch files you already have.
- **A server address has at most 19 characters,** because the client has room for no more. Use the IP address if the host name is longer.
- **Only the 1.23b `ffxivgame.exe` is accepted for Play.** Any other build is refused before anything is changed; update the game first.
- **Login pages are usually plain HTTP,** unless the server's owner puts them behind HTTPS (see [Security notes](#security-notes)).
- **The game can use at most 2 GB of memory,** because it is a 32-bit program. That has been enough in our tests, also with raised graphics settings ([more](docs/FAQ.md#the-game-can-only-use-2-gb-of-memory)).
- **Set the CPU core limit in the launcher, not in Task Manager.** The client counts the cores early, so a limit set after the start can come too late.
- **After an upgrade from the Calamity Launcher,** a taskbar pin or a shortcut you made yourself no longer works, because the program file has a new name. Make it again.

## License

MIT. See `LICENSE`.

FINAL FANTASY is a registered trademark of Square Enix Holdings Co., Ltd. This project is not affiliated with or endorsed by Square Enix.
