<h1 align="center">ARMX360</h1>

<p align="center">An experimental Xbox 360 emulator for Android, with a new core written in Rust.<br><b>Version 0.1, experimental</b></p>

<p align="center">
  <a href="#status">Status</a> ·
  <a href="#measured-so-far">Measured so far</a> ·
  <a href="#features">Features</a> ·
  <a href="#known-limitations">Known limitations</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#install">Install</a>
</p>

<p align="center"><img src="images/dogfight.jpg" width="100%" alt="Ace Combat 6 in the emulator: a dogfight full of smoke trails, with a giant aircraft behind"></p>
<p align="center">
  <img src="images/airborne-fleet.jpg" width="32%" alt="Flying over a giant aircraft">
  <img src="images/afterburner.jpg" width="32%" alt="The player's aircraft from behind, with its afterburners lit">
  <img src="images/anti-ship-missile.jpg" width="32%" alt="An anti-ship missile being fired above the clouds">
</p>
<p align="center"><sub>Ace Combat 6: Fires of Liberation, captured in this emulator on a OnePlus 12 and scaled down for this page.
Game images © Bandai Namco Entertainment, shown only to illustrate compatibility.</sub></p>

> **The name is new.** Until version 0.1 this app was called XDroid360 Remake. It is the same app: version 0.1 installs over the preview and
> keeps your saves and settings. It has no relation to the other Android app named XDroid360, which is somebody else's.

ARMX360 is not a traditional emulator. Like others, it answers what a game asks of the console, such as system calls,
graphics and sound, with native code. It also goes one step further: some of the common routines that games carry inside them, such as
copying memory or mixing sound, run as native code too. The rest of the game's code, written for the console's PowerPC processor, is
translated for the phone while the game runs. In our Ace Combat 6 measurements, that translated code took a little under half of the
CPU time.

