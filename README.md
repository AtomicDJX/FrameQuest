<img src="branding/framequest-icon.png" width="96" alt="">

# FrameQuest

A game hub for the original Oculus Quest: PC games on a giant virtual screen, PC VR, your PC's desktop,
and the games installed on the headset, all from one controller-friendly home.

**Community:** [r/FrameQuest](https://www.reddit.com/r/FrameQuest/) on Reddit, for questions, ideas, screenshots and news.

> **Made with the help of Claude:** this project is made with the help of [Claude](https://claude.com), an AI by Anthropic, which wrote much of the
> code and text. FrameQuest isn't affiliated with Anthropic.

## What it does, and what it can't

| | Where the game runs | How |
|---|---|---|
| **PC games** | Your PC | Streamed by FrameQuest PC, which has [Sunshine](https://github.com/LizardByte/Sunshine) built in, up to 1440p at 72 fps |
| **PC VR** | Your PC | SteamVR, streamed by **FrameQuest PC**, the companion app in this project |
| **PC desktop** | Your PC | Its screens, pointer and keyboard, through FrameQuest PC, with up to three extra monitors |
| **On this Quest** | The headset | Launches installed Quest games and apps |

Running Steam games **on the headset itself** is still being worked on and is switched off in all three apps for now. What this file says
about it, marked with (off), describes how it works once it is
[switched on](#steam-games-on-the-headset-off).

All three apps show your Steam name and picture. FrameQuest PC reads them from the Steam on that PC and passes them to paired
headsets, encrypted like everything else between them. The phone app gets them from Steam's public profile page for the
account it is signed in to. If the phone or headset has animations switched off in Android's settings, the apps keep still too.

## Install

| Download | For |
|---|---|
| `FrameQuest-Quest.apk` | The original Oculus Quest. The other two bring it along |
| `FrameQuest-Phone.apk` | Android phones with Android 10 or newer |
| `FrameQuest-PC-Linux-x86_64.run` | A Linux PC, for PC games, PC VR and the PC's desktop: the installer, see [below](#install-framequest-pc) |

They are on the [releases page](https://github.com/AtomicDJX/FrameQuest/releases).

Turn on developer mode for the headset (in the Meta Horizon app, under the headset's settings). Then put FrameQuest on it in one of
these ways:

- **From your phone:** see [Set up a Quest from your phone](#set-up-a-quest-from-your-phone).
- **From FrameQuest PC:** **Settings > Put FrameQuest on a Quest**, by cable or over Wi-Fi.
- **With the Quest's browser:** in either app, **Put FrameQuest on a Quest > Browser** shows an address, such as `192.168.1.20:8080`.
  Open it in the headset and choose **Download**. The browser itself isn't allowed to install apps. If FrameQuest is on the
  headset already, it finds the download under **On this Quest**. The first time, open Android's **Files** app in the headset,
  then Downloads, `FrameQuest.apk`, **Continue** and **Install**. The page is only there while that window is open.
- **With adb:** `adb install -r FrameQuest-Quest.apk`

It appears in the headset's app library under **Unknown sources**.

To go straight into FrameQuest whenever you turn on the Quest, set **Settings > Open when the headset starts** to On. The first
time, the Quest asks you to allow "display over other apps", which is what lets an app open itself. FrameQuest uses it for
nothing else. If the Quest shows a question of its own at startup, such as about a USB cable, FrameQuest opens after you answer
it. Waking the Quest from sleep takes you back to whatever you had open, as before.

### Install FrameQuest PC

Open a terminal where you downloaded the file, and run it. It installs for you alone and needs no administrator:

    sh FrameQuest-PC-Linux-x86_64.run

Then open FrameQuest PC from your app menu. The same file updates it: close FrameQuest PC first. To remove it, choose **Uninstall
FrameQuest PC** from the right-click menu of its entry, or run the file with `remove` after its name. Your pairings and settings stay in
`~/.config/framequest-pc` until you delete that folder.

| What you need | For |
|---|---|
| 64-bit Linux from 2023 or newer (glibc 2.38): Ubuntu 24.04, Mint 22, Fedora 39, Debian 13, Arch and others | Everything |
| Steam | PC games, PC VR |
| An NVIDIA graphics card with NVIDIA's own driver | PC VR, PC desktop, Cast. PC games work without |
| SteamVR from Steam, not the Flatpak or Snap version | PC VR |
| PipeWire, and a desktop with the portal for screen sharing, such as KDE Plasma or GNOME | Sound, PC desktop |

It has been used on Arch with KDE Plasma and an RTX 3060 Ti. On Ubuntu 24.04 only installing and starting it has been tried. There is no Windows
version yet.

## Put other apps on the headset

FrameQuest for phones and for the PC can send any Android app to the headset, not only FrameQuest:

1. In the phone app, choose **Settings > Send apps to the headset**. On the PC it is on the first page, or drop APK files on the window.
2. Choose APK files, or paste a link to one. It is downloaded to the phone or PC first, and then sent over your own network, encrypted.
   On a phone, **Share > Send to the Quest** in another app does it too.
3. In the headset, FrameQuest says that it has arrived. Choose **Install**, and then Android asks once more.

If you aren't in FrameQuest then, it waits under **On this Quest**. Apps that you downloaded with the Quest's browser are listed
there as well, once you have allowed FrameQuest to see your files.

- The headset has to be on and connected to the phone or PC (**Settings > Connect a phone or PC**).
- It works with apps in one APK file, made for Android 10 or older and for ARM. Bundles (.xapk, .apks, .aab) don't work.
- Apps made for phones open as flat windows, and some need Google's services, which the Quest doesn't have.
- Only install apps from people you trust: they can do whatever you then allow them to.

## Virtual environments

**Settings > Virtual Environment** on the headset changes what is around you in FrameQuest: a glass dome under northern
lights, a winter lodge, a space station, a neon city and eleven more, each a FrameQuest take on one of the places in the
Quest's own home. The plain grid stays the default. A choice shows at once; press **Save** to open FrameQuest there next time.
Without it, the choice lasts until FrameQuest closes. The room darkens while you play a flat game, and PC VR games bring their own surroundings. How the places are made is in `environments/README.md` in the source.

**Look around**, on the home page or with Menu (B or Y in one-handed mode), puts the menu away so that you can move about:

| | Two controllers | One-handed | Bare hands |
| --- | --- | --- | --- |
| Walk | Left stick | Stick, on the left side | |
| Turn | Right stick, left or right | Stick, on the right side | Pinch the middle finger and move the hand sideways |
| Teleport | Right stick forward, aim, let go; or point at the floor and pull the trigger | The same, on the right side | Point at the floor and pinch |
| Sit down | Point at a chair, couch or cushion and pull the trigger | The same | Point and pinch |
| Pick up and throw | Trigger or grip on a thing; let go to drop or throw it | The same | Pinch; let go |
| Use a screen | Trigger on a TV, monitor or canvas; A or X on a handheld you hold | The same | Point and pinch |
| Menu | Menu, B or Y | B or Y | Pinch the ring finger |

A screen can show your PC's desktop, a PC game or YouTube, and stays where it is while you walk around it or sit down in front
of it. In its panel, **Take it off this screen** hangs the picture in front of you as usual. The plain grid can be walked in too,
but has nothing except a stand with the marker.

**The marker** lies in every place, glowing blue on a table. Pick it up to draw on walls, floors and furniture, or in the air. It
stays in your hand until you put it back:

| | Controllers | Bare hands |
| --- | --- | --- |
| Draw | Hold the trigger | Hold the pinch |
| Next color (there are eight) | A or X | Pinch the middle finger |
| Eraser, and back to the color | Hold A or X | Hold that pinch |
| In the air, or on surfaces again | Right stick forward (one-handed: on the right side) | Where there is nothing to draw on, it draws in the air |
| Undo, up to 20 steps | Right stick back (one-handed: on the right side) | |
| Put it back | Press the grip briefly, or open the menu | Make a fist for a moment |

Drawings are kept for each place by themselves, without Save. **Erase my drawing**, where you choose the place, clears the
one you are in.

**YouTube** is also on the home page, on a big screen in the air. It is YouTube's own website, so it talks to Google like a
browser does. Google doesn't allow signing in from inside other apps, so it works without your account.

## Set up your PC for flat games

You only need FrameQuest PC. Sunshine, which does the streaming, is inside it and needs no setup.

1. Open FrameQuest PC on the computer (see below for installing it).
2. On the headset open **PC games**, choose your PC and press **Show games**. New headsets pair with a six-digit number, once.
3. The first time, a window on the PC asks about remote control. Leave "without asking next time" ticked and choose **Allow**.

Your installed Steam games appear with their covers, plus Steam's Big Picture and the desktop. Games you install or remove
later follow by themselves within a minute, once nothing is being played.

- If the games are listed but no picture arrives, allow these through the PC's firewall: TCP 28465, 28470, 28491 and
  UDP 28479-28481, besides 28460.
- FrameQuest PC has to be open to play. The switch "Let the headset play this PC's games" in its settings turns this off.
- The picture and sound of flat games aren't encrypted on your own network; the controls are.
- Its files are in `~/.config/framequest-pc/sunshine`. Sunshine's own web page is locked, because nothing needs setting there.

Do you already run Sunshine yourself? It is left alone and can stay or go: the built-in one has its own settings and ports.
To play from yours instead, use its entry on the headset's **PC games** page and type the PIN at https://localhost:47990.
`scripts/sync-steam-library.py` adds your Steam games to it.

## Set up PC VR with FrameQuest PC

FrameQuest PC runs on the computer, plugs into SteamVR as a headset, and streams to the Quest. It needs Linux,
SteamVR from Steam, and an NVIDIA graphics card (it uses the card's HEVC encoder). Tested on an RTX 3060 Ti.

1. [Install FrameQuest PC](#install-framequest-pc) and open it.
2. On the headset open **PC VR** and choose your PC. If it isn't listed, enter its address.
3. The first time, both screens show a six-digit number. If they match, confirm on both.
4. SteamVR starts by itself. Start games from its library as usual.

For the best picture connect the PC by cable and the headset to 5 GHz Wi-Fi. If the headset can't find the PC,
allow TCP and UDP port 28460 through its firewall. The bitrate is under Settings on the headset.

If the picture stutters or breaks up, look at the PC's network cable first. A worn or old cable can bring the connection down to
100 Mbps, which one stream nearly fills. FrameQuest PC tells you when that is so. It lowers the bitrate by itself on such
a connection and whenever pictures get lost or late on the way, and raises it again once the way is clear.

**Good to know**

- The connection is encrypted, and only headsets you have paired can connect.
- While you play, the PC's sound goes to an extra output called "FrameQuest headset", so it is heard in the Quest and not on
  the PC. Your own output comes back when you stop, or a few seconds after the headset falls asleep. The switch for it is in
  FrameQuest PC's settings.
- While SteamVR is open, FrameQuest PC takes other headset drivers, such as ALVR's, off SteamVR's list and puts
  them back when SteamVR closes. If you quit FrameQuest PC first, they go back the next time you open it.
- ALVR swaps one of SteamVR's files for its own. PC VR works anyway, but SteamVR may start more slowly or show
  error 303. To undo it, close ALVR and use **Verify integrity of game files** on SteamVR in Steam.
  Do this before deleting ALVR, or SteamVR won't start for any headset.
- The headset's microphone isn't sent to the PC.

## Use your PC's desktop

Open **PC desktop** on the headset and choose your PC. It needs FrameQuest PC, paired as above, but not SteamVR.

- The first time, a window on the PC asks whether FrameQuest PC may see and control the screen. Leave "without asking next
  time" ticked and choose **Allow**, and it won't ask again. The PC has to be on and signed in.
- The panel over the desktop has the screen's size, distance and shape.
- **Move a screen** by its handle, the bar below it: point there, hold the trigger or grip, and move your hand. Holding the
  grip anywhere on the screen works too. Trigger and grip together also turn it with your hand. Meanwhile the stick brings it
  nearer or further (up and down) and makes it larger or smaller (left and right). FrameQuest remembers where you put it.
- **Several screens:** in the panel, under **Screens**, add up to three extra ones, wide or upright. Each is a real extra
  monitor for the PC while it is shown: drag windows onto it. If the PC has several monitors, those can be added as well.
  "Straighten" sets a turned screen upright again, and "Line them up again" puts all of them back.
- All screens share what the headset and the connection can carry. When everything moves at once, one or two screens stay
  smooth; with three or four each gets about 40 to 50 pictures a second.
- The PC's sound plays in the headset, as in PC VR.
- It works on your home network, not over the internet.
- A paired headset can do anything on the PC that you can. To forbid it, turn off "Let the headset use this PC's desktop" in
  FrameQuest PC's settings.
- If you change the PC's display scale while connected, close the desktop and open it again, or the pointer will be off.

It uses the desktop portal for screen sharing and remote control. Tested on KDE Plasma 6 with Wayland; GNOME should work too.

## FrameQuest on your phone

An app for Android phones (Android 10 or newer), also just called FrameQuest. Install `FrameQuest-Phone.apk` on the phone.

- **Pair it with the headset:** in FrameQuest on the Quest, open **Settings > Connect a phone or PC**. In the phone app, open
  **Settings > Connect your Quest**, choose the headset, and confirm on both that they show the same number.
- **Sign in to Steam** with your account name and password, then approve it in Steam's own app or type a Steam Guard code. The
  password is encrypted on the phone with Steam's key, goes only to Steam and isn't kept. What stays on the phone is the sign-in
  that Steam gives back, encrypted with a key that can't leave it. Steam's app lists it under Authorized Devices, where you can
  end it.
- **Games > On your PC:** starts, pauses and removes downloads on your PC from anywhere, through the remote downloads that
  Steam itself offers. Steam has to be open on that PC. Valve doesn't document this interface, so it may change.
- **Games > On the Quest (off):** starts them on the headset, which needs GameNative set up inside FrameQuest (see below) and signed
  in to Steam. If the headset is off, the phone keeps the request and passes it on when both are on the same Wi-Fi again.
- **The three dots (off)** on a cover say how a game should run on the Quest itself: one red is poor, two orange OK, three green
  good. It is an estimate from Steam's own facts about the game (`Rating.kt`). What you say on a game's page replaces it.
- **Cast** shows on the phone what the person with the headset sees in FrameQuest, under the same rules as on a PC (next
  section). The button in the picture's corner turns it sideways and fills the screen, which cuts off some
  of it above and below. Tap the picture to see all of it. The button or Back returns.
- **Gallery** shows the pictures and videos taken with the headset, to save to the phone, share or delete. The Quest asks once
  whether FrameQuest may read them: **Settings > Captures on your phone or PC** on the headset.

Everything between the phone and the Quest goes over your own Wi-Fi, encrypted, and works while the headset is on.

### Set up a Quest from your phone

The phone app brings the headset's app along. **Settings > Put FrameQuest on a Quest** installs it, without a PC:

- **USB-C cable:** connect the phone and the headset with a USB-C data cable, and allow it on both. If the phone doesn't see the
  headset, open the phone's USB notification and let the phone control the connection, or turn the cable round.
- **Wi-Fi, for updates:** once FrameQuest is on the headset and paired, the phone sends it newer versions. The headset checks
  that they are signed with the same key, and its wearer has to agree.
- **From the headset:** **Update**, at the top of Settings, asks the phone, or FrameQuest PC, for a newer version. FrameQuest has to be open there.
  The same button updates GameNative when it needs it.
- **Wi-Fi, for the first time:** a Quest 1 only accepts apps over Wi-Fi after it has been told to by cable, and forgets that when
  it restarts. **Allow installing over Wi-Fi** does this from the phone, and it is switched off again after installing. That
  connection is Android's own (adb) and isn't encrypted. Some Quest 1 systems ask the wearer before they let a phone or PC in, but others let
  in anyone on the same network while it is on, so only use it at home.

## The same on your PC

FrameQuest PC does what the phone app does, from the column on its left:

- **Connect it to the headset** once: on the Quest open **Settings > Connect a phone or PC**, then in FrameQuest PC choose
  **Settings > Connect your Quest**. This is apart from the pairing for streaming, so each can be ended by itself.
- **Games** signs in to Steam and shows your games. It downloads them through the Steam that is open
  here, or on another PC with your account (**Settings > Choose another PC**). **On the Quest (off)** sends them to the headset,
  with the same dots. If that can't be reached, they wait, and FrameQuest PC has to be open for them to start later.
- **Gallery** shows the headset's captures. **Save** puts them into Pictures/FrameQuest and Videos/FrameQuest, and **Copy** lets you
  paste them into another program. The circle in a picture's corner chooses several.
- **Settings > Put FrameQuest on a Quest** installs the headset's app by cable or over Wi-Fi, and updates it. Close other
  programs that use the headset's cable first, such as adb (`adb kill-server`) or SideQuest.
- Your picture at the bottom left opens your profile: how much you have played, and what lately.

The password goes only to Steam, as on the phone. What stays is Steam's sign-in, in `~/.config/framequest-pc/companion.json`, a file that
only your user can read but that isn't encrypted: whoever can read your files could use it. **Settings > Sign out** removes it.
Steam's app lists it as "FrameQuest PC" under Authorized Devices.

FrameQuest PC keeps a connection to the headset only while its window is in front, the headset is being used with this PC, or something is
being sent. For waiting downloads it looks every 15 minutes.

## Let someone at the PC watch

Press **Cast** in FrameQuest PC's window. A second window opens and shows what the person in the headset sees, in every part
of FrameQuest: its menus, PC games, PC VR and the PC desktop. It waits if the headset is off,
and starts by itself once FrameQuest is open there. Double-click the picture, or press F11, for full screen.

- The headset has to be paired with the PC, and both need version 0.9.0 or newer.
- The wearer is told when someone starts watching, and a small red dot stays in view until it ends. They can stop it in the
  quick menu or in **Settings**, and turn it off for good with **Settings > Cast to your PC**.
- Everything in view is shown, including what is typed on FrameQuest's keyboard. Only FrameQuest itself is cast, not
  Oculus's own menus or other apps.
- There is no sound. The connection is encrypted, like the rest.
- The wearer comes first: if the headset is busy, such as with four desktop screens, the PC gets fewer pictures per second.

## Controls

**Menus:** point and pull the trigger, or use the left stick with A and B. Right stick scrolls.

**Quick menu:** A or X brings up a small menu with **Home**, which goes back to FrameQuest and leaves whatever runs on the PC
open, and **Settings**. On the PC's desktop press the button. In PC games and PC VR hold it for a second, because games use A and X
themselves; under Settings, "Quick menu in games", you can change that to a press, or turn it off. In FrameQuest's own menus A and X
select.
With bare hands, hold thumb and middle finger together until it opens, without moving the hand; in PC VR use the panel instead.
In PC games, on the PC's desktop and in games on the headset, the right controller's **Oculus button** opens the quick menu too, as does
turning your bare right palm to your face and pinching. Press it twice, or while the quick menu is open, for Oculus's own menu.
The panel over a PC game has **Home** too.

**In PC VR:** the controllers are ordinary Touch controllers. Press the Oculus button (right) or tap Menu
(left) for SteamVR's menu. Hold Menu for a second for FrameQuest's panel.

The headset won't hand its Oculus button to apps, so FrameQuest closes Oculus's menu as soon as it opens and opens
SteamVR's instead. Oculus's menu may flash up briefly. To keep it open, press the button twice within two seconds, or press
it while FrameQuest's panel is open. Holding the button still resets the view.

**On the PC's desktop:**

| Controller | Bare hands | Does |
|---|---|---|
| Point | Point | Moves the pointer |
| Trigger | Pinch thumb and index finger | Click; hold to drag |
| Grip | Fist | Right click; hold and move: move the screen |
| Stick | Pinch the middle finger and move the hand | Scroll |
| B or Y | Pinch the ring finger | Keyboard, below the screen; again to close it |
| A or X | | Quick menu |
| Menu (one-handed: stick in + B or Y) | Turn the left palm to your face and pinch | FrameQuest panel |

**In a flat game, as a gamepad:**

| Touch controllers | Xbox pad |
|---|---|
| A, B, X, Y, sticks, triggers | the same |
| Grips | LB and RB |
| Tap Menu | Start |
| Hold Menu + left stick | D-pad |
| Hold Menu + X / A | View / Guide |
| Hold Menu + B, or hold Menu for a second | FrameQuest panel |

**In a flat game, as a pointer:** trigger is left click, grip is right click, stick scrolls, a short press of A is Enter, B is Escape.

**What the controllers look like:** FrameQuest shows the same models as the Quest's home, with buttons that move. It asks
the headset for them each time it starts, so none of Oculus's files are in FrameQuest. If the headset has none to give, it
draws a simple shape instead.

**One-handed mode:** play with a single controller, left or right, that switches between acting as the left one and the
right one. Turn it on under Settings, Controllers, or from the panel while you play. The controller you pressed last is
the one in use.

| With one controller | Does |
|---|---|
| Press the stick | Switch sides: one buzz for left, two for right |
| Hold the stick in for 3 seconds (PC VR) | Lock this hand, and any menu on it, where it is: one long buzz. Do it again to unlock |
| Hold the stick in (0.4 s) | The real stick click, for as long as you hold it. In PC VR, push the stick first, as for sprinting |
| Hold the stick in + A or X | Start in flat games, SteamVR's menu in PC VR |
| Hold the stick in + B or Y | FrameQuest panel |
| Hold the stick in + trigger | View (flat games) |
| Hold the stick in + grip | The stick becomes a D-pad until you let go of the grip (flat games) |

A trigger or grip you are holding when you switch stays held on the side you leave, so you can keep aiming, driving or
carrying something. Switch back and squeeze it again to let go. In PC VR the hand you leave stays where it was,
along with any in-game menu on it. To pick from a menu with the other hand, open it, hold the stick in for 3 seconds to
lock it in place, move the controller to where it is comfortable, press the stick to switch, then point and pull the
trigger. Switching back unlocks the hand. SteamVR draws no controller for a hand that is only waiting; it is still there. Hands also stay on when the headset loses sight of the controller. In menus and flat games the controller's edges glow blue as the left one and orange as the right one.
It works in PC games and PC VR; games installed on the headset read the controllers themselves.

**Hand tracking:** put the controllers down and use your bare hands, in FrameQuest's menus, flat PC games and PC VR. Hand
tracking has to be on in the Quest's own settings (Device); FrameQuest's switch for it is under Settings.

| With bare hands | Does |
|---|---|
| Pinch thumb and index finger | Trigger; in the menus, select |
| Make a fist | Grip. To pull the trigger while holding, stretch the index finger and bend it again |
| Pinch the middle finger | A or X. Keep it pinched and move the hand to push the stick; in the menus, scroll |
| Pinch the ring finger | B or Y; in the menus, back |
| Pinch the little finger | Stick click |
| Turn the left palm to your face and pinch | Menu: Start in flat games, SteamVR's menu in PC VR. Keep pinching for the FrameQuest panel |

A short middle or ring finger pinch counts as a quick tap; after half a second it counts as holding the button. A hand the
cameras lose sight of stays where it was. One-handed mode pauses while you use bare hands and returns with the controller.
Games see Touch controllers, so hands can't feel vibration and only thumb, index and the other three together are told apart.

## Use a gamepad

Open **Gamepads**, choose **Add a gamepad** and put yours in pairing mode. The first time, Android asks for permission for
location: it counts looking for Bluetooth devices as that.

| Gamepad | Pairing mode |
|---|---|
| Xbox (with Bluetooth) | Hold the small button at the top until the logo blinks fast |
| PS5 DualSense | Hold Create and the PS button until the light blinks fast |
| Switch Pro Controller | Hold the small round button at the top until the lights run |
| Switch 2 Pro Controller | The same, each time you want to use it here |
| Steam Controller (2026) | With it off, hold the right bumper and B, and press the Steam button |
| Steam Controller (2015) | With it off, hold Y and press the Steam button. Needs Valve's [Bluetooth firmware](https://help.steampowered.com/en/faqs/view/1796-5FC3-88B3-C85F) |

It works in FrameQuest's menus, in flat PC games, and through FrameQuest PC in PC VR and on the desktop, where games see an
Xbox 360 controller. Start and Select together open the panel. All gamepads act as one player.

- The Switch 2 Pro isn't registered with the headset, because that would make it forget your Switch 2.
- On Nintendo gamepads the buttons go by their place, so B is where an Xbox controller has A. **By letter** swaps that.
- Vibration, motion sensors, touchpads, and the extra back buttons aren't passed on. The 2015 Steam Controller's right pad
  is the right stick.
- FrameQuest PC needs write access to `/dev/uinput` for its virtual gamepad. Steam's own rules for controllers give you that.
- Tried with simulated Xbox, PS5 and Switch Pro controllers. Both Steam Controllers and the Switch 2 Pro talk a protocol of
  their own; that part has only been checked against the layouts other projects published, not with a real one.

## Steam games on the headset (off)

This is switched off for now. To work on it, set `gamesOnQuest` to `true` in
`shared/android/app/framequest/look/Switches.kt` (headset and phone) and in `pc/src/companion.h` (PC), and build again. Switching it off removes
nothing from a headset: GameNative and its games stay installed.

Under **On this Quest**, **Set up** downloads [GameNative](https://github.com/utkarshdalal/GameNative) (0.6 GB), checks it and
hands it to Android to install. **Open Steam games** then shows it on a panel inside FrameQuest. You sign in to Steam there,
download games and play them without a PC. GameNative is a separate app by other people and sends them usage statistics.

- **Controls:** trigger taps, grip goes back, the stick scrolls, B or Y is the keyboard, A or X the quick menu. In the panel
  (Menu) the controllers can be switched to being a gamepad instead. The panel moves by its handle, like a desktop screen.
- **Home** in the quick menu leaves it open and paused; "Go back to it" returns to the same place.
- **How it gets inside:** Android 10 only lets an app show its own windows on another app's panel, so FrameQuest adds a small
  helper to its copy of GameNative before installing it (`Graft.kt`, `guest/GuestService.java`) and signs that copy with a key
  that never leaves the headset. The helper answers only to FrameQuest. GameNative's licence, GPL-3.0, allows such changes.
  Updates then come through FrameQuest, not GameNative.
- **Android 10:** GameNative 1.4.2 uses a system function that came with Android 11 (`memfd_create`), and crashes without it when a
  game starts. The helper brings it along (`guest_shim.c`).
- **If GameNative is already installed**, choose **Set up inside FrameQuest**. Android has to remove the old one first, so you
  sign in and download your games again, and saves that aren't in Steam Cloud are lost.
- What you type with FrameQuest's keyboard, your Steam password included, passes through FrameQuest to GameNative. It isn't
  stored or sent anywhere else. Steam's QR code sign-in avoids typing it.

Expect small, 2D and older games. Phones that run big ones have a much newer graphics chip: the Quest 1's Adreno 540 has neither
a Turnip driver nor the Vulkan features that DXVK needs for DirectX 9 to 11. In a game's settings in GameNative, under
**Graphics**, set **Display Server** to **X11**: its default there, Gamescope, stops with "failed to find physical device" on this
chip. If a game still doesn't start, try **GL** as the **Display Renderer**, then **WineD3D** as the **DX Wrapper**. For everything else, stream from a PC.

## Feedback

**Settings > Feedback** in all three apps opens a new issue on [GitHub](https://github.com/AtomicDJX/FrameQuest/issues), with
the app's version, the device's model and its Android version filled in. You write and send it yourself, which needs a GitHub account, and anyone
can read it. On the Quest, a connected phone or PC offers to open the page; without one, the Quest's browser does.

## Build

The complete source is `FrameQuest-source.tar.xz` on the [releases page](https://github.com/AtomicDJX/FrameQuest/releases), next to the apps that were built from it.

Needs JDK 17 or 21, Android SDK 35 with build-tools 35, NDK 27.3.13750724, CMake 3.31.6 and Gradle 8.11.

    ANDROID_NDK_ROOT=... scripts/build-openssl.sh /path/to/openssl-3.5
    scripts/notices.sh /path/to/openssl-3.5                                     # the licences of what is inside
    gradle :app:assembleRelease      # what you install
    gradle :app:assembleDev          # adds adb-only test commands, see TestHooks.kt
    gradle :mobile:assembleRelease   # FrameQuest for phones, with the headset's app inside

FrameQuest PC needs a C++17 compiler, CMake, Ninja, glslc, Qt 6 (with D-Bus, Network and, to play videos, Multimedia), FFmpeg, PipeWire, Opus, OpenSSL, and the Vulkan
and NVIDIA codec headers (set `QF_HEADERS` if they aren't installed system-wide):

    scripts/build-pc.sh              # writes FrameQuest-PC/, with the headset's app inside: build that first

The script also packs Sunshine's published build (42 MB, checked by its checksum); where to get it is at the top of the script.
What that makes runs on systems like yours. The published one is built on Ubuntu 24.04 in a container, with Qt and FFmpeg inside:

    scripts/build-portable.sh        # the same, see the top of it for what it needs
    scripts/build-installer.sh       # packs FrameQuest-PC/ into one file

Android only installs an update that is signed with the same key as what is there. Set `QF_SIGNING` to a folder with your own
`framequest.jks` and `password.txt` to sign with it; otherwise your debug key is used. `scripts/make-source.sh` packs this source.

- `pc/driver/`: the SteamVR driver. `pc/src/`: capture, encoding, sound, network. `pc/ui/`: the window
- `pc/src/quest.cpp`, `steamweb.cpp`, `adb.cpp`, `companion.cpp`: what the phone app does, on the PC, tested by `scripts/test-pc.sh`
- `shared/`: the protocol both apps speak
- `app/src/main/cpp/pcvr.cpp`: the headset's side of PC VR and the PC desktop
- `app/src/main/cpp/cast.cpp`: shows the PC what the headset sees; `pc/src/cast.cpp` and `pc/ui/Cast.qml` are the other end
- `pc/src/games.cpp`: runs the built-in Sunshine, its pairings and its list of games, tested by `pc/tests/games_test.cpp`
- `pc/src/desktop.cpp`: the PC's side of the desktop: permission, capture, pointer and keyboard
- `app/src/main/cpp/quest_model.cpp`, `controller_model.cpp`: the headset's own controller models
- `mobile/`: FrameQuest for phones. `app/src/main/cpp/phones.cpp` and `Phones.kt` are the headset's end, `Gallery.kt` its captures;
  the connection is tested by `scripts/test-phone.sh`
- `Apps.kt` in `app/` and `mobile/`, `pc/src/apps.cpp`: apps for the headset, and the page for its browser (`shared/web/get.html`)
- `mobile/.../Adb.kt`, `Cable.kt`, `Setup.kt`: installing on a headset from the phone, tested by `scripts/test-adb.sh`;
  `app/.../Update.kt` takes updates from the phone
- `app/src/guest/java/app/questframe/guest/Loads.java`: starts downloads in GameNative
- `app/src/main/cpp/xr_app.cpp`: OpenXR session, screen layers, controller input
- `app/src/main/cpp/onehand.h`: one-handed mode, tested by `pc/tests/onehand_test.cpp`
- `app/src/main/cpp/hands.h`: hand gestures, tested by `pc/tests/hands_test.cpp`
- `app/src/main/cpp/streamer.cpp`: network stream, video decoding, audio
- `app/src/main/java/app/questframe/Host.kt`: pairing and talking to Sunshine
- `app/src/main/java/app/questframe/pads/`: gamepads, tested by `scripts/test-pads.sh`
- `pc/src/pad.cpp`: the virtual gamepad on the PC, tested by `pc/tests/pad_test.cpp`
- `app/src/main/java/app/questframe/SteamHere.kt`: fetching and installing GameNative
- `app/src/main/java/app/questframe/Graft.kt`, `app/src/guest/`: the helper that shows an app inside FrameQuest, tested by
  `scripts/test-graft.sh`
- `app/src/main/cpp/grab.h`: moving and turning screens, tested by `pc/tests/grab_test.cpp`
- `app/src/main/java/app/questframe/ui/`: the interface

Two Quest 1 quirks worth knowing: its firmware aborts apps whose manifest names a headset it doesn't
recognise (`quest3`), and it shows Surface layers upside down unless told otherwise.

## Contributors

- [AtomicDJX](https://github.com/AtomicDJX): the idea, the direction and testing on real devices
- [Claude](https://claude.com), an AI by Anthropic: code, design and documentation

## Licence

GPL-3.0, because it is built on [moonlight-common-c](https://github.com/moonlight-stream/moonlight-common-c). It comes without any warranty.
FrameQuest PC contains [Sunshine](https://github.com/LizardByte/Sunshine/tree/v2026.516.143833) (GPL-3.0), as published by its makers,
and Qt 6 (LGPL-3.0), FFmpeg (LGPL-2.1) and some smaller libraries. Also uses OpenSSL, Opus, Expat, nanors, Basis Universal
(Apache 2.0, with Zstandard, BSD) and the Khronos OpenXR loader; FrameQuest PC uses Valve's OpenVR driver interface and PipeWire. All
licences are in the folder `LICENSES` of FrameQuest PC and inside the Android apps. How the Steam Controllers and the Switch 2 Pro talk over
Bluetooth comes from [SDL](https://github.com/libsdl-org/SDL) (zlib), [bluepad32](https://github.com/ricardoquesada/bluepad32) (Apache-2.0) and
[switch2-pro-controller-windows](https://github.com/jony25/switch2-pro-controller-windows) (MIT). Not affiliated with Valve, Meta, Anthropic, Microsoft, Sony,
Nintendo, DroidDeck or GameNative.
