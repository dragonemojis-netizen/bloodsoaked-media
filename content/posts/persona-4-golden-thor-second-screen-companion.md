---
title: "Persona 4 Golden Second-Screen Companion for the AYN Thor v1.0"
subtitle: "Giving my favorite JRPG of all time a second screen"
date: "2026-12-19"
excerpt: "Persona 4 Golden is my favorite JRPG of all time, and it's always been a handheld game to me. So I built a companion app that turns the AYN Thor's bottom screen into a live calendar, stat sheet, Social Link tracker, and Persona list while the game runs up top."
category: games
type: release
medium: game
era: "2020"
mood: Obsessive
tags:
  [
    "persona 4 golden",
    "persona",
    "atlus",
    "jrpg",
    "mods",
    "handheld",
    "ayn thor",
    "gamenative",
    "dual screen",
    "android",
  ]
featured: true
editorPick: true
author: "Dakota G."
coverImage: "/images/articles/p4g-thor-companion/p4g-header.jpg"
resourceLink:
  label: "Download Companion v1.0"
  href: "/downloads/p4g-thor-companion/P4G-Thor-Companion-1.0.zip"
requiresLink:
  label: "Requires Persona 4 Golden on Steam"
  href: "https://store.steampowered.com/app/1113000/Persona_4_Golden/"
---

I'll just say it up front: *Persona 4 Golden* is my favorite JRPG of all time. Not one of my favorites. The one. Inaba, the rainy days, the Midnight Channel, the investigation team goofing around at Junes, all of it. It's the game I measure every other JRPG against, whether that's fair to them or not.

And for me, Golden has always been a handheld game. That's literally what it was built as. Atlus took the PS2 original, added a whole new semester's worth of content, and put it on the Vita in 2012, and to this day that version feels like where it belongs. It's a game you play in little chunks, a day or two at a time, curled up somewhere. When it hit Steam in 2020 I was thrilled to have it on PC, but a part of me missed having it in my hands.

So when I got the AYN Thor and got the Steam version running through GameNative, I basically had Golden back in handheld form. The problem was the bottom screen. For most PC games it just sits there doing nothing, and I kept thinking about how much stuff in Persona I'm constantly pausing to check. Which Social Link is close to ranking up. What this shadow is weak to. How many days I have left before the fog rolls in.

![Persona 4 Golden on the Thor's top screen, with the companion's Status tab live on the bottom screen](/images/articles/p4g-thor-companion/p4g-thor-status-classroom.jpg)

*My Thor mid-conversation with Yosuke, with the Status tab keeping up on the bottom screen. This is my own setup, so the art you see down there comes from my copy of the game. Yours gets built from your copy the same way.*

That turned into this: a companion app that runs on the Thor's bottom screen and shows what's going on in your game live while you play. Consider it my small attempt at extending Golden's handheld legacy a little further.

## What it shows

- **Status:** the calendar, your money, level, HP and SP, your social stats with their rank names, and your party.
- **Links:** every Social Link and what rank it's at.
- **Personas:** the Personas you're carrying, with their stats, skills, and weaknesses, plus a Compendium that shows which ones you've registered.
- **Items:** what's in your bag.
- **Enemies:** the shadows you've run into and what they're weak to.
- **Cheats:** god mode, infinite SP, full heal, money, repeating a time slot, and maxing your social stats. They're all off unless you turn them on, so don't worry about accidentally breaking your run. That said, they do write to the game's memory, so back up your saves before you mess with them.

It all updates live, and you can tap a Social Link or Persona for more details. The little pill at the top switches from SEARCHING to LIVE once the app finds the game, which takes about a minute after you load a save.

## How it works

There's no mod to install into the game itself. A small helper runs next to the game inside GameNative, reads the game's memory, and sends the numbers over to the app on the bottom screen. The cheats just do the same thing in reverse. Your game files and saves don't get touched.

I also want to be clear that this is an unofficial fan project. It doesn't come with any of the game's art, music, or text. The first time you set it up, it builds what it needs from your own copy of the game.

## What you need

