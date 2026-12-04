<div align="center">

Your quest for a perfect file manager for your PS4 ends here.
Welcome to FLÖDE.

<img src="image/flode-intro.gif" alt="Flöde" width="520" height="520">

**English** · [Português (Brasil)](README.pt-BR.md)

</div>

---

# Flöde

**A fast file manager for the PlayStation 4, made to be used from the couch with a controller, a touch pad, a phone or a computer.**

Flöde finds your files on your own network (a NAS, a computer, a file server), brings them to your console, installs them, copies them
between disks, keeps them organized and tells you, in plain words, what is happening and why when something goes wrong. It also
manages the USB disks plugged into the console, shows how your network is doing and can be used from any browser.

If you have never heard of a "file manager", think of it as the **Explorer of your PS4**, with a lot more built in.

---

## Contents

1. [Legal notice](#legal-notice)
2. [What is Flöde, in plain words?](#what-is-flöde-in-plain-words)
3. [What can I do with it?](#what-can-i-do-with-it)
4. [The tabs, one by one](#the-tabs-one-by-one)
5. [Using it without a controller](#using-it-without-a-controller)
6. [Languages, themes and comfort](#languages-themes-and-comfort)
7. [Safety: what Flöde never does by itself](#safety-what-flöde-never-does-by-itself)
8. [Privacy](#privacy)
9. [Requirements](#requirements)
10. [Installation](#installation)
11. [Getting started in five steps](#getting-started-in-five-steps)
12. [Controls](#controls)
13. [How it works](#how-it-works)
14. [Known limitations](#known-limitations)
15. [Third-party components](#third-party-components)
16. [License](#license)

---

## Legal notice

- **Flöde contains, hosts, distributes or links to no files, apps or other copyrighted content.** It is only a manager: you tell it where
  *your own* files are (a NAS, a computer, an FTP server, a USB disk) and it organizes them. It ships with no addresses either.
- Use it **only with files you own or have the right to use.**
- This repository gives **no instructions and no tools** for setting up, changing or unlocking a console.
- "PlayStation" and "PS4" are trademarks of Sony Interactive Entertainment Inc. Flöde is an independent project and is **not
  affiliated with, sponsored by or endorsed by** Sony. Other names belong to their owners and are used only to say what the
  program works with.
- The software is provided **as is**, without warranty of any kind. Keep your own copies of anything you care about.

## What is Flöde, in plain words?

Flöde is an application that runs on the PS4 and does one job: **to take care of files**.

- Your files usually live somewhere else: on a NAS, on a computer, on a server in your house. Flöde **reads those places** and shows
  what is there, with pictures, names and sizes, like a catalog.
- When you pick something, Flöde **downloads it**, as fast as your network allows, and **hands it to the console's own installer**.
- Everything that is already on the console, on its internal disk, on its extended storage or on USB disks, is **listed, counted and
  organized** in one place, so you always know what is where and how much room is left.
- When you want to **free space or keep a copy**, Flöde copies or moves files to a USB disk or to a network folder, checks that the
  copy is good and only then lets you remove the original.
- Around that, it has the tools a file manager should have: a real **file browser**, **accounts**, a **network test**, a **speed test**,
  a **VPN client**, live **statistics** and a **Help** with questions and answers inside the program.

Everything is built to be read at a glance on a TV: large text, clear colors, one bar for each thing that is happening and a footer that
always shows which button does what.

## What can I do with it?

| I want to... | Flöde does it by... |
|---|---|
| See what is on my servers | Adding **repositories** (HTTP, Samba or FTP). Each one is read and shown as a grid with cover, name, size and kind. |
| Download and install quickly | Downloading on **several connections at once**, in the right order (base, update, add-ons), and installing automatically if you want. |
| Download only what is missing | The **Update only** mode compares what you have with what the server offers. |
| Avoid duplicates from many servers | The **merged view** groups the same item found on several servers and can switch to the fastest link by itself. |
| Know exactly what is installed | The **Library** lists everything installed, grouped with its updates and add-ons, on the internal and the extended storage. |
| Free space on the console | **Moving an installation to a USB disk**: the files are copied, checked and replaced by links, and the console keeps opening them as before while that disk is connected. It can be undone with one choice. |
| Keep a copy | **Backups** to USB disks or to a network folder (Samba or FTP), with ordered folder names and a clear list of what each one holds. |
| Bring a copy back | **Reinstall from a backup**, or move and copy backups between USB disks. |
| See the space of every disk | The **Storage** tab: total, used and free of each disk, USB disks numbered from 0 to 7, format and eject. |
| Browse, copy, cut, paste, rename and delete files | The **Explorer**, with a write switch that protects the system areas by default. |
| Manage the console's users | The **Accounts** tab: see, rename, create, remove and change pictures (from a picture bank, the internet, files or your phone, with a crop tool). |
| Tidy the home screen | **Organize Home Screen** puts everything in folders and keeps it in alphabetical order, then reloads the screen. |
| Find out why the internet is slow | The **Network test** walks the whole path and says where the connection stops; the **Speed test** measures latency, download and upload. |
| Protect my traffic | The built-in **VPN client**, with automatic reconnection after an outage. |
| Watch the console | Live **statistics**: CPU, memory, temperatures, network and disks. |
| Use it from a phone or computer | The **web interface** and phone pages opened with QR codes. |
| Understand every failure | The **Log** writes one plain sentence for each event, in green, yellow or red, with the reason when something fails. |

## The tabs, one by one

Flöde is organized in tabs, like a browser. **L1** and **R1** switch between them. Some tabs only appear when they have something to show
(for example, *Backups* needs a USB disk chosen for backups). You can show, hide and reorder the tabs in *Settings*.

### Repositories
Your servers, read and shown as a grid. Each repository can be **HTTP** (a folder listing or a `catalog.json`), **Samba** or **FTP**.
You can test, enable, edit, clone, reorder and remove them. Items have covers, badges for the kind of content and the console generation,
and information about size and how many parts each one has. Search, sort and filter are always at hand.
The **merged view** puts the same item from several servers into one entry, reads the package header to be sure it is the same thing,
and can switch to the fastest link automatically.

### Transfers
Everything that is moving: downloads, uploads, copies and installations, each with its own bar, speed and time left. You can **pause,
resume, retry and cancel**, open a detail window for any transfer and clear finished ones by hand or automatically. Downloads can be
split into **several connections**, and you choose how the copy to a USB disk is done (queued for hard drives, in parallel for SSDs).
Optionally, a finished download is installed by itself.

### Library
Everything installed on the console, grouped with its updates and add-ons. From here you can start an item, see its files and
their sizes, **uninstall** (everything, only the update or only the add-ons), **make a backup**, and **move an installation to a USB
disk** (and back). Items moved to a USB disk carry a green tag with the number of the disk, and the filter button (R3) lets you
look only at one disk.

### Backups
What you have saved on your USB disks (or network folders): browse, rename folders by the package header, reinstall, copy or move
between disks, protect with a lock and delete. A filter shows only what fits in the space you have.

### Storage
One card per disk: the internal disk, the extended storage and each USB disk, with a bar and the total, used and free numbers.
Choose which USB disks are used for backups, set the numbering of the disks (0 to 7), **format** and **safely eject** a disk.

### Explorer
A two-pane file manager for the console and its USB disks: copy, cut, paste, rename, create folders and delete. Writing to the
internal and extended storage is **off until you allow it**, to protect the system.

### Accounts
The local users of the console with their pictures. Turn accounts on or off, create, rename and remove them, and change the picture from
a built-in bank, the internet, a file or your phone.

### Home screen
Shows and changes the order of the icons of the console's home screen, and can organize them into folders in alphabetical order.

### Network
A **live drawing of your network**: PS4, router, modem, provider, VPN, NAS and the internet, with the real data rate on every link.
From here you reach the **Network test**, the **Speed test**, the **VPN** and a glossary of the terms. See [Network tools](#network-tools).

### Statistics
The console and the program in real time: processor, memory, temperatures, network and disks, with small graphs.

### Commands
Restart, put to rest or shut down the console, and organize and reload the home screen, always asking before acting.

### Settings
Everything is explained right there: language, theme, sounds, keyboard, the tabs you want, repositories and their order, download and
install behavior, the order of copies to USB, the web server, a numeric lock, updates and more.

### Log
A plain-language history of what Flöde did: *"started the download of..."*, *"finished the copy of..."*, *"failed to copy ... Reason: ..."*.
Green is success, yellow is attention, red is failure.

### Help and About
A built-in **Help** with questions and answers by topic, searchable, with illustrations drawn like the real screens, and an **About** tab with
version and credits.

## Using it without a controller

- **Touch:** the screens respond to touch on the console's touch pad. Tap to select, drag to scroll.
- **Web interface:** turn on *Settings > Web server* and open the address shown there from any device on your network. The page follows the
  language of the console. Do not expose it to the internet.
- **Phone pages:** some actions show a QR code; scan it and finish on your phone (typing a long address, choosing a picture).
  These pages live only while the QR screen is open and use a random address.
- **Keyboard:** Flöde has its own on-screen keyboard and can also use the system one.

## Languages, themes and comfort

- **Seven languages:** English, Portuguese (Brazil), French, Spanish, German, Russian and Japanese.
- Themes, sounds when moving the cursor, a choice of the first tab to open and of which tabs to show.
- An optional **numeric lock** for the program.
- A **loading screen** with one bar for each thing being read in the background.
- Updates itself from this repository's releases, **asking before it installs anything**.

## Safety: what Flöde never does by itself

- It **never** uninstalls, deletes a backup, removes a USB disk, deletes an account or formats a disk **without asking**. Dangerous actions open a
  confirmation and the focus starts on the safe answer.
- It never deletes anything outside the folders it manages and never accepts `..` in a path.
- Remember: **there is no recycle bin**. What is deleted does not come back.
- When files are copied or moved, the original is **only touched after the copy is complete**, and an optional **SHA-256 check** can prove
  the copy is identical. If the check fails, Flöde asks what you want: check again, copy everything again, or give up and keep the original.
- It never contacts servers on its own that you did not configure (see [Privacy](#privacy)).
- Your VPN token, addresses and any personal data are created on **your** console. The program package carries none of them.

## Privacy

- Settings, repositories and credentials you type are stored **on the console**. There is no account on any server of this project and
  passwords are never shown in the web page.
- **Anonymous usage data (on by default; turn it off in *Settings > Version > Send anonymous data*):** when the program opens it sends one
  small message with a random ID created on the first run (not a serial number, not an account), the build number, the language and the
  firmware number. It does not send the IP address, the country or the city. It is only used to know which languages matter and to
  improve the program. With the setting off, nothing is sent.
- The program checks this repository's latest release to see whether a newer version exists, and asks before it downloads or installs anything.
- Apart from that, it talks only to what you configure: your servers and devices and, if you turn them on, the VPN provider and the optional
  picture downloads.

## Requirements

- A PlayStation 4 that its **owner** has set up to run additional apps. Flöde was developed and tested on one console and firmware version; others are untested.
- A local network. For repositories: an **HTTP** server, **Samba (SMB1)** or **FTP**. Use **IP addresses**, not host names.
- Optional: a USB disk formatted as **exFAT** (FAT32 cannot hold files over 4 GB) for copies and moves.
- Optional: a VPN account, only if you want the built-in VPN.

## Installation

1. Download the package of the latest version from the [**Releases**](../../releases/latest) page of this repository.
2. Install it with the method you normally use for your own apps.
3. Open **Flöde**. On the first start it shows a loading screen while it prepares its companion agent and reads your repositories, disks and network.

## Getting started in five steps

1. **Add a repository:** *Settings > Repositories > Add*. Choose the type and type an address such as `smb://192.168.1.10/folder` or `ftp://192.168.1.20/files`.
2. Open **Repositories**, pick an item and download it. Follow it in **Transfers**.
3. With *install automatically* on, each package is installed as soon as it arrives. Otherwise, confirm when asked.
4. To keep copies: in **Storage**, choose a USB disk for backups; then, in **Library**, hold **Square** on an item.
5. To free space: in **Library**, select the items, press **OPTIONS** and choose **Move selected item(s)**. The options show the space of
   every place; choosing a USB disk moves, choosing the internal or extended storage brings the files back.

## Controls

| Button | Action |
|---|---|
| **Cross** | Open / confirm |
| **Circle** | Back / cancel |
| **Square** | Main action of the screen (tap) and copy / more (hold) |
| **Triangle** | Secondary action of the screen |
| **L1 / R1** | Previous / next tab |
| **L2 / R2** | Previous / next page |
| **R3** | Filter by storage place (Library) |
| **OPTIONS** | Menu of the screen |
| **Touch pad** | Search and touch navigation |

The buttons that matter on each screen are always shown in the footer.

## Network tools

Open the **Network** tab. **Triangle** runs the *Network test*, **Circle** opens the *Speed test* and **OPTIONS** has both, plus the traffic colors,
the topology components and a glossary.

### Network test
It walks the path from the console to the internet, step by step, and ends with a report anyone can read:

| Step | Question |
|---|---|
| 1 | Did the PS4 get a network (IP, router, DNS)? |
| 2 | Does the router answer? |
| 3 | Does the internet answer by number? |
| 4 | Does DNS work? |
| 5 | Are site names found? |
| 6 | Does the secure connection (HTTPS) open? |
| 7 | Can the program really download? |
| 8 | Are the date and time of the console right? |
| 9 | How fast is a quick download? |
| 10 | If the VPN is on: does the tunnel carry the connection? |

Five blocks (**PS4 > Router > Modem / provider > DNS > Secure sites**) turn green, yellow or red, and the first red one is **where the signal stops**.
Under them, a plain-language verdict says what to do: restart the modem, change the DNS, fix the clock, turn off a filter. The same report goes to the
Log. The test always ends by itself, after at most 75 seconds.

### Speed test
Latency, jitter, download and upload through the same path the program uses for its own traffic (through the VPN when it is on), with live
graphs, the server used and the time it would take to download 1, 10 and 50 GB.

### VPN
A built-in client based on the WireGuard protocol that works with the main providers. It reconnects by itself after an internet outage,
tries another nearby server if one does not answer, and lets you choose the server **before** connecting.

## How it works

The application runs in a restricted area of the console. To list what is installed, use USB disks and call the installer, it relies on a small
companion program, the **agent**, which runs on the console with more permissions and answers HTTP requests on the console itself.

```
+-------------------------------+      HTTP (console only)       +------------------------------+
|  Flöde (application, C++)     | -----------------------------> |  Agent (C)                   |
|  SDL2 interface, downloads,   |                                |  installed items, installer, |
|  repositories, VPN, web page  | <----------------------------- |  USB disks, system actions   |
+---------------+---------------+                                +------------------------------+
                | HTTP / Samba (SMB1) / FTP
                v
      your NAS, computer or server
```

The application starts the agent by itself when it needs it. The interface is drawn with SDL2; the screens, the web page and the phone pages share
the same translations.

## Known limitations

- SMB support is **SMB1 only**; modern servers must allow it.
- Some actions depend on the agent and on the console's system software; an older agent shows a clear message instead of failing.
- Power actions are requests to the console's system software and may behave differently on other firmware.
- A moved installation opens only while its USB disk is connected.

## Third-party components

Flöde is built with, and thanks, these projects. Each keeps its own license; please read them in their own repositories.

- SDL2 (libsdl-org)
- libwebp (Google)
- stb libraries (Sean Barrett)
- SQLite
- Noto Sans (Google), under the SIL Open Font License
- The WireGuard protocol (WireGuard is a registered trademark of Jason A. Donenfeld)
- LLVM / clang

## License

See the `LICENSE` file at the root of the repository. Third-party components keep their own licenses.
