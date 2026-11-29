Antivirus & Windows Defender Notice (False Positives):
------------------------------------------------------
If Windows Defender or your antivirus software flags dinput8.dll (often as a generic or machine-learning detection like "Wacatac", "Sabsik", or "Tiggre"), this is a known false positive common to PC game mod loaders.

Why this happens:
- DLL Proxying: To load mods without modifying XANADU.exe on disk, TxtModLoader uses a custom dinput8.dll proxy in the game folder. Antivirus heuristics frequently flag custom DLLs named after Windows system libraries.
- Runtime Memory Patching: All hooks, codecaves, and script patches in mods\01_guardian_spirits.txt are applied directly to the game's memory at runtime using standard Windows APIs (such as VirtualAlloc and VirtualProtect). Automated scanners often mistake this behavior for malware injection.
- Unsigned Binary: Like most independent open-source game mods, dinput8.dll does not carry a paid commercial code-signing certificate, which causes Windows SmartScreen and Defender to treat newly compiled builds with extra caution.

Safety & Verification:
- dinput8.dll was written cleanly from scratch specifically for this mod loader and contains zero third-party binaries, network calls, or telemetry.
- All mod logic, memory addresses, and UI definitions are human-readable in plain text inside mods\01_guardian_spirits.txt and modloader.ini.
- Release SHA-256: 50bf2bd1ee38937b9704361386fb26dbe56b14e17d01eecc7fdfc65b96ab8274
- VirusTotal Scan: https://www.virustotal.com/gui/file/50bf2bd1ee38937b9704361386fb26dbe56b14e17d01eecc7fdfc65b96ab8274
- If Windows Defender quarantines dinput8.dll, you can restore it and add an exclusion for your Xanadu Next installation folder in Windows Security -> Virus & threat protection -> Manage settings -> Exclusions.


Xanadu Next — Mod Compilation (Powered by TxtModLoader)
========================================================

What Is This?
-------------
A drop-in TxtModLoader mod package (dinput8.dll + mods\01_guardian_spirits.txt)
for the Steam / PC release of Xanadu Next (XANADU.exe).

No game executables are modified on disk — all patches and hooks are applied in
memory at runtime, and settings can be adjusted live from the F10 Mod Menu GUI.


Features:
---------
1. All 12 Guardian Spirits Unlocked + On-The-Fly Cycling (F5)
   - Unlocks all 12 Guardian Spirits:
       1. Sylphid       (Increases Max HP)
       2. Damonkatze    (Increases SP)
       3. Sorcerian     (Raises Magic Power)
       4. Belladonna    (Raises Potion Efficacy)
       5. Durendal      (Increases Weapon Proficiency Gains)
       6. Zwerg         (Increases Item Drop Rate)
       7. Vanaporte     (Raises Charisma)
       8. Flugel        (Raises EXP Earned)
       9. Ganesha       (Resists Abnormal Status Effects)
      10. Grey Ash      (Improves Armlet Attributes)
      11. Celbesk       (Improves Equipment Performance)
      12. Bella Freude  (More Bonus Points on Level Up)
   - New Games: Unlocks all 12 spirits at Level 1 (InitialSpiritExp = 1) right
     from the start.
   - Existing Saves: Automatically unlocks any spirit still at 0 EXP when a
     save is loaded, while preserving all EXP/levels you already earned.
   - Live Cycling (F5): Press F5 anytime in-game to cycle through your unlocked
     Guardian Spirits on the fly with the binding aura effect, or switch and
     edit Spirit EXP directly in the F10 -> Guardian Spirits tab (you can also
     switch normally at Sister Liese in Harlech church).

2. Passive Skill Effect Toggles (F10 -> Passive Skills tab)
   - Toggle any of the 21 Passive Skills on or off live from the Mod Menu
     without consuming your 4 equipped skill slots or needing the skill learned:
       - Parameter Bonuses (+3 Stat):
           Strong Arm (STR), Clear Mind (INT), Hearty Bones (CON),
           Serenity (MND), Quickness (REF)
       - Combat & Movement:
           Focus, Sneak Attack, Intercept, Shield Mastery, One-Handed,
           Force of Will, Blood Fury, Veda's Gift, Rapidfire
       - Utility:
           Plunder, Insight
       - Elemental Weapon Imbues:
           Searing Blade (Flame), Chilling Blade (Ice), Jolting Blade (Electric)
           (Priority if multiple imbues are enabled: Fire > Ice > Lightning)
       - Stance Trade-Offs:
           Berserk, Providence
   - When "Control Passive Skills via Mod Menu" ($EnablePassiveToggles = 1) is
     enabled, checked passives are active immediately and unchecked passives
     are suppressed even if equipped in-game. Uncheck it to restore vanilla
     equipped-slot behavior.

3. Borderless Windowed Mode (F10 -> Display tab)
   - Forces Direct3D windowed mode in memory on launch ($ForceWindowedMode = 1),
     matches the game resolution to your desktop resolution
     ($MatchDesktopResolution = 1) so mouse input stays aligned, strips the
     title bar/borders by keeping XANADU.exe's WS_POPUP style
     ($BorderlessWindow = 1), and suppresses Alt/F10 system-menu pauses.
   - To disable borderless mode: uncheck "Borderless Window" in F10 -> Display
     (or set $BorderlessWindow = 0 and $ForceWindowedMode = 0 in
     mods\01_guardian_spirits.txt) and restart the game. To return to
     exclusive fullscreen, use xanadu_cfg.exe or set WindowMode=0 in:
       %USERPROFILE%\Saved Games\FALCOM\X_NEXT\config.ini


Quick Installation (3 Steps):
-----------------------------
1. Copy the following files and folder into your Xanadu Next game directory
   (next to XANADU.exe, e.g. D:\Steam\steamapps\common\Xanadu Next\):
   - dinput8.dll     (32-bit x86 TxtModLoader proxy DLL)
   - modloader.ini
   - mods\           (contains 01_guardian_spirits.txt and mods\files\)

2. Launch Xanadu Next normally through Steam or XANADU.exe.
   (xanadu_cfg.exe does not import dinput8.dll, and modloader.ini also scopes
   loading to TargetExe=XANADU.exe.)

3. Press F10 in-game to open the Mod Menu GUI.
   (Check modloader.log in the game folder if you ever need diagnostics.)


In-Game Hotkeys:
----------------
- F10      : Open / close the Mod Menu GUI (automatically saves your changes
             to mods\mod_settings.ini).
- F5       : Cycle equipped Guardian Spirit in-game.
- Ctrl+F5  : Hot-reload all .txt mods in-game without restarting!
             (Bound to Ctrl+F5 in modloader.ini so F5 stays free for cycling.)
- F9       : Open / hide the live TxtModLoader Debug Console window.


Customization & Extending With TxtModLoader:
--------------------------------------------
- mods\01_guardian_spirits.txt: Edit [Vars] defaults or inspect every hook,
  patch, codecave, and UI widget.
- mods\mod_settings.ini: Automatically generated when you change settings in
  the F10 Mod Menu GUI so your preferences persist across launches.
- mods\files\: Optional directory for loose replacement files loaded through
  TxtModLoader's LooseFileOverride feature.
- AI_MOD_GUIDE.md: Included full reference for TxtModLoader's .txt mod format,
  address expressions, hooks, codecaves, patches, and [UI] widgets so you (or
  an AI coding assistant) can inspect, customize, or add new .txt mods.


Uninstallation:
---------------
Delete dinput8.dll, modloader.ini, modloader.log, and the mods\ folder from
your Xanadu Next installation directory.
