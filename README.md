# HR / OS for Android

**Turn your Android handheld into a console-style library.** HR / OS is a free, controller-first launcher from [Hardware Ranked](https://hardwareranked.com/). Bring your own games, browse by system with box art, and launch straight into compatible emulators without bouncing between apps. You can make HR / OS your Android Home app, or keep using it as a regular app.

**[Download the latest stable APK](https://github.com/Davey-G-0/HR-OS-Releases/releases/latest)** · [Browse handheld rankings and specs](https://hardwareranked.com/devices) · [Find a handheld for your games](https://hardwareranked.com/games-consoles)

## What you can do

- **Build your library from one folder.** Import games from internal storage or an SD card and browse them by console. Fetch box art where available, then navigate with your D-pad or touchscreen. Import can also find local APK files for Android to install with your confirmation.
- **Give both screens a job.** On compatible dual-screen handhelds, put artwork and logos up top while browsing systems and games below. Nintendo DS supports cycling layouts with controller shortcuts, including single-screen layouts. Nintendo 3DS supports one-time controller mapping if automatic mapping misses your buttons.
- **Keep the rest of Android in reach.** The **Android Apps** shelf opens installed apps, including Files and Settings. Setting HR / OS as Home is optional.
- **Update without starting over.** Use **Options → Check for Updates** to look for a newer stable release. Android still asks before installing it.

## Install and start playing

1. Use an **ARM64 handheld or phone running Android 10 or later**. On the [release page](https://github.com/Davey-G-0/HR-OS-Releases/releases/latest), open **Assets** and choose the **Android APK**, not GitHub’s automatically generated source ZIP.
2. Open the APK. If Android asks, allow that browser or file manager to install it. You can turn that permission off afterward.
3. Open **HR / OS → Import** and select your games folder. If Android won’t let you select the SD card root, select a folder inside it, such as **Emulation**.
4. Enable **Dual-screen handheld** in setup if applicable. For 3DS, use **Options → Controller Setup (3DS)** if your built-in controls don’t map automatically.

The public APK installs separately from older private test builds. Back up saves before removing a test build.

## What we've tested

These are representative results, **not** a promise that all games work or that every display, controller, and graphics driver behaves the same. A system shelf or artwork on its own doesn’t mean that system has a tested emulator route.

| System | What worked in testing |
| --- | --- |
| PlayStation 2 | On the [AYN Thor](https://hardwareranked.com/devices/thor), the signed 1.3.0 build ran live gameplay in *Soulcalibur III* at 16:9 using the game’s own widescreen setting. |
| Nintendo DS | Physical dual-screen play, lower-screen touch, and controller-based layout switching on Thor in pre-release testing. A separate test on a Retroid Pocket Nova Lite also played successfully. |
| Nintendo 3DS | Gameplay with physical controls on Thor and on Retroid Pocket Duo Lite in pre-release testing. The Duo Lite needed the one-time controller setup. |
| GameCube and Wii | Earlier hardware tests included a live race in *Mario Kart: Double Dash!!* (GameCube), and gameplay in *Super Mario Galaxy* and *Super Paper Mario* (Wii). Wii motion and pointer requirements vary by game. |
| Original Xbox | *Crimson Skies* reached live flight in earlier handheld QA via hakuX. Some handheld and graphics-driver combinations still show a black screen. This is original Xbox, not Xbox 360. |
| Other retro systems | Earlier physical-device tests included NES, Nintendo 64, Game Boy, Game Boy Advance, Master System, Game Gear, Dreamcast, Neo Geo Pocket, Neo Geo Pocket Color, PlayStation, and PSP. These are spot checks, not a full game-by-game compatibility list. |

**PS2 setup:** HR / OS downloads the [PCEE2 core](https://docs.libretro.com/library/pcee2/) from Libretro on request; neither the PS2 core binary nor a PS2 BIOS is bundled. Provide your own lawfully obtained BIOS. For games with native widescreen, turn on 16:9 in the game, then long-press the game in HR / OS and choose **PS2 display aspect**. Original aspect is available for games that don’t support widescreen.

## What we built on

| Project | How HR / OS uses it |
| --- | --- |
| [RetroArch / Phoenix for Android](https://github.com/libretro/RetroArch) | Modified Android base and Libretro integration for compatible cores. |
| [melonDS DS 1.4.0](https://github.com/JesseTG/melonds-ds) | Embedded and modified for DS controller shortcuts and physical second-screen support. |
| [Azahar 2127.1](https://github.com/azahar-emu/azahar/tree/2127.1) | Embedded and modified for 3DS launching and controller setup. |
| [hakuX 1.3.0](https://github.com/rfandango/hakuX/tree/v1.3.0) | Embedded with HR / OS Android integration for original Xbox. |
| [PCEE2 upstream source](https://git.libretro.com/libretro/pcee2-libretro) | Separate PS2 core downloaded from Libretro, not an embedded HR / OS fork. |
| [AndroidX](https://developer.android.com/jetpack/androidx), [SDL](https://github.com/libsdl-org/SDL), [FEX](https://github.com/FEX-Emu/FEX), and other dependencies | Supporting libraries and runtime components. See the notices for the exact shipped versions, attributions, and applicable terms. |

The [1.3.0 release](https://github.com/Davey-G-0/HR-OS-Releases/releases/tag/v1.3.0) has the [matching source and build inputs](https://github.com/Davey-G-0/HR-OS-Releases/releases/download/v1.3.0/HR-OS-Android-1.3.0-Source.tar.gz), [separate artwork inputs](https://github.com/Davey-G-0/HR-OS-Releases/releases/download/v1.3.0/HR-OS-Android-1.3.0-Artwork-Inputs.tar), and [third-party notices](https://github.com/Davey-G-0/HR-OS-Releases/releases/download/v1.3.0/THIRD-PARTY-NOTICES.md). Start with `BUILD.md` in the source archive. Original copyright and license terms are included there and apply to their respective components. GitHub’s auto-generated source ZIP is **not** the matching source archive for the APK.

## Legal and attribution

- **Bring your own files.** No commercial ROMs or disc images, proprietary BIOS, or firmware dumps are supplied. Use only files you have the right to use. HR / OS does not provide links to download commercial games or proprietary BIOS.
- **Identification only, no endorsement.** Console, game, and emulator names and logos identify and categorize their respective systems or projects. All logos and trademarks belong to their respective owners. Hardware Ranked and HR / OS are independent and are not affiliated with, sponsored by, or endorsed by those owners or upstream emulator projects.
- **Artwork and code are separate.** The app includes fan artwork. Software licenses do not grant rights to third-party artwork, characters, or trademarks. The separate artwork archive does not change the rights that apply to those assets.
- **Compatibility and warranties.** Hardware, games, and Android versions vary. See the applicable component licenses for their warranty and liability terms. Back up your saves before changing installations. You can also find attribution in the app under **Options → App Info & Legal**.

## More from Hardware Ranked

[HardwareRanked.com](https://hardwareranked.com/) compares gaming handhelds using specs, rankings, and community ratings. [Compare devices](https://hardwareranked.com/devices), [search by the games or consoles you want to play](https://hardwareranked.com/games-consoles), or [read the latest handheld news and guides](https://hardwareranked.com/news).