- An AYN Thor (I use the Max). It needs that second screen, so a regular phone won't work.
- [GameNative](https://github.com/utkarshdalal/GameNative) with the Steam version of Persona 4 Golden installed and running.
- A Windows PC with your Steam copy of the game, for a one-time setup step that builds the app's data and art from your game files. If your copy only lives on the Thor, you can install it on a PC from your Steam library for this step and uninstall it after.

## How to install

The README in the zip goes over all of this in more detail, plus troubleshooting, but here's the short version.

1. **Build your game pack (on the PC).** Double-click `1-PC\MakePack.exe`. It finds your Steam install of the game by itself, and if it can't, it'll ask you to paste in the game folder (the one with `P4G.exe` in it). Give it 2 to 5 minutes and it writes `P4G-Pack.zip` (about 14 MB) right next to MakePack. Your game folder only gets read, never changed. Windows will warn you about it, so click **More info**, then **Run anyway** (more on that below). If you'd rather not run an exe, the same extractor is in the `source` folder as a Python script.
2. **Copy files to the Thor.** Copy `P4GCompanion-1.0.apk` and `P4G-Pack.zip` anywhere on the Thor (Download is easiest). Then copy `p4grun.cmd` and the `p4g` folder from `2-Thor\Download` into the Thor's **Download** folder, so you end up with `Download\p4g\p4glink.exe`.
3. **Install the app.** Open the APK with the file manager and install it (allow unknown sources if Android asks). Open **P4G Companion**, tap **Import game pack** and pick `P4G-Pack.zip`. Then tap **Grant overlay permission** and turn on "Display over other apps" so it can sit on the bottom screen without stealing the controller from the game. Tap **Start / refresh companion** and it'll show up down there.
4. **Point GameNative at the launcher.** In Persona 4 Golden's settings in GameNative, set the executable to `D:\p4grun.cmd`. GameNative shows the Thor's Download folder as the D: drive. The game uses Denuvo, so use the **Denuvo** Box64 preset.
5. **Play.** Start the game and load a save. After a minute or so the pill at the top switches to LIVE.

> **Heads up: yes, Windows is going to yell at you about MakePack.exe.** That's expected. It's an unsigned exe, so Windows SmartScreen (and maybe your antivirus) will flag it as unrecognized. No, it's not a virus. All it does is read your game files and build the pack. The full source is in the `source` folder if you want to look for yourself, or run that instead.

If you ever want to play without the companion, just set the executable back to `P4G.exe`.

### Not sure how to move the files over?

If you've never copied files to the Thor before, the easiest way is a USB cable: plug it into your PC, pick **File transfer** on the Thor, and drag everything in. If you'd rather do it over Wi-Fi, here's how with Wireless Debugging. It's how I move stuff over myself.

1. **Get adb on your PC.** Open Command Prompt and run `winget install Google.PlatformTools`, or grab [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) from Google. Close and reopen Command Prompt after it installs.
2. **Turn on Developer options on the Thor.** Go to **Settings > About device** and tap **Build number** seven times until it says you're a developer.
3. **Turn on Wireless Debugging.** Make sure the Thor and your PC are on the same Wi-Fi. Go to **Settings > System > Developer options > Wireless debugging**, turn it on, and tap **Pair device with pairing code**. Leave that screen open.
4. **Pair and connect.** On the PC, run `adb pair <IP:port>` using the IP and port on the pairing screen, and type in the 6-digit code. Then run `adb connect <IP:port>` using the IP and port shown on the main Wireless debugging screen. That's a different port from the pairing one. `adb devices` should list the Thor.
5. **Send everything over.** From inside the unzipped release folder, run:

```
adb install 2-Thor\P4GCompanion-1.0.apk
adb push P4G-Pack.zip /sdcard/Download/
adb push 2-Thor\Download\p4grun.cmd /sdcard/Download/
adb push 2-Thor\Download\p4g /sdcard/Download/
```

(Copy `P4G-Pack.zip` from the `1-PC` folder into the release folder first, or put its full path in that second line.) That installs the app and puts the pack, the launcher and the helper in the Thor's Download folder, so you can pick up at "Open **P4G Companion**" in step 3 above. Turn Wireless Debugging back off when you're done.

## Stuff to know

- The game doesn't actually store your max HP and SP, so the bars figure it out as you play. They're exact after your first full heal.
- Weather and your equipped Persona aren't shown yet. Those are on my list.
- I've only tested it on my own Thor Max with GameNative. Other dual-screen Android handhelds might work, but I haven't tried any.
- It only works with the Steam version through GameNative. Not the Vita version or any of the other ports.

## What it looks like

This is what your APK should look like after everything is made, albeit with your save data.

![The companion running live on the Thor's bottom screen in the living room](/images/articles/p4g-thor-companion/p4g-thor-status-living-room.jpg)

![Status tab: the date, money, your level, HP, SP, social stats, and the Investigation Team](/images/articles/p4g-thor-companion/p4g-app-status.jpg)

![Social Links tab: every Social Link with its arcana and rank](/images/articles/p4g-thor-companion/p4g-app-slink.jpg)

![Persona tab: your Persona stock with stats, skills, and weaknesses](/images/articles/p4g-thor-companion/p4g-app-persona.jpg)

![Compendium: registered Personas, with unregistered ones shown as silhouettes](/images/articles/p4g-thor-companion/p4g-app-compendium.jpg)

![Items tab: what's in your bag](/images/articles/p4g-thor-companion/p4g-app-item.jpg)

![Enemies tab: shadows you've encountered and their weaknesses](/images/articles/p4g-thor-companion/p4g-app-enemy.jpg)

![Cheats tab: god mode, infinite SP, heal, money, repeat time slot, and max social stats](/images/articles/p4g-thor-companion/p4g-app-cheats.jpg)

## Download

**[Download the Persona 4 Golden Companion v1.0](/downloads/p4g-thor-companion/P4G-Thor-Companion-1.0.zip)** (about 14 MB)

The zip has MakePack for the PC, the companion APK, the `p4grun.cmd` launcher and `p4glink.exe` helper for the Thor, the source code for MakePack and the helper if you want to check them out, and a README. There's no game content in it at all, so you'll need your own copy of Persona 4 Golden. And since the pack you build has the game's art in it, please keep that one to yourself and don't share it around.

The app also doesn't go online. It only talks to the helper running on the same device, with no ads and no analytics.

If you run into anything that doesn't work right, shoot me an email at [bloodsoakedmedia@gmail.com](mailto:bloodsoakedmedia@gmail.com). Let me know what device and GameNative version you're on and what you were doing when it happened, and a screenshot helps a lot.

Now if you'll excuse me, I have a Social Link with Chie that isn't going to max itself. Naoto's is right after.

- D.

---

*Persona 4 Golden is by Atlus and published by SEGA. This is an unofficial fan project and isn't affiliated with, endorsed by, or sponsored by Atlus or SEGA. The companion download doesn't include any of their art, music, or text. The header image is official Persona 4 artwork by Atlus. Persona is a trademark of Atlus.*
