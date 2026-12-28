# Lemmings VR

![Lemmings VR](docs/images/header.jpg)

Six DOS Lemmings games, fully decompiled and rebuilt in C, then brought into VR by Game Or Die. The level stands in front
of you in a world made from its own ground. Point at a lemming and give him a job, or lift him off the level, put the job
on him and set him back down. It plays from a PC, or on its own on a Quest 3 or a Steam Frame. No headset? All six play
on the monitor too.

The six: Lemmings, Oh No! More Lemmings, Xmas Lemmings 1991, Xmas Lemmings 1992, Holiday Lemmings 1993 and Holiday
Lemmings 1994.

## What you need

- To play on a PC: Windows 10 or 11, and for VR a PC VR headset (SteamVR, Virtual Desktop, Quest Link or any OpenXR
  runtime).
- To play on the headset itself: a Quest 3 or a Steam Frame, and a Windows PC once, to install it.
- Your own copy of at least one of the games. They are not included.
  - Lemmings and Oh No! More Lemmings: the DOS CD-ROM edition. With its disc image (a .cue with its .img or .bin) you also
    get the CD's own music.
  - Xmas Lemmings 1991 and 1992, Holiday Lemmings 1993 and 1994: the DOS versions, as a folder or a zip.
  - The 1991 floppy edition of Lemmings, the Windows versions and the console versions do not work.

## Install on a PC

**The easy way:** download **[Lemmings VR Installer.exe](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/latest/download/Lemmings.VR.Installer.exe)**,
double-click it and press **INSTALL**.

Or by hand: download `Lemmings-VR-1.1-PCVR.zip`, unzip it, and double-click `Setup.bat`. Setup installs the game for you
(no administrator) and looks for your games in the usual places: your Desktop, Documents and Downloads (OneDrive too),
LaunchBox, eXoDOS, RetroBat, and the Games and DOS folders on each drive. If it does not find them, drag a game's folder,
a zip or the CD's .cue onto the window. It makes a desktop shortcut and, if you want, a Steam library entry.

You do not need all six. The others stay dark on the main menu until you add them: run Setup again when you have more.

VR starts by itself when a headset is on.

The game's folder is portable: your saves, settings and games are kept inside it, so you can copy it to another drive or
PC. Updating keeps your saves and settings. To remove the game, run `Uninstall.bat` in its folder (your saves stay).

## Install on Quest 3 or Steam Frame

Download `Lemmings-VR-1.1-Quest-and-Steam-Frame.zip` and unzip it on your PC.

- Quest 3: turn on Developer mode, plug the headset into the PC, and double-click `Setup.bat`. The game is then in the
  headset's Library, under Unknown Sources.
- Steam Frame: turn on Developer Mode, set a user password and install Lepton, then double-click `Setup Steam Frame.bat`.
  The game is then in the Frame's Library.

The README in the zip has each step. Setup finds your games on the PC and copies them to the headset, and keeps a copy of
your settings and saves on the PC every time it runs.

## Playing in VR

- Point at a lemming and pull the trigger, then at a job: he gets it. Or pick the job first: it stays on for every
  lemming you press, until you pick another, run out of it, or press away from them.
- PLAY starts the furthest level you have reached in that game. New Level lets you pick an earlier one.
- Or lift him: your hand or the laser on him, then the grip. Take a job from its stone with the other hand and drop it on
  him, then set him down.
- The stones in front of the level pause, set how fast lemmings come out, change the speed, rewind, and blow them all up.
- One grip moves the level. Both grips pulled apart make it bigger, pushed together smaller.
- Hold both hands together, palms up, and the Game Tome opens: the Lemmings manual as a book in your hand, with a controls
  page and pages for your own notes. The game waits while you read.
- Y or the Menu button opens the options. On the Steam Frame, D-pad down is X and the other three directions are Y.

On the monitor: mouse and keyboard as in the DOS games, or a gamepad. Tab opens the options, and the Game Tome is
there too.

Played on a Quest 3, both from a PC through Virtual Desktop and on the headset itself, and on a Steam Frame by itself.
Other PC VR headsets should work too. We have not tried them.

## For tools and hubs

`Setup.bat -Quiet -Json [-Detect | -Uninstall | -Collect] [-NoShortcuts] [-AddToSteam | -NoSteam] [-CloseSteam]
[-Install <folder>] [-GamePath "<folder, zip or .cue>;<another>"]`. Exit codes: 0 done, 1 none of the games found, 2 error.
With `-Quiet` and no game found, Setup opens the Windows file picker (`-NoPrompt` keeps it shut). The installed version is
in `version.txt` in the game's folder.

## Support

Something went wrong? Press SEND LOGS on the game's page in the Game Or Die Installer and say what happened.

Mods are always free. If you'd like to support more ports: https://patreon.com/GameOrDie

## License

Free to play; all rights reserved by Game Or Die (see LICENSE). The Lemmings games and their names belong to their owners.
Other people's parts keep their own licenses, listed in the download's licenses folder.