It is a new program, not an update of [our older emulator](https://github.com/TheCafeGuy/XDroid360-legacy), which was called XDroid360 and is a fork of
Xenia Edge. It still owes a lot to Xenia: see [Credits](#credits).

## Status

**This is an early version.** It has been tested with four games on one phone. Expect bugs, slowdowns and missing features. The app is free. Its
source code is [not published yet](#source-code-and-terms).

| Game | How it goes in version 0.1 |
|---|---|
| Ace Combat 6: Fires of Liberation | The game this app is made and tested with. Missions have been played and measured, but not the campaign from start to finish. |
| Ace Combat: Assault Horizon | Playable, with considerable stutters. |
| Assassin's Creed II | Runs, with stutters. Lights from other rooms show through walls. |
| Need for Speed: Most Wanted (2012) | Starts, and gets as far as the Aston Martin at the beginning. It breaks when the real 3D starts. |
| Any other game | Not tried. |

The last three were tried for the first time on 31 December 2026. The only phone tested is a OnePlus 12 (Snapdragon 8 Gen 3, Adreno 750).

If you try another game or another phone, a report is welcome, also when it fails.

## Measured so far

These numbers are from the first preview and have not been taken again for version 0.1. They are of Ace Combat 6 on the OnePlus 12,
24 December 2026, with **Free frame rate in missions turned on (it is off by default)**. Each mission row is one flight. The hangar numbers
come from two flights, one for each refresh rate.

| Scene | Picture | Frames per second |
|---|---|---|
| Mission | 1080p, 4x anisotropic filtering, screen held at 120 Hz | about 87 in flight, 80 over the whole mission |
| Mission | 1440p, 16x anisotropic filtering | about 58 in flight, 55 over the whole mission. In flight: 71 while the phone was cool, 44 once it was hot |
| Hangar | 1440p | 59 to 60 with the screen at 120 Hz, 49 to 53 with the screen at 60 Hz |

Read these numbers with care:

- **They are not what you get by default.** The game flies its missions at 30 frames per second, and so does this app until you turn
  that option on. It changes the game's own timing, and it exists for Ace Combat 6 only.
- They come from a development build, with a texture pack and DLC installed. The default settings have not been measured on a phone yet.
- At a free frame rate the phone draws 5 to 6 W, so it gets hot and the frame rate falls. In the 1440p row, "cool" is a battery below 35 °C
  and "hot" is one above 41 °C. In another flight at 1440p the rate went from over 70 to about 50 with the battery still under 40 °C.

## Features

**Playing**
- Free frame rate in Ace Combat 6 missions, from the console's 30 up to what the phone and its screen can do (off by default).
- Wide picture in Ace Combat 6's menus, scenes and missions, to fill a phone's screen in its true shape (off by default).
- Resolution matched to your screen, or a fixed one. Anisotropic filtering as the game asks for it, or 4x, 8x or 16x.
- HDR light and softer white (both off by default).
- Screen refresh rate matched to the game, or a fixed one.
- Save states: five slots, a quick one, and an automatic one when you leave.
- A quick menu over the game for picture, sound, controls, photos and save states. Changes apply while you play, except for the DLC licence,
  the language and the driver, which need the game to start again.
- *Cool phone* lowers the frame rate first, and the quality last, while the phone is hot, and brings them back later (on by default).
  It turns itself off when you change the resolution, frame rate, refresh rate or anisotropic filtering by hand, and you can turn it on again.

**Controls**
- Bluetooth and USB gamepads, with remapping, dead zones, stick response and vibration. The engine and the explosions can also be felt in the
  gamepad (off by default).
- On-screen controls with several layouts, an editor, a floating stick, and steering by tilting the phone.

**Your games and data**
- Your profile, with a name, a picture, a motto and a description, for the games that ask who plays. It stays on the phone.
- A library that finds your games, with recent ones, play time and optional box covers.
- DLC and title updates that you copied from your own console. By default each one works with the licence it carries.
- Game saves: automatic copies, export and import. Saves exported from our old XDroid360 can be brought in.
- Texture packs from a zip or a folder. None is included (see [Thanks to Ostrich](#thanks-to-ostrich)).
- Settings for all games or for one game. The app is in English and Spanish.

**Graphics driver**
- Our own build of Turnip is included. It is an open-source driver for Adreno, the graphics chip in Snapdragon phones. You can also use
  the phone's own driver or import another one.

**Experimental**
- 3D sound on any headphones (off by default).
- 5.1 sound through spatial audio, HDMI or USB (off by default). It has not been heard on six real channels yet.

## Known limitations

- **Other games than Ace Combat 6** have the faults of the table above.
- **Wide picture** is made for Ace Combat 6. In Assassin's Creed II it gives a black picture: leave *Picture shape* at 16:9 there.
- **Heat.** Long sessions at a high resolution and a free frame rate heat the phone, and the frame rate drops. When the phone stays hot, the app
  may go down to 1080p, then to 720p and then to 30 frames per second. You can turn that off with *Cool phone*, in the *Picture* settings.
- **The opening film** of Ace Combat 6 can show a torn band at the top, and its pace is uneven. Fixes are in, but they have not been confirmed on a phone.
- **Replay cameras** may move too fast with the free frame rate.
- **Uneven motion** when the phone is hot or when Android keeps the screen at 60 Hz.
- **Short stutters** when a scene loads for the first time, while its code is translated.
- **Rare picture glitches** of one frame.
- **Old save points.** A save state made by the preview may play at 30 frames per second, without our fixes. Start the game anew to have them.
- **Show on a PC or TV** has nothing to connect to yet: the program for the PC is not published.
- **A few Ace Combat 6 paints** may not show with the default *Downloadable content* setting, because their own package does not license them.
- **Touch controls** have had little time on a phone: every measured flight used a gamepad.

## Requirements

- Android 11 or newer, 64-bit.
- An ARMv8.2 processor, roughly a Snapdragon 855 or newer. On an older one the app only says that it cannot run.
- A graphics driver with Vulkan 1.3. Only an Adreno 750 with our Turnip driver has been tested. Mali, Xclipse and other Adreno models have not.
- 8 GB of memory or more for 1440p.
- Your own games, dumped from discs you own: an `.iso`, or a folder with the extracted files (`default.xex`). `.zar` files and Games on Demand
  packages do not work.

## Install

1. Download the APK from [Releases](../../releases) and check its SHA-256 against the release notes.
2. Open it to install. Android may first ask you to allow installs from your browser or file manager. If you have the XDroid360 Remake
   preview, it is updated and your saves stay. Our old XDroid360 is another app and is not replaced.
3. Copy your game to the phone, in any folder.
4. Open the app and allow access to all files. It needs this to find your games and to read them where they are, without copying them.
5. Pick a game. Hold *Select + Start* on a gamepad for a moment to open the quick menu.

To bring your saves from our old XDroid360, open it, go to *DLC › Saves & settings › Export*, and import that zip in *Saves*.

## Thanks to Ostrich

[Ostrich](https://x.com/SuperOstrich) made the [Ace Combat 6 HD Texture Pack](https://ostrichmods.com/6), which draws the game's menus, fonts,
HUD and button prompts again in 4K. The game drew them for 720p screens, and they look soft on a modern one. Thank you for that work, and for
giving it to everybody.

- **Get it from the author.** The pack is not in this app and not in this repository. Download it only from
  [ostrichmods.com/6](https://ostrichmods.com/6), then bring the zip in with *Texture packs* in the app. Please do not upload it here.
- **It is the author's own work**, with a HUD font, ACES06 MacMillan UI, by Roach Typografics. It was made for GracemeriaRecomp, a PC port of
  the game.
- **Ostrich has no part in ARMX360** and does not endorse it. If the pack looks wrong in this app, report it here and not to the author.

## A damaged Su-47 Grabacr paint

<p align="center"><img src="images/su-47-hangar.jpg" width="80%" alt="The Su-47 in the game's hangar"></p>
<p align="center"><sub>The Su-47 in the hangar, captured in this emulator. Game image © Bandai Namco Entertainment.</sub></p>

One copy of an Ace Combat 6 DLC pack that we tested had damaged data in the texture of the Su-47 Grabacr. We repaired it, and every checksum of
the package is right again. We do not know how many other copies have the same damage.

If the Grabacr looks wrong in your own copy, open an [issue](../../issues) and tell us what you see. We will help you check and repair the
copy you already have. The DLC is not included or handed out here, repaired or not. Please do not attach game or DLC files to an issue, and do
not ask for them.

## Privacy

- The app has no accounts, no ads and no telemetry.
- It contacts one server, Xbox's `download.xbox.com`, to fetch box covers, and only if you say yes. That server sees your IP address and the
  game's title ID, a short code that identifies the game. The connection is not encrypted.
- Your profile's name, picture and words stay on the phone.
- Each session's log is kept on the phone as a zip, in `Documents/XDroid360/logs`, where apps that can read your files can see it. The app
  itself never sends one: you share it. A log holds your phone's model and Android version, the settings you changed, the names of
  your gamepad, game file and texture packs, the identifiers of your DLC, speed, temperature and battery readings, the last crash, and pictures
  of glitches from the game. The folders where you keep your files are left out.
  Logs are on by default. *Settings › System › Records and tests (debug)* turns all of them off.

## Reporting a problem

Open an issue with your phone's model, its Android version, the game, the settings you changed and what you saw. In the app,
*Share logs* appears for a minute after you leave a game, and *Settings › About › Share the log* has the earlier runs. A big log goes in parts
under 9 MB: send them all. Look at it before you attach it, because issues are public. Please never attach or
ask for games, keys or firmware.

## How it is made

Most of the code, and this page, were written with an AI assistant, Claude by Anthropic. TheCafeGuy directs the project and tests it on a real
phone.

## Source code and terms

The source is not part of this release. We plan to publish it later.

You may use this app free of charge. Please link to this page instead of uploading the APK elsewhere. The work of others inside the app
keeps its own licences, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Legal

- ARMX360 is not affiliated with or endorsed by Microsoft, Xbox, Bandai Namco or any other game publisher. "Xbox" and "Xbox 360" are
  trademarks of Microsoft Corporation. Game names belong to their owners and are used only to describe compatibility.
- This is an emulator for the console. It is not a port or a recompilation of any game, and it does nothing without your own copy of one.
- "Ace Combat" is a trademark of Bandai Namco Entertainment, "Assassin's Creed" of Ubisoft Entertainment and "Need for Speed" of Electronic Arts.
- No game files (programs, art, music or DLC), firmware, console system software, Microsoft source code or development kit files are included.
- Use only games you own and dumped yourself. Piracy is not supported here.
- Do you hold rights to something here and see a problem? Open an [issue](../../issues) and say what it is. We will look at it promptly.

## Credits

- [Xenia](https://github.com/xenia-project/xenia), [Xenia Canary](https://github.com/xenia-canary/xenia-canary) and
  [Xenia Edge](https://github.com/has207/xenia-edge) (BSD-3-Clause). This core is not a fork of Xenia, but much of what it knows about the
  console was learned from it, and a few tables and formulas come from it: kernel export names, PowerPC opcode encodings, estimate tables,
  packed number formats and texture tiling.
- [Mesa](https://www.mesa3d.org/) and the Turnip developers (MIT), and Brian Degenhardt for a fix that our build carries.
- [FFmpeg](https://ffmpeg.org/) (LGPL-2.1-or-later), whose WMA Pro decoder was the reference for the console's sound.
- [libadrenotools](https://github.com/bylaws/libadrenotools) by Billy Laws (BSD-2-Clause), which loads the driver inside the app.
- AC6_recomp (by sal063) and GracemeriaRecomp (by Dipshet), for knowledge of how Ace Combat 6 keeps time.

Made by TheCafeGuy.
