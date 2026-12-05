## ModReady v1.2.2.1

File revision of 1.2.2: THIRD-PARTY-LICENSES.txt now lists every third-party library in the download, with the MIT and Apache 2.0 licence texts, and the single-module zips include it. The program files are the same as 1.2.2 and the game still shows 1.2.2.

## Changes in 1.2.2

- Second-copy warning. At the main menu ModReady checks whether a second copy of Harmony, UIExtenderEx, ButterLib or MCM is active. If so, a pop-up names the copy and says which one to remove or turn off. The full list is written to runtime.log and to duplicate-libraries.log next to it.
- The check ignores ModReady's own modules, mods that only carry a library file without loading it (these are noted in the log only), disabled mods, and setups where the original BUTR copy is simply not installed.
- The pop-up has a Hide until the list changes button, so the same warning does not repeat every launch.
- The version shown in the self-test report, the runtime.log header and the Send Bug Report text is now the ModReady release number (1.2.2). It used to show an internal library number.
- The log message about crash recovery now tells you the right step: create the empty file auto-disable-enabled.flag in Modules\ModReady. It used to name a button that does not exist.
- Second-copy warning accuracy: a mod that is ticked only for multiplayer is no longer counted as enabled in the singleplayer list, a backup folder inside Modules is no longer counted as a second copy, and a link to the same folder is not counted twice.
- The second-copy pop-up waits for the main menu. It no longer appears over the intro video.
- The pop-up names the folder that holds duplicate-libraries.log.
- The self-test (Send Bug Report) keeps only the 2 newest settings backups and removes older ones in the background. Before, the backups piled up in Documents\Mount and Blade II Bannerlord\Configs\ModSettings and every run got slower.

Downloads: ModReady-v1.2.2.1.zip (all five modules) and one zip per module.
Nexus: https://www.nexusmods.com/mountandblade2bannerlord/mods/11274
Source: https://github.com/Trashpanda62/modready-framework
