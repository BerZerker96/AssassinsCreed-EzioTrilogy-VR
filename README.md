<img width="6170" height="2054" alt="AC2VR_screenshot_2026-11-16_17-11-22" src="https://github.com/user-attachments/assets/02d0936e-b15d-4567-b5d3-e5e2b613c56d" />
<img width="2376" height="1008" alt="acvr" src="https://github.com/user-attachments/assets/ac4ee188-d011-45dd-929d-cb35e20b0d66" />
<div align="center">

# 🦅 Assassin's Creed Ezio Trilogy VR Mods

**VR for Assassin's Creed II, Brotherhood and Revelations on PC**

Stereo 3D or true stereo · head and position tracking · first person · in-headset settings panel · any OpenXR headset

![version](https://img.shields.io/badge/version-0.16.0-c0392b) ![games](https://img.shields.io/badge/games-AC%20II%20%7C%20Brotherhood%20%7C%20Revelations-222) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Pimax%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>


<img width="6170" height="2054" alt="AC2VR_screenshot_2026-11-16_17-11-22" src="https://github.com/user-attachments/assets/b23d10a7-d41c-43fd-97be-ee533abd930f" />


---

## 📦 Install

1. Open the folder for your game and copy everything inside it next to the game's exe.

   | Folder | Game exe |
   |---|---|
   | `Assassins Creed II` | `AssassinsCreedIIGame.exe` |
   | `Assassins Creed Brotherhood` | `ACBSP.exe` |
   | `Assassins Creed Revelations` | `ACRSP.exe` |

2. Start your VR software (SteamVR, Pimax Play, Virtual Desktop, Oculus …), then start the game. VR starts by itself.

Works with the Ubisoft Connect, Steam and retail versions: the mod finds the game code it changes by its bytes, not by fixed addresses, so it does not depend on one exact exe. Tested with AC II 1.01, Revelations 1.03 and the Brotherhood exe most installs have; the log names your exe's size, build date and store. To uninstall, delete the copied files.

### ⚠️ Read this before playing or reporting

- These rules hold for every mod on this VR framework. Setups that break them are not supported, and reports from them are answered with this list.
- **Motion smoothing must be OFF.** Oculus ASW, SteamVR Motion Smoothing and Virtual Desktop SSW halve the frame rate and invent every other frame: motion warps and the world seems to change scale when you turn. Oculus: Ctrl + Numpad 1 while the game runs, or Oculus Debug Tool > ASW Off. SteamVR: per-app Motion Smoothing off. Virtual Desktop: SSW off. (The one exception is the mod's own **View > Headset smoothing** option, if you choose it there; the setup check then only notes it.)
- **Use this mod alone, installed once.** No other mods for these games at the same time: AC2 Tweaker, Modern Fixes and other fixes, other VR mods, ASI loaders with other plugins, ReShade, camera / FOV tools. The mod already has these settings in its own panel. The one exception is Auditore's Perspective (`AC2FirstPerson.asi`) for AC II, which the mod supports.
- **No OpenXR layers or FOV cropping.** OpenXR Toolkit, VectorXR and other API layers, and the Oculus Debug Tool FOV-Tangent Multiplier, change the field of view, resolution or frame rate the mod is given. Switch them off.
- **Picture problems:** test at **View > Render resolution** 1.0 first.
- **Reports:** both logs from the same run (`ac2vr.log` / `acbvr.log` / `acrvr.log` and the `.prev.log` of the run before; they are rewritten at every start), the mod version, your headset and VR software, and what you did when it went wrong. Easiest: **View > Make a report folder** copies all of it into one folder. Press **View > Mark an issue in the log** when you see the problem and give the USER MARK number.
- **The setup check:** search the log for SETUP (problems are framed by ===== lines); the VR panel's status line shows "SETUP: n problems". Fix every SETUP problem before reporting.

---

## 🎮 Controls

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` (any pad) | Open / close the VR panel |
| `Space` or `F9` | – | Recentre the view |
| `End` | – | First person on / off |
| `Delete` | – | Screenshot |
| `F8` | – | Next VR mode (stereo 3D, true stereo, head-tracked mono, flat screen) |

**Change any of them, or bind more** on the VR panel's last tab, **Hotkeys**. Each function can have a keyboard key or combination and a button or combination on any connected controller: Xbox-style pads (buttons, Guide, triggers, sticks) and any other controller, such as PlayStation, Nintendo or generic pads, wheels, flight sticks and pedals (buttons, hats, axes). PlayStation, Nintendo and other gamepads can also move around the panel (d-pad or stick, Cross / A to change, Circle / B to close, L1 / R1 for tabs). Select a row, press A, Enter or click it, then press what you want. To unbind a function, click the **X** in front of its binding, or press Left to select the X and then A or Enter; this clears both the keyboard and the controller binding. The panel's own hotkey has no X, so the panel can always be opened. More functions are listed there unbound: true stereo on / off, world scale, HUD size, horizon lock, headset smoothing and others. Use a two-button combination on the controller, such as `LB + D-pad up`, so the game doesn't also react; while you hold a bound combination, the game doesn't see those buttons, triggers or sticks. A button that is also part of a longer bound combination (LB alone and LB + Y) acts when you let it go, so pressing the combination never fires both. Keyboard hotkeys only work while the game's window is in front.

**Mouse on the panel:** while the panel is open, the mouse works only the panel. Point at a row to select it, click to change it, click the left part of a value to lower it, right-click to reset to the default, scroll with the wheel, and click a tab to open it.

The view also recentres by itself once, 30 seconds into gameplay.

---

## 🥽 Your headset is set up automatically

The mod reads your headset's field of view and recommended resolution. It sets the shape and resolution of the game's picture to match, so the picture fills your view at the sharpness your VR software asks for. If you change your VR software's resolution or supersampling setting, the mod follows it.

- The first time you use a new headset, the mod measures it and saves the result. Everything is exact from the next launch.
- The game's field of view is widened to your headset's, so nothing is cut off at the edges and nothing pops in as you turn your head.
- Want it sharper? Raise **View > Render resolution** in the VR panel (for example 1.25). Want more fps? Lower it.

---

## 👀 Stereo methods

**View > VR mode** has two kinds of stereo. You can switch while playing.

- **Stereo 3D (alternate eye)**: the mod draws the eyes in turn (left, right, left, right), one per game frame. It's light on the GPU. Pick the method in **View > Stereo method** (table below).
- **True stereo (both eyes per frame)**, the default: the mod draws every frame twice, once per eye, the way NVIDIA's 3D Vision driver did. Both eyes show the same moment, so there's no eye lag or shimmer on moving things. Shadows are shared by both eyes, while lighting, effects and the HUD are drawn per eye. It costs about twice the GPU work: lower **View > Render resolution** if the frame rate drops. It also needs more video memory: if the game runs short, true stereo turns itself off for that session and the mod switches back to Stereo 3D, so the game keeps running. The log says when this happens.

Stereo methods for **Stereo 3D (alternate eye)**:

| Method | What it does |
|---|---|
| **Same-tick AER (even clock)** | The default. Every frame moves the game forward by exactly the same step, so motion is even and the depth of moving things stays steady. |
| **Alternate eye (AER)** | The game runs exactly as normal. |
| **Same-tick classic (0.8.8)** | The older method: the second eye of each pair reuses the first eye's camera. |

**More fps per eye:** use **True stereo**: each eye gets a new picture every frame, at the headset's full refresh if your PC keeps up.

**Headset smoothing** (**View > Headset smoothing**, switch it while playing to compare) uses the smoothing in your VR software: Pimax Smart Smoothing, SteamVR Motion Smoothing, Meta ASW or Virtual Desktop SSW. **Turn it on there too.**

| Setting | What happens |
|---|---|
| **Off** (default) | Never smooths. |
| **Always** | The headset shows a new stereo picture at half its refresh rate and makes the picture in between. Each eye gets a picture at every refresh, instead of every second one. The game still runs at full speed. |
| **Only when fps drops** | Every frame is real while the game keeps up with the headset. Smoothing takes over only when it can't. |

No setting lowers the game's own fps: the mod paces the game to the headset's full refresh rate even while your VR software runs at half rate.

The in-between pictures are made by your VR software from the picture alone, so fast motion and the edges of the view can smear. If you don't like the look, pick another setting. If your VR software's smoothing is off, the mod notices after 15 seconds and switches to "Only when fps drops" for that session.

---


**Installed in Program Files?** If the game folder is write-protected (disc or Ubisoft Connect installs), the mod keeps its log, config and screenshots in `%LOCALAPPDATA%\<game>VR` (for example `ACRVR`). Editing the config in the game folder still works: it is copied over when it is newer.
## ✨ What you get

- **Real 3D with head tracking.** Your head moves the game's own camera, so the game draws everything you look at, with no pop-in.
- **Full field of view,** with a soft, blurred fill at the very edges and auto zoom in narrow cutscene shots.
- **Shadows across the whole view** (Brotherhood, Revelations) and **no depth-of-field blur**.
- **Built-in first person** (`End`), with adjustable eye height and position.
- **Decoupled pitch:** the camera stays level and you look up and down with your head (less motion sickness).
- **Max draw distance and detail, 4096 shadows, intro videos skipped.**
- **Smooth frame pacing:** a frame cap at your headset's refresh rate, a short GPU queue for low lag, and no Windows throttling.
- **Menus and videos** on a flat virtual screen.
- **Safe with speed hacks:** they change only the game, never the VR timing.

---

## 🧰 VR panel (`Insert` / `L3 + R3`)

| Tab | What's there |
|---|---|
| **View** | Stereo (VR mode: true stereo (default), stereo 3D, head-tracked, flat screen; stereo method; world scale; positional tracking) · Performance (resolution source, render resolution, frame limit, headset smoothing, GPU frames ahead, headset refresh rate) · Recenter · Picture edges · Reporting a problem (mark an issue in the log, make a report folder) |
| **Camera** | Camera (decoupled pitch, horizon lock) · Camera offset · First person (on/off, start in first person, eye height, offsets) |
| **HUD** | HUD size · HUD position |
| **Cutscenes** | Camera cuts (dim amount and time, both eyes switching together, preview) · Cut detection · Effects (depth of field) |
| **Graphics** | Picture shape (aspect ratio) · Detail (draw distance, shadows, letterbox) |
| **Screen** | Flat screen · This panel (size, opacity, mouse speed) · Screenshots · Start-up |
| **Advanced** | Picture and culling (incl. true stereo wider near culling, off by default) · Head tracking |
| **Hotkeys** | Every function you can bind to a key or controller button (always the last tab) |

Each option's help text ends with its default. Options that only apply to one mode are shown only in that mode.

Settings are saved in the config file next to the game exe (`ac2vr_config.txt`, `acbvr_config.txt` or `acrvr_config.txt`). Delete that file to get the defaults back.

---

## ❓ Problems?

- **No picture in the headset:** start your VR software before the game, and make sure it is the active OpenXR runtime.
- **Low fps or stutter:** lower **View > Render resolution** (0.8 helps a lot), or switch **View > VR mode** to Stereo 3D (half the GPU work of true stereo).
- **Jumps, climbing or timed missions act up:** these games were built for 60 fps, and in VR they run at your headset's refresh rate. Set the headset to a lower refresh rate in your VR software (72, 80 or 90 Hz).
- **Xbox controller shows numbered buttons or the triggers do nothing (Brotherhood, Revelations):** these games only treat a controller as an Xbox controller if their own old check recognises it, and that check misses Xbox controllers on Bluetooth. The mod fixes the check (`xbox_controller_fix = true`). The games look for controllers only when they start, so connect the controller first. If the game still uses keyboard and mouse, choose the controller in the game's controls options.
- **Revelations: the picture shakes or flickers on Windows 10 / 11:** a known problem with the game itself. Ubisoft's fix is to rename `systemdetection.dll` in the game folder (to `systemdetection_0.dll`, say).
- **Anything else:** the mod writes a log next to the game (`ac2vr.log`, `acbvr.log` or `acrvr.log`). Send it with your report. Every 10 seconds it records fps, frame times, hitches and what limits the frame rate, and every long frame gets a line saying where the time went.

---

## 🏗️ Building

Each game folder's `source` folder holds the full source. Build with MinGW-w64:

- `scripts/build.sh` builds AC II, `GAME=acb scripts/build.sh` builds Brotherhood, `GAME=acr scripts/build.sh` builds Revelations.
- `OPENXR_SDK=<OpenXR-SDK source> scripts/build_host.sh` builds `XrBridgeHost_smooth.exe`.

Technical details are in `NOTES.md`, and the history is in `CHANGELOG.txt`.

---

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | Dragon Age II VR framework these mods are built on: XrBridge OpenXR host, vrkit VR panel, proxy loader |
| **Sergeanur** | EaglePatchAC2: draw distance, shadow and intro patches (MIT) |
| **HenryPDT** | AC-Definitive: game structures, camera and player data, FPS unlock site, Brotherhood intro skip |
| **Paul44** | AC II Cheat Engine table: player and camera pointer chains |
| **RototRobot** | Tomb Raider: Legend VR: head pose on the engine camera, culling research |
| **junglejuz** | Batman Arkham VR mods: first-person camera placement and lean clamp idea |
| **MonsterDeadWood** | Assassin's Creed (AC1) VR mod: the first-person pointer in engine as guide |
| **praydog / UEVR** | The synchronized-sequential AER idea that started the same-tick work |
| **ACR-3D-6DOF** | Confirmed the camera field of view in Revelations |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Sean Barrett** | stb_image_write (MIT / public domain) |
| **Khronos Group** | OpenXR (Apache 2.0) |

<sub>Assassin's Creed is a trademark of Ubisoft Entertainment. These are unofficial fan mods with no game files included. You need your own copy of each game.</sub>
