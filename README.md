# Paneless downloads

Paneless runs Windows programs on Linux. Install one the way you would on Windows, by double-clicking its .exe or .msi, and it shows up in your Linux menu. It is free, with no account, ads or tracking.

Get the newest version from [Releases](https://github.com/devliquid/paneless-releases/releases/latest): `Paneless-amd64.deb`. Double-click it, or run `sudo apt install ./Paneless-amd64.deb`.

**How it works**

- Programs first run without any Windows, with the help of [Wine](https://www.winehq.org). Paneless fetches Wine once (99 MB) and adds missing parts, such as Visual C++ or .NET, by itself.
- Some programs only work with real Windows. For those, Paneless can keep a slimmed-down Windows hidden in the background; you only see the windows of its programs. That is optional. It takes about 45 minutes to set up, without clicks, and about 20 GB of disk space.
- The hidden Windows needs its own license. You can use Microsoft's own 90-day trial of Windows 11 Enterprise, or your own Windows 10 or 11 Pro, Enterprise or Education with its key. After 90 days the trial has to be set up again. Windows Home does not work.

**What it needs**

- Linux Mint 22 or Ubuntu 24.04, 64-bit. It was tested on Linux Mint 22.3; other systems are untried.
- For the hidden Windows: a processor with virtualization turned on, 8 GB of memory or more.

**What to expect**

- Of 40 popular programs we tried, 34 install and open without Windows, such as Firefox, LibreOffice, GIMP, OBS Studio, Blender, Krita, Telegram, Slack, WinRAR, TeamViewer and UltiMaker Cura. Paint.NET and Acrobat Reader need the hidden Windows. Chrome, Spotify, Epic Games Launcher and Everything do not work; Paneless points to what to use on Linux instead.
- Not tried yet: signing in, calls, recording, games, sound, Microsoft Office and Photoshop.
- Not for games with cheat protection or for heavy 3D work: the hidden Windows has no 3D graphics card.
- Printing from the hidden Windows is not connected yet.
- When a program can't work, Paneless says why and what to try next.
- Windows programs see only the folders you share: your Downloads, Documents, Desktop and Pictures at first. You can change that in Settings. This protects your files, but it is no jail: a harmful program could still read your screen and keyboard. Only install programs you trust.
- To remove everything, first use "Remove all" and "Remove Windows" in Settings, then uninstall Paneless.

Paneless tells you when a new version is out, and every update is checked against its SHA-256 file. Windows is a trademark of Microsoft. Paneless is not made or endorsed by Microsoft or the Wine project. The open-source parts it uses are listed in `LICENSES.txt`.

More free apps: https://games.kb3dprints.com/#apps
