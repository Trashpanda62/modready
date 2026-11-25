# ModReady — Steam Workshop publishing guide

The actual upload runs on your machine (it needs your Steam login + the one-time
Workshop legal agreement), so the steps below are copy-paste ready.

## Structure (decided 2026-06-19)

Bannerlord's Workshop uploader takes **one module folder per item**, and ModReady
is four modules — so it's four items + a Collection, the same shape as ModReady.

| Workshop item | Module folder |
|---|---|
| ModReady — Harmony | `Bannerlord.Harmony` |
| ModReady — UIExtenderEx | `Bannerlord.UIExtenderEx` |
| ModReady — ButterLib | `Bannerlord.ButterLib` |
| ModReady — MCM | `Bannerlord.MBOptionScreen` |

These four module IDs are the same as the original BUTR Workshop items. A player who
subscribes to both sets has two copies of each module. ModReady 1.2.2 detects this at
the main menu and tells the player which copy to remove.

## One-time prep

1. **Enable Steam Cloud for Bannerlord** (required or the upload fails):
   Steam Library → right-click *Mount & Blade II: Bannerlord* → Properties →
   General → tick **Keep game saves in the Steam Cloud**.
2. Build the payload so the module folders are current and carry the v1.0.1 fix:
   ```powershell
   cd C:\dev\modready
   .\scripts\sync-payload.ps1
   ```
3. Preview image: `workshop\ModReady-Image.png` (838 KB, under Steam's 1 MB cap).
   All four create XMLs already point at it.

## Tags (all four items)

Type **Utility** · Setting **Native** · Game Mode **Singleplayer**
(MCM also adds **Multiplayer**) · Compatible Version **v1.4.0 through v1.5.7**
(one `<Tag>` per version — ModReady runs on the whole range, so every version
from 1.4.0 up is listed).
Confirm the version-tag strings against the Workshop "Browse by Tag" list when you
upload — if they show as `e1.4.x`, change the `<Tag Value="v1.4.x" />` lines to match.

## Step 1 — create the four items

Double-click **`workshop\UploadToWorkshop-ModReady.bat`** from File Explorer (NOT
a terminal), or run each manually from `…\bin\Win64_Shipping_Client`:

```
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopCreate-Harmony.xml"
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopCreate-UIExtenderEx.xml"
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopCreate-ButterLib.xml"
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopCreate-MCM.xml"
```

First run pops the Workshop legal agreement — accept it. An endless
`Status: k_EItemUpdateStatusInvalid 0/0` usually means it already succeeded:
close the window and check the Workshop page.

## Step 2 — record the item IDs

Each create prints a new **ItemId**. Paste each into the matching
`workshop\WorkshopUpdate-<module>.xml` `<ItemId>` field (they're stubbed
`PASTE_ITEM_ID_AFTER_CREATE`) so later updates target the right item.

## Step 3 — make the Collection

Steam → your Workshop profile → Create Collection → add all four ModReady items →
name it **"ModReady — Bannerlord Dependencies"** → set Public. Tell users to
subscribe to the Collection so they get all four. Cross-link the Collection URL
on the [Nexus page](https://www.nexusmods.com/mountandblade2bannerlord) and put
your Nexus/GitHub links in the Steam descriptions.

## Updating (current release 1.2.2)

The four Workshop items already exist (Harmony 3747619959, UIExtenderEx 3747620095,
ButterLib 3747620149, MCM 3747620191). Never retire, hide, rename or re-create an item
and never change a module ID. Each release has one ship file per item:

1. Build: `framework\scripts\Build-Phase1.ps1 -Version <ver> -SkipDeploy`.
2. Copy `framework\dist\Modules` to `dist<ver>-ship\Modules` (the ship files point there).
3. Run from `...in\Win64_Shipping_Client`, one per item:

```
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopShip-v<ver>-Harmony.xml"
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopShip-v<ver>-UIExtenderEx.xml"
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopShip-v<ver>-ButterLib.xml"
TaleWorlds.MountAndBlade.SteamWorkshop.exe "C:\dev\modready\workshop\WorkshopShip-v<ver>-MCM.xml"
```

The ship files carry the item description, change note, preview image and tags. The
description texts are generated together with the Nexus text in `docs
elease-<ver>\`.
Extra screenshots are added on the item page in Steam (the uploader sets only the preview image).

## Licensing / credit

Bundled dependency DLLs are MIT (0Harmony, Mono.Cecil, MonoMod.*, Newtonsoft.Json);
notices ship in each module. The BUTR dependency stack is the work of **BUTR**
(https://github.com/BUTR) — credit them on every item page.
