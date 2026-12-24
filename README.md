<p align="center"><img src="docs/banner.jpg" alt="HellperShielder — Protect. Clean. Take control." width="100%"></p>

<p align="center">
  <b>Antivirus scanner · Uninstaller · Startup manager · Junk cleaner</b><br>
  A second line of defence for Windows 10 / 11, in 11 languages.
</p>

<p align="center">
  <a href="https://github.com/Hellper004/HellperShielder/releases/latest/download/HellperShielder-Setup.exe"><b>⬇ Download HellperShielder-Setup.exe</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/Hellper004/HellperShielder/releases">All releases</a>
  &nbsp;·&nbsp; <a href="README.ru.md">Русский</a>
</p>

> **Keep Microsoft Defender on.** HellperShielder works *alongside* your antivirus, it does not replace it.
> It has no kernel driver, so it checks a file after it appears on disk rather than blocking it beforehand.

## Trailer

https://github.com/user-attachments/assets/be275e3e-dd64-42b1-bcbc-4de5b7befb40

## Contents
[Features](#features) · [Install](#install) · [How protection works](#how-protection-works) · [Privacy](#privacy) · [Limitations](#limitations)

## Features

### Home — your protection at a glance
![Home screen](docs/screenshots/home.png)

The big shield shows whether real-time checking is on, and lets you switch it with one click. Below it: the number of
known malicious file hashes, the date of the last database update and how many files are in quarantine.
**Quick actions** scan a folder or a single file, open the startup list or update the virus database.

### A clear choice when something is found
![Threat window](docs/screenshots/threat.png)

When a threat is detected, a window appears in the middle of the screen: **Delete** or **Keep** (with an "are you sure?"
question), plus **Quarantine** while the file is not there yet. **A confirmed threat is deleted if you do not answer within
10 seconds.** Files found by the protection service are already in quarantine when the window opens. *(The file in this picture is a harmless demo sample.)*

### Scan — files, installers, folders
![Scan log](docs/screenshots/scan.png)

Scan anything on demand and read the log: what was checked, what was found and why. Here the program flags
`invoice.pdf.exe` — a program pretending to be a document.

### Quarantine — isolated, but not lost
![Quarantine](docs/screenshots/quarantine.png)

Quarantined files are stored scrambled so they cannot run. Restore a false alarm or delete a threat for good.

### Apps — uninstall it completely
![Installed programs](docs/screenshots/apps.png)

See installed programs with size, publisher and date, sort and search them, tick several at once.
**Uninstall** runs each program's own uninstaller and then offers the leftover files and registry entries.
**Force** skips the uninstallers, closes the programs and removes what you confirm.
Files go to the Recycle Bin and registry keys are backed up first. Microsoft Store apps are not listed.

### Startup — boot only what you need
![Startup programs](docs/screenshots/startup.png)

Everything that starts with Windows from the registry and Startup folders. Switch entries off and on again
without deleting anything, open their location, or check them for viruses.

### Cleanup — win back disk space
![Junk cleaner](docs/screenshots/cleanup.png)

Temporary files, crash dumps, thumbnail, shader and browser caches, with sizes shown before anything is removed.
Extra rules come from the community [Winapp2](https://github.com/MoscaDotTo/Winapp2) database and are never ticked
by default. Passwords, cookies, documents and the desktop are left alone. **Cleaned files are deleted permanently.**

### Settings — your rules, your timing
![Settings](docs/screenshots/settings.png)

- Choose one of **11 languages**: English, Русский, Українська, Deutsch, Français, Español, Português, Italiano, Polski, Türkçe, 中文.
- Turn virus checking off, pause it with a **timer**, or set quiet hours.
- Schedule **automatic cleanup** (daily to monthly). It is off until you enable it.
- Check for program updates and report a problem.

### About
![About](docs/screenshots/about.png)

A short description of everything the program can do, inside the program itself.

### Tray icon
Closing the window keeps HellperShielder next to the clock. Right-click the icon to scan, open any section,
update the database, pause protection (15 minutes, 1 hour or until you turn it back on) or exit.

## Install
![Installer](docs/screenshots/setup.png)

1. Download [HellperShielder-Setup.exe](https://github.com/Hellper004/HellperShielder/releases/latest/download/HellperShielder-Setup.exe) (about 14 MB).
2. Run it, pick your language and folder, press **Install**.

- Requires 64-bit Windows 10 or 11. Nothing else to install.
- The installer is not code-signed, so Windows SmartScreen may warn about an unknown publisher.
- **The installer (and the update to 0.0.12) asks for administrator rights**, installs a Windows service
  (`HellperShielderService`) and turns on [Microsoft Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)
  (the built-in Windows feature, or a download from Microsoft). By installing or updating you accept the
  [Sysmon licence](https://learn.microsoft.com/sysinternals/license-terms). They cannot be switched off inside the program.
  Windows may need a restart before Sysmon events start to arrive.
- Remove HellperShielder any time from Windows **Installed apps**.
- The program checks for a new version when it starts; downloaded updates are verified against the author's signature.

## How protection works

| Layer | What it does |
|---|---|
| **AMSI** | Asks your installed antivirus (e.g. Defender) through the standard Windows interface |
| **Hash database** | SHA-256 hashes of known malicious files, updated weekly |
| **Rules** | Pattern rules shipped with the program |
| **YARA rules** | The open [YARA Forge](https://github.com/YARAHQ/yara-forge) core set, run by [YARA](https://github.com/VirusTotal/yara); the service downloads both from GitHub and refreshes the rules weekly |
| **Behaviour** | Stops a program that mass-creates ransomware-style files and dangerous commands (deleting backups, disabling Defender or recovery, clearing logs); warns about suspicious autorun entries |
| **Heuristics** | Program structure, packing, digital signature, double extensions |
| **Archives** | Looks inside ZIP and Office files, guards against zip bombs |
| **Decoy files** | Raise an alarm if something tampers with them, a typical ransomware sign |

The protection service starts with Windows and, using Sysmon events, checks new executable files wherever they appear.
New files in Downloads, on the Desktop and in Temp are checked right away. A downloaded program is paused while it
is being checked when you launch it, and a malicious one is stopped.

Hash data: by default the public list [romainmarcoux/malicious-hash](https://github.com/romainmarcoux/malicious-hash);
with your own free abuse.ch key, [MalwareBazaar](https://bazaar.abuse.ch/).

## Privacy
- Your files are not uploaded: the hash, rule and heuristic checks run on your PC. (Your installed antivirus, reached through AMSI, follows its own settings.)
- The program connects to the internet to download databases and to check for updates.
- **Crash reports are on by default:** after a crash, a technical report (crash log, program and Windows version, with user and computer names masked) is sent to the author. You can turn this off under **Report a problem**.
- A problem report you write yourself is shown to you before it is sent.

## Limitations
- No kernel driver: it cannot block a file before it exists on disk, and a launched program may run for a fraction of a second before it is paused.
- Programs running as administrator cannot always be stopped; you get a warning instead.
- RAR, 7z, ISO and MSI contents are not unpacked. Files over 100 MB are checked by hash only.
- No firewall, web protection, rootkit or memory scanning.

## Feedback
Use **Settings → Report a problem** in the program, or open an [issue](https://github.com/Hellper004/HellperShielder/issues).
