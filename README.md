# HR / OS for Android

**Turn your Android handheld into a console-style library.** HR / OS is a free, controller-first launcher from [Hardware Ranked](https://hardwareranked.com/). Bring your own games, browse by system with box art, and launch straight into compatible emulators without bouncing between apps. You can make HR / OS your Android Home app, or keep using it as a regular app.

**[Download the latest stable APK](https://github.com/Davey-G-0/HR-OS-Releases/releases/latest)** · [Browse handheld rankings and specs](https://hardwareranked.com/devices) · [Find a handheld for your games](https://hardwareranked.com/games-consoles)

**Current stable: HR / OS 1.5.5.** [See the 1.5.5 hotfix](https://github.com/Davey-G-0/HR-OS/releases/tag/v1.5.5) · [See what's new in 1.5](https://github.com/Davey-G-0/HR-OS/releases/tag/v1.5.0) · [Player Handbook (v1.3 PDF)](docs/HR-OS-Player-Handbook-v1.3.pdf)

## 1.5 release highlights

- **RecompLauncher:** Browse the Android recomp catalog with covers and filters from the Recomps shelf. Verified separate port downloads still require Android's installation confirmation.
- **Menus and controls:** D-pad system selection, L1/R1 shelf switching, supported aspect-ratio options, original Xbox settings, and Xbox 360 session volume/display fit through Android Back.
- **Library & Artwork:** Rescan Library Preview with live counts and Cancel; Check Emulator Files; Start Fresh and Return to Previous Setup.
- **PC Games and Component Updates:** Shortcuts to DroidDeck, GameNative and Winlator; bundled components update with HR / OS. In 1.5.5, the DroidDeck download and Component Updates links open its [official website](https://droid-deck.dev/).

## What you can do

- **Build your library from one folder.** Import games from internal storage or an SD card and browse them by console. Fetch box art where available, then navigate with your D-pad or touchscreen. Import can also find local APK files for Android to install with your confirmation.
- **Give both screens a job.** On compatible dual-screen handhelds, put artwork and logos up top while browsing systems and games below. Nintendo DS supports cycling layouts with controller shortcuts, including single-screen layouts. Nintendo 3DS supports one-time controller mapping if automatic mapping misses your buttons.
- **Keep the rest of Android in reach.** The **Android Apps** shelf opens installed apps, including Files and Settings. Setting HR / OS as Home is optional.
- **Discover Android recompilations.** Open **Recomps → Browse** for a full-screen catalog with covers and filters. Select verified ports can download in HR / OS; other listings open the publisher’s page. Android asks before installing each port as a separate app.
- **Make the shelves yours.** Switch between Fan Art Games and Fan Art Consoles, import a theme, create personal shelves, or reorder several shelves before saving.
- **Update without starting over.** Use **Options → Check for Updates** to look for a newer stable release. Android still asks before installing it.

## Screen shapes and artwork

HR / OS includes **16:9, 4:3, and 1:1** background variants where available. It picks the closest shape for the artwork area and scales it proportionally, so a screen between ratios may crop a little at the edges instead of stretching the image.

| 16:9 · Widescreen | 4:3 · Classic | 1:1 · Square |
| :---: | :---: | :---: |
| <img src="docs/artwork/tetris-16x9.webp" alt="16:9 Tetris fan art: colorful falling blocks over a city skyline" width="320"> | <img src="docs/artwork/tetris-4x3.webp" alt="4:3 framing of the same Tetris fan art" width="240"> | <img src="docs/artwork/tetris-1x1.webp" alt="Square framing of the same Tetris fan art" width="180"> |

*Game Boy Tetris fan art from HR / OS 1.3.0. These are launcher backgrounds, not screenshots, official cover art, or included games.*

**What we checked:** On the [AYN Thor](https://hardwareranked.com/devices/thor), we verified widescreen PS2 gameplay and the optional two-panel library: artwork on top, system and game lists below. On the [Retroid Pocket Nova](https://hardwareranked.com/devices/retroid-pocket-nova), the **4:3 layout** passed pre-release checks across three console shelves. On the nearly square [Retroid Pocket Classic](https://hardwareranked.com/devices/retroid-pocket-classic), we verified that the **1:1 backgrounds** loaded at full artwork resolution without stretching. The launcher’s artwork shape is separate from the aspect ratio a game runs at.

**How we picked the art:** We started with standout games for each system, using Metacritic rankings where they offered useful coverage and published best-of lists for older or less-documented systems. Those picks inspired illustrated fan scenes for the rotating backgrounds rather than copies of official box covers. *Tetris* shows how the same scene fits all three shapes. If you want a different look, use **Options → Customize system artwork** to add your own.

## Install and start playing

1. Use an **ARM64 handheld or phone running Android 10 or later**. On the [release page](https://github.com/Davey-G-0/HR-OS-Releases/releases/latest), open **Assets** and choose the **Android APK**, not GitHub’s automatically generated source ZIP.
2. Open the APK. If Android asks, allow that browser or file manager to install it. You can turn that permission off afterward.
3. Open **HR / OS → Import** and select your games folder. If Android won’t let you select the SD card root, select a folder inside it, such as **Emulation**.
4. Enable **Dual-screen handheld** in setup if applicable. For 3DS, use **Options → Controller Setup (3DS)** if your built-in controls don’t map automatically.

If you already have public 1.4 or 1.5.0, download the latest stable APK and install it over your existing app without uninstalling first. Back up your saves before updating. If the in-app update check does not offer 1.5.5 after the repository rename, use the [GitHub release page](https://github.com/Davey-G-0/HR-OS/releases/tag/v1.5.5). The public APK installs separately from older private test builds. Back up saves before removing a test build.

## Controls and shortcuts

**L3 / R3** means clicking the left / right analog stick in, not moving it. Use both buttons on the same controller. These are the HR / OS defaults; your own RetroArch remaps or standalone emulator settings can differ.

| What you want to do | Shortcut |
| --- | --- |
| **Fast-forward** in supported RetroArch games | Hold **Select** and tap **Start**. Repeat to return to normal speed. New default configurations use a 3× cap; actual speed depends on the game and device. You can bind a spare button under **Options → Controller shortcuts & save states → Shortcut settings → Fast-forward controls**. |
| **Return to your library** from a RetroArch game | Hold **L3 + R3** for **3 seconds**, then choose **Exit Game**. With no stick clicks, the default fallback is to hold **Start** for **2 seconds**. **Android Back** also opens the in-game menu on the integrated routes. The shortcut opens the menu; it doesn’t quit immediately. |
| **Return to your library** from embedded Nintendo 3DS | Hold **L3 + R3** for **3 seconds** during play to close the game and return to the shelf you launched it from. This one exits directly, so save your progress first. |
| **Return to your library** from embedded original Xbox | Click **L3 + R3** together, or use **Android Back**, to open the game menu. Choose **Exit to HR / OS**. |

### System-specific controls and extras

- **Nintendo DS (melonDS DS):** **R2** cycles to the next screen layout; **L2** goes to the previous one. No triggers? Hold **Select** and press **R1** or **L1** instead. From **Split**, one press of **R2** switches to a large top screen; keep cycling for touchscreen-only, stacked, side-by-side, and large/small layouts. Split uses both physical panels on compatible handhelds, with DS touch input on the lower screen. Change this in **Options → Controls → Nintendo DS screens**. In 1.3.0, **L2 goes to the previous layout**, rather than only swapping the two screens as it did in some earlier builds.
- **Nintendo 3DS (Azahar):** Use **Options → Controller Setup (3DS)** to map physical buttons and sticks if auto-mapping misses your handheld. The wizard saves the mapping for that controller. The on-screen gamepad hides by default when a confirmed controller profile is available; the game’s touchscreen still works.
- **Wii (Dolphin):** HR / OS selects controller profiles for known titles, such as **Wii Remote + Nunchuk** for *Super Mario Galaxy* and *Metroid Prime 3*, **sideways Wii Remote** for *Super Paper Mario* and *New Super Mario Bros. Wii*, and **Classic Controller** for *Mario Kart Wii* and *Super Smash Bros. Brawl*. Other titles may use a regular Wii Remote profile. Your own remaps take priority; games that depend on motion or a pointer can still need adjustments.
- **GameCube, PlayStation/PS2/PSP, Dreamcast, and other RetroArch-based systems:** These share the RetroArch menu and fast-forward shortcuts above where supported. The Quick Menu offers save/load states on compatible cores. For supported PS2 games, the per-game **PS2 display aspect** setting also lets you use native 16:9.
- **Original Xbox (hakuX):** The in-game menu offers touch controls, controller selection, and save/load states when available. The RetroArch fast-forward shortcut does not apply to hakuX or embedded Azahar.
- **Android Apps and standalone emulators:** These use their own controls. For RetroArch games on a device without a built-in controller, enable the on-screen gamepad in **Options → Controls → Touchscreen controls**.

## What we've tested

These are representative results, **not** a promise that all games work or that every display, controller, and graphics driver behaves the same. A system shelf or artwork on its own doesn’t mean that system has a tested emulator route.

| System | What worked in testing |
| --- | --- |
| PlayStation 2 | The signed 1.3.0 build ran live gameplay in *Soulcalibur III* at 16:9 using the game’s own widescreen setting. |
| Nintendo DS | Pre-release checks passed for physical dual-screen play, lower-screen touch, and switching layouts with the controller. |
| Nintendo 3DS | Physical controls worked on the [Retroid Pocket Duo Lite](https://hardwareranked.com/devices/pocket-duo-lite) after the one-time controller setup in pre-release testing. |
| GameCube and Wii | Earlier hardware tests included a live race in *Mario Kart: Double Dash!!* (GameCube), and gameplay in *Super Mario Galaxy* and *Super Paper Mario* (Wii). Wii motion and pointer requirements vary by game. |
| Original Xbox | *Crimson Skies* reached live flight via hakuX on the [AYN Odin 3](https://hardwareranked.com/devices/odin-3) in pre-release testing. Some handheld and graphics-driver combinations still show a black screen. This is original Xbox, not Xbox 360. |
| Xbox 360 | *Skate 3* reached live gameplay and returned to the library on the Odin 3 Portal in pre-release testing. Xbox 360 is experimental; see the [1.4 release notes](https://github.com/Davey-G-0/HR-OS-Releases/releases/tag/v1.4.0) for known limitations. |
| Other retro systems | Earlier physical-device tests included NES, Nintendo 64, Game Boy, Game Boy Advance, Master System, Game Gear, Dreamcast, Neo Geo Pocket, Neo Geo Pocket Color, PlayStation, and PSP. We also verified Game Boy Advance artwork rotation and measured 3× fast-forward in mGBA on the [Retroid Pocket 6](https://hardwareranked.com/devices/pocket-6) in pre-release testing. These are spot checks, not a full game-by-game compatibility list. |

**PS2 setup:** HR / OS downloads the [PCEE2 core](https://docs.libretro.com/library/pcee2/) from Libretro on request; neither the PS2 core binary nor a PS2 BIOS is bundled. Provide your own lawfully obtained BIOS. For games with native widescreen, turn on 16:9 in the game, then long-press the game in HR / OS and choose **PS2 display aspect**. Original aspect is available for games that don’t support widescreen.

## What we built on

| Project | How HR / OS uses it |
| --- | --- |
| [RetroArch / Phoenix for Android](https://github.com/libretro/RetroArch) | Modified Android base and Libretro integration for compatible cores. |
| [melonDS DS 1.4.0](https://github.com/JesseTG/melonds-ds) | Embedded and modified for DS controller shortcuts and physical second-screen support. |
| [Azahar 2127.1](https://github.com/azahar-emu/azahar/tree/2127.1) | Embedded and modified for 3DS launching and controller setup. |
| [hakuX 1.3.0](https://github.com/rfandango/hakuX/tree/v1.3.0) | Embedded with HR / OS Android integration for original Xbox. |
| [Xendroid+](https://github.com/phforner0/Xendroid-Plus) / [Xenia](https://github.com/xenia-project/xenia) | Embedded and modified for experimental Xbox 360 support, separate from original Xbox through hakuX. Compatibility varies by game, device, and driver. |
| [PCEE2 upstream source](https://github.com/WizzardSK/pcee2-libretro) | Separate PS2 core downloaded from Libretro, not an embedded HR / OS fork. |
| [AndroidX](https://developer.android.com/jetpack/androidx), [SDL](https://github.com/libsdl-org/SDL), [FEX](https://github.com/FEX-Emu/FEX), and other dependencies | Supporting libraries and runtime components. See the notices for the exact shipped versions, attributions, and applicable terms. |

For **1.4.0 corresponding source**, open the [1.4.0 release assets](https://github.com/Davey-G-0/HR-OS-Releases/releases/tag/v1.4.0#assets), download `HR-OS-Android-1.4.0-Source-Supplement.tar.gz`, and start with its `BUILD.md`. It lists the required archives, including the [1.3.0 base inputs](https://github.com/Davey-G-0/HR-OS-Releases/releases/tag/v1.3.0), and explains how to build and sign your own APK. The source set contains applicable licenses, notices, and build scripts. GitHub’s automatically generated source ZIP is not the corresponding source for the APK.

## Legal and attribution

**1.5.5 corresponding source and notices:** See the [1.5.5 release assets](https://github.com/Davey-G-0/HR-OS/releases/tag/v1.5.5#assets) for `HR-OS-Android-1.5.5-Source-Supplement.tar.gz`, build instructions and checksums.

**1.5.0 corresponding source and notices:** See the [1.5.0 release assets](https://github.com/Davey-G-0/HR-OS/releases/tag/v1.5.0#assets) and `HR-OS-Android-1.5.0-Source-Supplement.tar.gz` for the version-matched changes, notices, and build instructions, with pinned 1.3 and 1.4 source inputs. See the release notes for FFmpeg attribution and rebuild information.

**PC Games shortcuts:** [DroidDeck](https://droid-deck.dev/), [GameNative](https://github.com/utkarshdalal/GameNative), and [Winlator](https://github.com/brunodev85/winlator) are independent companion apps, not bundled games or PC library integration. HR / OS opens the installed apps or their official download pages; installation and updates remain separate. Their respective developers' licenses and notices apply.

### Recomps and Xbox 360

**V1.4 frontend source.** HR / OS is keeping the built-in Xbox 360 host in the same APK. Original Hardware Ranked frontend contributions in the V1.4 source distribution use [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html); the original HR / OS Xbox 360 host uses [AGPL-3.0-or-later](https://www.gnu.org/licenses/agpl-3.0.html). Upstream components retain their applicable licenses. These software terms do not grant rights to third-party artwork, game files, or trademarks.

- **Recomps catalog.** The HR / OS gallery is our own Android interface. It reads the public [RecompLauncher Android catalog](https://recomplauncher.com/android) and displays catalog listings and artwork; it does not bundle RecompLauncher, its launcher code, or games. Opening or refreshing the gallery requests catalog data and artwork from the catalog service. The gallery does not send your local game files, saves, or installed-app list to that service.
- **Recomp downloads.** Only the ports HR / OS has independently verified can be downloaded in-app. Each APK comes directly from its project’s release, is installed as a separate app with Android’s confirmation, and retains its developer’s license and requirements. A listing is not an endorsement or a license to use the underlying game or artwork. Some ports require your own copy of the game.
- **Xbox 360 (experimental).** The 1.4 release integrates a modified [Xendroid+](https://github.com/phforner0/Xendroid-Plus/tree/55120644dc243ca9f84b6f54d0810648134831c4) core derived from Xenia. Xendroid+’s own changes are licensed [AGPL-3.0-or-later](https://github.com/phforner0/Xendroid-Plus/blob/55120644dc243ca9f84b6f54d0810648134831c4/LICENSE); see the [upstream build guide](https://github.com/phforner0/Xendroid-Plus/blob/55120644dc243ca9f84b6f54d0810648134831c4/BUILD.md) and the [pinned third-party notices](https://github.com/phforner0/Xendroid-Plus/blob/55120644dc243ca9f84b6f54d0810648134831c4/THIRD-PARTY-NOTICES.md) for Xenia and the native dependencies, including GPL-3.0-or-later LSFG code. The upstream links are attribution, not the corresponding source for a modified HR / OS APK. Original Xbox support uses hakuX. Xbox and Xbox 360 are Microsoft trademarks; there is no affiliation or endorsement.

### General notices

- **Bring your own files.** No commercial ROMs or disc images, proprietary BIOS, or firmware dumps are supplied. Use only files you have the right to use. HR / OS does not provide links to download commercial games or proprietary BIOS.
- **Identification only, no endorsement.** Console, game, and emulator names and logos identify and categorize their respective systems or projects. All logos and trademarks belong to their respective owners. Hardware Ranked and HR / OS are independent and are not affiliated with, sponsored by, or endorsed by those owners or upstream emulator projects.
- **Artwork and code are separate.** The app includes fan artwork. Software licenses do not grant rights to third-party artwork, characters, or trademarks. The separate artwork archive does not change the rights that apply to those assets.
- **Compatibility and warranties.** Hardware, games, and Android versions vary. See the applicable component licenses for their warranty and liability terms. Back up your saves before changing installations. You can also find attribution in the app under **Options → App Info & Legal**.

## More from Hardware Ranked

[HardwareRanked.com](https://hardwareranked.com/) compares gaming handhelds using specs, rankings, and community ratings. [Compare devices](https://hardwareranked.com/devices), [search by the games or consoles you want to play](https://hardwareranked.com/games-consoles), or [read the latest handheld news and guides](https://hardwareranked.com/news).

## AI use

We used AI tools to help create some of the illustrated fan-art backgrounds and to assist with parts of development, testing, and documentation. Hardware Ranked chose what to build and what to ship. The compatibility results above come from hands-on checks on real hardware, with pre-release checks labeled separately.

HR / OS also builds on the emulator projects credited above. Their code, licenses, and attribution are separate from our use of AI. The fan art is not official game artwork and does not imply endorsement.
