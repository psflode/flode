<div align="center">

<img src=".github/sample_00_loading.jpg" alt="Flöde" width="520">

### A fast, controller-friendly **file and library manager** for PlayStation 4

Organize **your own** files, backups, saves and disks from the couch, a phone or a computer.

[![Latest release](https://img.shields.io/github/v/release/psflode/flode?style=for-the-badge&label=Download&color=41cdf0)](https://github.com/psflode/flode/releases/latest)
![Platform](https://img.shields.io/badge/PlayStation%204-1f6feb?style=for-the-badge)
![Languages](https://img.shields.io/badge/7%20languages-3fb950?style=for-the-badge)

**English** · [Português (Brasil)](README.pt-BR.md)

[What it does](#what-it-does) · [Screens](#screens) · [Install](#install) · [Legal notice](#legal-notice)

<img src=".github/sample_02_library.jpg" alt="Flöde: the Library tab" width="100%">

</div>

> [!IMPORTANT]
> **Flöde comes with NO games, NO apps and NO links to any of them.** It ships empty. It is only a manager for files
> that **you** already own: it looks at your own folders, your own servers and your own disks, and helps you keep them
> tidy. Nothing in it is hosted, distributed or indexed by the author.

## What it does

- **Library:** everything installed on the console, grouped with its updates and add-ons, with sizes and storage.
- **Your own servers:** list the files of a folder, NAS or computer you run (HTTP, Samba or FTP) and copy them over.
- **Backups and saves:** copy to USB disks or a network folder, restore, clone, and see at a glance which backups are outdated.
- **Storage and files:** space of every disk, a two-pane file manager, USB disks and formatting.
- **Network tools:** a live map of your connection, a speed test and a plain-words network test.
- **Control from anywhere:** a web page and phone pages opened by QR code.
- **Made for the couch:** controller, touch pad, themes, sounds and **7 languages** (English, Português, Français, Español, Deutsch, Русский, 日本語).

## Screens

<table>
  <tr>
    <td width="50%"><img src=".github/sample_03_game_files.jpg" alt="Files of an installed item"><br><sub><b>Library</b>: what is installed and which files it has.</sub></td>
    <td width="50%"><img src=".github/sample_04_saves.jpg" alt="Saves tab"><br><sub><b>Saves</b>: the saves on the console and where their backups are.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/sample_05_explorer.jpg" alt="Explorer tab"><br><sub><b>Explorer</b>: a two-pane file manager.</sub></td>
    <td width="50%"><img src=".github/sample_06_storage.jpg" alt="Storage tab"><br><sub><b>Storage</b>: space of the internal disk and USB disks.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/sample_07_network.jpg" alt="Network tab with the live topology"><br><sub><b>Network</b>: a live map of your connection.</sub></td>
    <td width="50%"><img src=".github/sample_08_statistics.jpg" alt="Statistics tab"><br><sub><b>Statistics</b>: the console and the program, live.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/sample_09_settings.jpg" alt="Settings tab"><br><sub><b>Settings</b>: language, theme, clock and more.</sub></td>
    <td width="50%"><img src=".github/sample_10_help.jpg" alt="Help tab"><br><sub><b>Help</b>: questions and answers inside the program.</sub></td>
  </tr>
</table>

> Screenshots were edited to hide personal data (addresses, dates and names).

## Install

1. Download the package from the [latest release](https://github.com/psflode/flode/releases/latest).
2. Install it the way you normally install your own apps.
3. Open **Flöde**. The first start prepares everything and reads your disks and network.

You need a PlayStation 4 that its owner has set up to run additional apps, and, optionally, an exFAT USB disk for backups.
This repository gives no instructions and no tools for setting up a console.

## Using it

Add the address of **your own** server in *Settings > Repositories* (for example `smb://192.168.1.10/folder`), and follow
the help inside the program. The footer of every screen shows the buttons that work there.

## Legal notice

> [!WARNING]
> **Read this before using Flöde.**

- Flöde is a **file-management tool**. It **contains, hosts, distributes or links to no games, apps or any copyrighted
  content**, and the author does not provide, suggest or endorse any source for them.
- **You are fully responsible for what you do with it**: for the files you add, the places you connect it to and how
  you use it. Use it only with content you own or have the right to use, and follow the laws of your country.
- The author **takes no responsibility**, legal or otherwise, for any use of the software, for any content handled with it
  or for any damage, data loss or consequence of using it. The software is provided **"as is"**, without warranty of any
  kind. Keep your own copies of anything you care about.
- "PlayStation" and "PS4" are trademarks of Sony Interactive Entertainment Inc. Flöde is an independent project and is
  **not affiliated with, sponsored by or endorsed by** Sony. Other names belong to their owners.

## Privacy

Settings and credentials stay **on the console**; there is no account on any server of the project. Anonymous usage data
is on by default and can be turned off in *Settings > Version*; with it off, nothing is sent. The program asks before it
downloads or installs anything.

## Third-party components

OpenOrbis PS4 Toolchain, SDL2, libwebp, stb, SQLite, Noto Sans (SIL Open Font License), the WireGuard protocol and
LLVM/clang. Each keeps its own license.

## License

See the `LICENSE` file. Third-party components keep their own licenses.
