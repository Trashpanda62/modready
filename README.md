# ModReady

**The Bannerlord dependency modules every modern mod needs, in one download.**
Ships `Bannerlord.Harmony`, `Bannerlord.UIExtenderEx`, `Bannerlord.ButterLib`,
and `Bannerlord.MBOptionScreen` (MCM) — clean-room
ModReady builds, written for ModReady (see Licensing).

**Get it:** [Nexus](https://www.nexusmods.com/mountandblade2bannerlord/mods/11274) ·
[Steam Workshop](https://steamcommunity.com/profiles/76561198087292666/myworkshopfiles/?appid=261550) ·
[Releases here](https://github.com/Trashpanda62/modready/releases)
**Support the work / commission a mod:** [patreon.com/Trashpanda62](https://www.patreon.com/Trashpanda62?utm_source=github)

## What is in the download

The Nexus zip has five module folders: `ModReady` plus the four dependency modules
(`Bannerlord.Harmony`, `Bannerlord.UIExtenderEx`, `Bannerlord.ButterLib`,
`Bannerlord.MBOptionScreen`). The Steam Workshop has the four dependency modules as
four items. Both builds are the same files.

## Second-copy warning (1.2.2)

At the main menu ModReady checks whether a second copy of Harmony, UIExtenderEx,
ButterLib or MCM is active (for example ModReady's Harmony in `Modules` plus another
Harmony item from the Steam Workshop). If so, a pop-up names the copy and says which
one to remove. Details are in `runtime.log` and `duplicate-libraries.log` next to it.
ModReady's own modules, disabled mods and a missing original BUTR copy never trigger
it. Source: `framework/src/ModReady.Foundation/DuplicateLibraryDetector.cs`.

## BLSE: optional, not bundled

ModReady loads on its own through the game's **native launcher**, so BLSE is **not**
required. BLSE is still recommended for better crash reports and the early loading some
other mods rely on. Get it from its
[Nexus page](https://www.nexusmods.com/mountandblade2bannerlord/mods/1) if you want it.
It is not bundled because re-hosting BLSE's executables gets a download flagged unsafe
by Nexus's malware scanner.

## Layout

```
framework\              The source repo (own git) — all module code + build scripts
workshop\               Steam Workshop update XMLs + upload .bat
docs\                   Release texts, runbooks
```

## Build it

```powershell
cd C:\dev\modready\framework
# stage dist\Modules\ + the 5-folder bundle zip (release-gated):
powershell scripts\Build-Phase1.ps1 -Version <X.Y.Z> -SkipDeploy
# slice the 4 standalone dependency zips from the same staged tree:
powershell scripts\Package-Optional-Deps.ps1 -Version <X.Y.Z>
```

Artifacts land in `framework\dist\` (git-ignored). No installer: Nexus flags
`.exe` uploads, so distribution is zips only.

## Install (for users)

1. Extract `ModReady-v<ver>.zip`'s `Modules` folder into your Bannerlord folder
   (the one containing `bin` and `Modules`), merging when asked.
2. Enable Harmony, UIExtenderEx, ButterLib, MCM and ModReady in the launcher, then
   your other mods, then Play. Use the native launcher, or BLSE (optional).
3. Do not also install the original BUTR copies of the same four modules.

The launcher sorts these by their declared dependencies, so the four libraries end up
above your other mods.

## Ship

Distribute on **Nexus** as the manual-install **zips** (no executables → not
flagged): the 5-folder bundle + 4 optional dependency zips from `framework\dist\`.
Full runbook: `framework\docs\SHIP-IT.md` (trigger: "ship it"). BLSE is optional,
not required, and never bundled.

## Licensing / credit

ModReady is MIT licensed and is not affiliated with or endorsed by BUTR. The four
modules are new code that implements the public APIs of the BUTR projects; they contain
no BUTR source or binaries. Source: https://github.com/Trashpanda62/modready-framework .
Original projects (separate, own licences): https://github.com/BUTR/Bannerlord.UIExtenderEx
(LGPL-3.0), https://github.com/BUTR/Bannerlord.ButterLib,
https://github.com/BUTR/Bannerlord.MBOptionScreen, https://github.com/BUTR/Bannerlord.Harmony .
The redistributed third-party libraries are under the MIT License or the Apache License 2.0
(Serilog, Microsoft.Extensions.*). Their notices and licence texts ship in
`THIRD-PARTY-LICENSES.txt` inside the downloads, and are published at
https://github.com/Trashpanda62/modready-framework/blob/main/THIRD-PARTY-LICENSES.txt .
