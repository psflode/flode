<div align="center">

# Flöde

**A fast, touch- and controller-friendly app library and file manager for PlayStation 4**

Browse the packages on your own servers, install and organize your apps, manage USB disks, check your network and use it all
from the console, a phone or a computer.

[![Latest release](https://img.shields.io/github/v/release/psflode/flode?label=release&color=41cdf0)](https://github.com/psflode/flode/releases/latest)
![Platform](https://img.shields.io/badge/platform-PlayStation%204-1f6feb)
![Languages](https://img.shields.io/badge/languages-7-3fb950)

**English** · [Português (Brasil)](README.pt-BR.md)

<img src="docs/screenshots/01-repositories.png" alt="Flöde: the Repositories tab with a grid of apps" width="860">

</div>

---

## Contents

1. [Important notice](#important-notice)
2. [Highlights](#highlights)
3. [Screens](#screens)
4. [Features in detail](#features-in-detail)
5. [Requirements](#requirements)
6. [Installation](#installation)
7. [Getting started](#getting-started)
8. [Controls](#controls)
9. [Network tools](#network-tools)
10. [Web interface and phone pages](#web-interface-and-phone-pages)
11. [Privacy](#privacy)
12. [How it works](#how-it-works)
13. [Building from source](#building-from-source)
14. [Known limitations](#known-limitations)
15. [Third-party components](#third-party-components)
16. [License](#license)

---

## Important notice

- **Flöde contains, hosts, distributes or links to no apps or other copyrighted content.** It is only a manager: you tell it where *your own*
  files are (a NAS, a computer, an FTP server, a USB disk) and it organizes them.
- Use it **only with content you own or have the right to use.**
- Flöde is meant for a console that its **owner** has set up to run additional apps. This repository gives no instructions
  and no tools for setting up a console.
- "PlayStation" and "PS4" are trademarks of Sony Interactive Entertainment Inc. Flöde is an independent project and is **not
  affiliated with, sponsored by or endorsed by** Sony. Other names belong to their owners and are used only to say what the
  program works with.
- The software is provided **as is**, without warranty of any kind. Keep your own copies of anything you care about.

## Highlights

- **Repositories:** list the packages of servers you run (**HTTP**, **Samba** or **FTP**) with cover, count and size, and download them
  on several connections at once.
- **One-step install:** downloaded packages go to the system installer in the right order (base, update, add-ons).
- **Library:** everything installed, grouped by app with its update and add-ons, on the internal and extended storage.
- **Storage and USB:** space of every disk, copy apps to a USB disk or to a network folder, move between disks, format and eject.
- **Network tab:** a live map of the traffic, a built-in VPN client, a **speed test** and a **network test** that tells you, in plain words,
  where a connection problem is.
- **Control from anywhere:** a web interface and QR-code phone pages.
- **Made for the couch:** controller, touch pad, on-screen keyboard, themes and sounds; **7 languages**.

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/02-library.png" alt="Library tab with installed apps, two of them marked"><br><sub><b>Library</b> - installed apps with their packages and sizes.</sub></td>
    <td width="50%"><img src="docs/screenshots/03-transfers.png" alt="Transfers tab with downloads, an upload and an installation in progress"><br><sub><b>Transfers</b> - downloads, uploads and installs, each with its own bar and speed.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/04-storage.png" alt="Storage tab with the internal disk, two USB disks and the extended storage"><br><sub><b>Storage</b> - space of every disk and what is on it.</sub></td>
    <td width="50%"><img src="docs/screenshots/07-settings.png" alt="Settings tab"><br><sub><b>Settings</b> - language, theme, transfers, web interface and more.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/05-network-test.png" alt="Network test report with five green blocks: PS4, router, modem and provider, DNS, secure sites"><br><sub><b>Network test</b> - finds where the connection stops.</sub></td>
    <td width="50%"><img src="docs/screenshots/06-speed-test.png" alt="Speed test with latency, download and upload cards and live graphs"><br><sub><b>Speed test</b> - latency, download and upload with live graphs.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/08-help.png" alt="Help tab with questions and answers by topic"><br><sub><b>Help</b> - questions and answers inside the program.</sub></td>
  </tr>
</table>

> The screens above are illustrations made with fictional app names. They show the real layout, colors and texts of the program.

## Features in detail

### Repositories and downloads
- Add servers of type **HTTP** (directory listing or a `catalog.json`), **Samba (SMB1)** or **FTP**; test, enable, edit, clone, reorder and remove them.
- A **merged view** groups the same app found on several servers and can switch to the fastest link by itself.
- Downloads can be split into **several connections** (block size and connection count are adjustable), paused, resumed and retried.
- *Update only* mode downloads and installs just what is missing.

### Library, storage and copies
- Installed apps grouped with their updates and add-ons; start, uninstall (everything, only the update or only the add-ons) and see the files.
- **Copy** an installed app to a USB disk or to a Samba/FTP folder, always with the same two questions: copy everything or only what is missing, then where to.
- Reinstall from a copy, move or copy between USB disks, rename folders and files by the package header.
- **Save data:** list, copy, restore and clone.
- **Explorer:** a file manager with copy, cut, paste, rename and delete, and a write switch that protects system areas.
- **Storage tab:** space per disk, numbered USB disks, format and eject.

### Accounts and home screen
- See the console's local users with their pictures, rename them, and choose a new picture from a bank, the internet, files or your phone (with a crop tool).
- Organize the order of the icons on the home screen.

### Network
- **Network tab:** a live topology drawing (PS4, router, modem, provider, VPN, NAS and the internet) with the real data rate on each link.
- **VPN:** a built-in WireGuard-based client (NordVPN or Proton VPN) with automatic reconnection after an internet outage.
- **Speed test**, **network test** and a **Log** that explains every failure. See [Network tools](#network-tools).

### Statistics and tools
- Live **statistics** of the console and of the program: CPU, memory, temperatures, network and disks.
- A **Log** tab with a plain sentence for each event, painted green, yellow or red.
- Commands to restart the program, refresh the home screen and more.

### Comfort
- Seven languages: English, Portuguese (Brazil), French, Spanish, German, Russian and Japanese.
- Themes, sounds, touch support, an optional numeric lock, and a **Help** tab with questions and answers.
- The program updates itself from this repository's releases, asking before it installs anything.

## Requirements

- A PlayStation 4 console set up by its owner to run additional apps. Flöde was developed and tested on one console and firmware; others are untested.
- A local network. For repositories: an **HTTP** server, **Samba (SMB1)** or **FTP**. Use **IP addresses**, not host names.
- Optional: a USB disk formatted as **exFAT** for copies (FAT32 cannot hold files over 4 GB).
- Optional: a NordVPN or Proton VPN account, only if you want the built-in VPN.

## Installation

1. Download the package of the latest version from the [**Releases**](https://github.com/psflode/flode/releases/latest) page.
2. Install it with the method you normally use for your own apps.
3. Open **Flöde**. On the first start it shows a loading screen while it prepares its companion agent and reads your repositories, disks and network.

Identifiers: Title ID `FLDE00001`, Content ID `IV0000-FLDE00001_00-FLODE00000000001`.

## Getting started

1. **Add a repository:** *Settings > Repositories > Add*. Choose the type and type an address such as `smb://192.168.1.10/folder` or `ftp://192.168.1.20/pkg`.
2. Open **Repositories**, pick an item and download it. Follow it in **Transfers**.
3. With *automatic installation* on, each package is installed as soon as it arrives.
4. To keep copies of what you installed: in **Storage**, choose a USB disk for copies; then, in **Library**, hold Square on an app.

## Controls

| Button | Action |
|---|---|
| **Cross** | Open / confirm |
| **Circle** | Back / cancel |
| **Square** | Main action of the screen (tap) and copy / more (hold) |
| **Triangle** | Secondary action of the screen |
| **L1 / R1** | Previous / next tab |
| **L2 / R2** | Previous / next page |
| **OPTIONS** | Menu of the screen |
| **Touch pad** | Search and touch navigation |

The useful buttons of each screen are always shown in the footer.

## Network tools

Open the **Network** tab. **Triangle** runs the *Network test*, **Circle** opens the *Speed test* and **OPTIONS** has both, plus the traffic colors, the topology components and the glossary.

### Network test
It walks the path from the console to the internet, layer by layer, and ends with a report anyone can read:

| Step | Question |
|---|---|
| 1 | Did the PS4 get a network (IP, router, DNS)? |
| 2 | Does the router answer? |
| 3 | Does the internet answer by number? |
| 4 | Does DNS work? (asked directly to your DNS servers) |
| 5 | Are site names found? |
| 6 | Does the secure connection (HTTPS) open? |
| 7 | Can the program really download? |
| 8 | Are the date and time of the console right? |
| 9 | How fast is a quick download? |
| 10 | If the VPN is on: does the tunnel carry the connection? |

Five blocks (**PS4 > Router > Modem / provider > DNS > Secure sites**) turn green, yellow or red, and the first red one is **where the signal stops**.
Under them, a plain-language verdict says what to do: restart the modem, change the DNS, fix the clock, turn off a filter... The same report goes to the Log.
The test always ends: it stops by itself after at most 75 seconds.

### Speed test
Latency, jitter, download and upload through the same path the program uses for its own traffic (through the VPN when it is on), with live graphs, the server and data center used, and the time it would take to download 1, 10 and 50 GB. It can run by size, by time, or with the program's standard. When it fails, the Log names the reason and runs the same layer-by-layer investigation.

## Web interface and phone pages

Turn on *Settings > Web server* and open the address shown there from any device on your network. The page follows the language of the console. Phone pages (opened with QR codes) live only while the QR screen is open and use a random address.

Do not expose the web interface to the internet.

## Privacy

- Settings, repositories and credentials you type are stored **on the console**. There is no account on any server of the project, and passwords are never shown in the web page.
- **Anonymous usage data (on by default; turn it off in *Settings > Version > Send anonymous data*):** when the program opens it sends one small message with a random ID created on the first run (not a serial number, not an account), the build number, the language and the firmware number. It does not send the IP address, the country or the city: the server works out the country and the approximate city from the connection and does not keep the IP address. It is only used to know where the program is used and to improve the languages. With the setting off, nothing is sent.
- The program checks this repository's latest release to see whether a newer version exists, and asks before it downloads or installs anything.
- Apart from that, it talks only to what you configure: your repositories and devices, and, if you turn them on, the VPN provider and the optional picture downloads.

## How it works

The application runs in a restricted area that only sees `/data`. To list installed apps, use USB disks and call the installer it relies on a small companion program, the **agent**, which runs on the console with more permissions and answers HTTP requests on the console itself.

```
+-------------------------------+      HTTP (console only)       +------------------------------+
|  Flöde (application, C++)     | -----------------------------> |  Agent (C)                   |
|  SDL2 interface, downloads,   |                                |  installed apps, installer,  |
|  repositories, VPN, web page  | <----------------------------- |  USB disks, system actions   |
+---------------+---------------+                                +------------------------------+
                | HTTP / Samba (SMB1) / FTP
                v
      your NAS, computer or server
```

The application starts the agent by itself when it needs it. The interface is drawn with SDL2; the screens, the web page and the phone pages share the same translations.

## Building from source

Windows is the supported build host.

1. Install the **OpenOrbis PS4 toolchain**, **LLVM/clang 18** and a **.NET** runtime.
2. Run `build_check.ps1`. It compiles every source file, checks that nothing stale was linked, scans the package for personal data (addresses, tokens, e-mails), builds the package and validates it.
3. The agent has its own build script.

The illustrations of this README are produced by `tools/make-readme-screens.py` (needs `pip install pillow`).

## Known limitations

- SMB support is **SMB1 only**; modern servers must allow it.
- Some actions depend on the agent and on the console's system software; an older agent shows a clear message instead of failing.
- Power actions are requests to the console's system software and may behave differently on other firmware.

## Third-party components

Flöde is built with, and thanks, these projects. Each keeps its own license; please read them in their own repositories.

- OpenOrbis PS4 Toolchain
- SDL2 (libsdl-org)
- libwebp (Google)
- stb libraries (Sean Barrett)
- SQLite
- Noto Sans (Google), under the SIL Open Font License
- The WireGuard protocol (WireGuard is a registered trademark of Jason A. Donenfeld)
- LLVM / clang

## License

See the `LICENSE` file at the root of the repository. Third-party components keep their own licenses.
