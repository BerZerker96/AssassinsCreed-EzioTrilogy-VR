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

Works with the Ubisoft Connect, Steam and retail copies: the mod finds the game code it changes by its bytes, not by fixed addresses. The log names your exe's size, build date and store. To uninstall, delete the copied files.

## ⚠️ Before playing or reporting

- **Motion smoothing off** in your VR software (Oculus ASW, SteamVR Motion Smoothing, Virtual Desktop SSW). It halves the frame rate and warps motion.
- **This mod alone.** No other mods, ReShade, ASI plugins or camera / FOV tools. The one exception is Auditore's Perspective (`AC2FirstPerson.asi`) for AC II.
- **No OpenXR layers or FOV cropping** (OpenXR Toolkit, VectorXR, Oculus Debug Tool FOV-Tangent Multiplier).
- **Check the log:** search it for **SMOKE TEST** (PASS = everything works, CHECK names what failed) and **SETUP** (fix every setup problem before reporting).
- **Reports:** use **View > Make a report folder** and send that folder. Press **View > Mark an issue in the log** when you see a problem and give the USER MARK number.

---

## 🎮 Controls

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | Open / close the VR panel |
| `Space` or `F9` | – | Recentre the view |
| `End` | – | First person on / off |
| `Delete` | – | Screenshot |
| `F8` | – | Next VR mode |

Every function can be bound to another key or button on the panel's **Hotkeys** tab. The view also recentres by itself 30 seconds into gameplay.

---

## 🥽 Headset

- The mod reads your headset's field of view and resolution and matches the game's picture to them. Nothing is cut off at the edges and nothing pops in as you turn your head.
- **Sharper or faster:** set **View > VR resolution** and press **APPLY**. It changes while you play and is saved at once; **HEADSET DEFAULT** goes back to x1.00. **View > Sharpening** adds edge contrast at almost no cost.
- If you change the resolution in your VR software while playing, the mod follows within 10 seconds.
- If your VR software restarts or the headset sleeps, the game keeps running and VR comes back by itself.

## 👀 VR modes (View > VR mode)

- **True stereo** (default): both eyes drawn from their own camera every frame.
- **Stereo 3D**: the eyes are drawn in turn, one per frame. About half the GPU work.
- **Head-tracked screen** and **flat screen** for menus or comfort.

## ✨ What it does

- Your head moves the game's own camera, and the field of view is widened to your headset's.
- Built-in first person, decoupled pitch (you look up and down with your head) and a horizon lock in combat.
- Cutscene cuts are plain cuts by default; a blend or dim transition can be turned on (**Cutscenes** tab: off, blend or dim).
- Menus and videos on a flat virtual screen; loading screens in 3D.
- Shadows across the whole view, no depth-of-field blur, intro videos skipped.
- A frame cap at the headset's refresh rate and a short GPU queue for low lag.
- Safe with Cheat Engine's speed hack at any speed.

---

## 🧰 VR panel tabs

**View** (VR mode, VR resolution, frame limit, sharpening, reporting) · **Camera** (first person, pitch, horizon lock) · **HUD** · **Cutscenes** · **Graphics** (draw distance, shadows, picture shape) · **Screen** (flat screen, panel) · **Advanced** · **Hotkeys**

Each option's help text shows its default. Settings are saved in `ac2vr_config.txt`, `acbvr_config.txt` or `acrvr_config.txt` next to the game exe; delete the file to get the defaults back.

---

The panel is red in all three games, with each game's own tint, font and faint background motif (`panel_pattern = false` turns the motif off). `panel_theme = classic` in the config brings back the red look; `panel_accent = RRGGBB` sets your own colour; a `menu_font.ttf` next to the game exe sets your own font.

## ❓ Problems

- **No picture in the headset:** start your VR software before the game and make sure it is the active OpenXR runtime.
- **The game crashes at start:** turn on **Advanced > Safe mode** (`safe_mode = true`). Engine patches stay off; VR still works.
- **Low fps or judder:** lower **View > VR resolution** and press APPLY, or use **Stereo 3D**. In Revelations leave **Graphics > Max draw distance** off (the default there).
- **Hitches on Intel 12th gen or newer:** `cpu_cores = auto` keeps the game on the P-cores. The default is `all` (Windows decides), which played smoother in the Revelations logs.
- **Jumps, climbing or timed missions act up:** the games were built for 60 fps. Set the headset to 72, 80 or 90 Hz.
- **Xbox controller on Bluetooth not recognised (Brotherhood, Revelations):** the mod fixes the games' check. Connect the controller before starting the game.
- **Revelations shakes or flickers on Windows 10 / 11:** a known problem with the game itself. Rename `systemdetection.dll` in the game folder (to `systemdetection_0.dll`, say).

---

## 🏗️ Building

The `source` package holds the full source. Build with MinGW-w64: `scripts/build.sh` (AC II), `GAME=acb scripts/build.sh`, `GAME=acr scripts/build.sh`; `OPENXR_SDK=<OpenXR-SDK source> scripts/build_host.sh` builds the host. Details are in `NOTES.md`, history in `CHANGELOG.txt`.

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | VR framework: XrBridge OpenXR host, vrkit VR panel, proxy loader |
| **HenryPDT** | AC-Definitive: game structures, camera and player data, Brotherhood intro skip |
| **Paul44** | AC II Cheat Engine table: player and camera pointer chains |
| **RototRobot** | Tomb Raider: Legend VR: head pose on the engine camera, culling research |
| **junglejuz** | Batman Arkham VR mods: first-person camera placement and lean clamp idea |
| **praydog / UEVR** | The synchronized-sequential AER idea behind same-tick stereo |
| **ACR-3D-6DOF** | Confirmed the camera field of view in Revelations |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Sean Barrett** | stb_image_write (MIT / public domain) |
| **Khronos Group** | OpenXR (Apache 2.0) |

<sub>Assassin's Creed is a trademark of Ubisoft Entertainment. These are unofficial fan mods with no game files included. You need your own copy of each game.</sub>
