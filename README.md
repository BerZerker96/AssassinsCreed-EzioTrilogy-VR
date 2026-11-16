<img width="2376" height="1008" alt="Gemini_Generated_Image_2t4sej2t4sej2t4s" src="https://github.com/user-attachments/assets/c19ba122-7b63-4257-ada5-a21e1fc1920e" />


<div align="center">

# 🦅 Assassin's Creed Ezio Trilogy VR Mods

**Native VR mods for Assassin's Creed II, Brotherhood and Revelations (PC, DirectX 9)**

Stereo 3D · 6DoF head tracking · built-in first person · in-headset settings panel · any OpenXR headset

![version](https://img.shields.io/badge/version-0.8.8-c0392b) ![games](https://img.shields.io/badge/games-AC%20II%20%7C%20Brotherhood%20%7C%20Revelations-222) ![api](https://img.shields.io/badge/DirectX-9-555) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Pimax%20%7C%20VDXR%20%7C%20Oculus-555)

</div>

---

## 🎮 The games

| Folder | Game | Exe | Mod files |
|---|---|---|---|
| 📁 `Assassins Creed II` | Assassin's Creed II | `AssassinsCreedIIGame.exe` | `xinput1_3.dll`, `XrBridgeHost.exe`, `ac2vr_config.txt` |
| 📁 `Assassins Creed Brotherhood` | Assassin's Creed Brotherhood | `ACBSP.exe` | `xinput1_3.dll`, `XrBridgeHost.exe`, `acbvr_config.txt` |
| 📁 `Assassins Creed Revelations` | Assassin's Creed Revelations | `ACRSP.exe` | `xinput1_3.dll`, `XrBridgeHost.exe`, `acrvr_config.txt` |

Each game folder has `mod/` (the files to install) and `source/` (that game's full source). The three games run on the same engine, so the mods share one code base. Each mod finds its game's code by signature.

---

## ✨ Features

- 🥽 **Stereo 3D with head tracking.** The game renders the left and right eye in turn. Your head pose drives the game's own camera, so the game draws and culls for where you really look: **no pop-in**.
- 🔭 **Full headset field of view.** The engine's field of view is widened to your headset's at the point where the game builds its culling frustum.
- 🌗 **Shadows for the whole headset view** (Brotherhood, Revelations). The shadow cascades are fitted to the wide VR view, so shadows no longer pop in and out at the edges or as you turn your head.
- 👀 **Two stereo methods** (VR panel > View > Stereo method, live): **Alternate eye (AER)** renders the eyes in turn, and **Same-tick AER** gives both eyes of a pair the same game camera, so both eyes see the camera at the same moment, with no doubling when you turn or the camera moves. The world keeps moving smoothly at the full frame rate.
- 🎬 **No depth of field.** The cutscene / focus blur is switched off in all three games. In VR it blurred whatever you looked at, so the picture now stays sharp.
- 🖥️ **Headset resolution and a real 1:1 picture.** The game renders at your headset's per-eye resolution, and the black bars are removed.
- 🌫️ **Soft, seamless edge fill.** Where the headset sees wider than the game's picture, the picture's edge is stretched outward, softened and at the same brightness, with no hard lines and no visible border.
- 🎬 **Cutscenes fill the view.** Cutscenes switch camera objects shot by shot; the mod now follows a camera cut within two frames, so each shot is widened to the headset at once. Very narrow (telephoto) shots are widened up to ×24, and **auto zoom** glides the picture larger when a shot stays narrower than the headset, so edge fill does not show in cutscenes. Momentary spikes at camera cuts are ignored.
- 🧍 **Built-in first person** (End). It has its own eye height (default 1.70 m), forward distance (0.25 m) and X / Y / Z offsets, and needs no other mod.
- 🎥 **Separate camera offsets.** The third-person offsets move only the third-person camera, and the first-person offsets move only first person. They never add up.
- 🧭 **Decoupled pitch.** The game camera stays level and you look up and down with your head only, as in UEVR. **Positional tracking** and **world scale** are also adjustable.
- 🎯 **Recentre with Space** (or F9, or the panel).
- 🧭 **HUD you can place.** It stays centred in 5:4 and 1:1 pictures, and its size and X / Y position are adjustable live from the panel.
- ⚙️ **Engine upgrades**, found by code signature:

  | Upgrade | AC II | Brotherhood | Revelations |
  |---|:---:|:---:|:---:|
  | Maximum draw distance and detail | ✅ | ✅ | ✅ |
  | Wide-view shadow cascades | – (not needed) | ✅ | ✅ |
  | 4096 shadow maps | ✅ | ✅ | game's own |
  | No 60 fps cap | ✅ (removed) | ✅ (none) | ✅ (none) |
  | Live frame limiter (headset refresh by default) | ✅ | ✅ | ✅ |
  | Intro videos skipped | ✅ | ✅ | ✅ |
  | Depth of field off | ✅ | ✅ | ✅ |

- 📺 **Menus, loading screens and videos** go on a flat virtual screen.
- 📸 **Screenshots** of the 1:1 VR view, saved as PNG next to the game (Delete).
- 🪟 **Windowed mode** for games that only run fullscreen. They keep running when another window has focus.
- 📊 **Clear logs.** Every 10 seconds the log shows fps, what limits it (the frame cap or the GPU), the engine field of view, the shadow cascades, first person and same-tick status.
- ⏱️ **Speed-hack safe.** The mod keeps its own real-time clock, so a speed hack at any speed changes only the game, never the VR timing.
- 🎛️ **Comes fully configured.** Each game ships with a tuned config: 5:4, decoupled pitch, HUD centred, frame limit at headset refresh, soft edge fill, depth of field off. The camera offsets start at 0, first person at 1.70 m eye height and 0.25 m forward; adjust them in the panel to taste.

---

## 📋 Requirements

- Assassin's Creed II, Brotherhood and / or Revelations for PC, **any store version** (Ubisoft Connect, Steam, GOG, retail). Every engine hook is found by code signature, so nothing is tied to one exe.
- Windows 10 / 11 and a PC VR headset with an OpenXR runtime (SteamVR, Pimax, Virtual Desktop, Oculus, WMR)
- An Xbox / XInput gamepad is recommended

---

## 📦 Install

1. Open the folder for your game and copy everything in its `mod/` folder next to the game's exe (see the table above).
2. Start your VR runtime, then start the game. VR starts by itself.
3. The mod writes a log next to the game (`ac2vr.log`, `acbvr.log` or `acrvr.log`). Send it with any report.

> 💡 Delete the config file and the mod writes the tuned defaults again. To uninstall, delete the three files.

> ⚠️ **Other mods:** Brotherhood *Modern Fixes* limits gameplay to 60 fps by default. Set `Game=0` under `[FrameRate]` in `ModernFixes.ini`, or the VR mod can never go above 60.

---

## 🎮 Controls

| Key | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | Open / close the VR panel |
| `End` | panel | First person on / off |
| `Delete` | – | Screenshot of the VR view (PNG) |
| `Space` / `F9` | panel | Recentre the view (`recenter_key`; Space also reaches the game, so recentre while standing still) |
| `F8` | panel | Cycle stereo / head-tracked mono / flat screen |
| `F10` | – | Save diagnostic images (bug reports) |

---

## 🧰 VR panel

An Animus-style panel: semi-transparent black and grey with red accents, slanted numbered tabs and wide-spaced Animus-like lettering (Windows' Bahnschrift font). To use a font of your own, put it next to the game exe as `menu_font.ttf`.

Open it with **Insert** or **hold L3 + R3**. Move with the **D-pad / arrow keys** and change values with **Left / Right**. **A / Enter** toggles or runs an entry, **Y / Delete** undoes, **LB / RB / Page Up / Down** switches pages, and **B / Backspace** closes the panel. Settings are saved automatically. Entries marked *restart* apply at the next start.

| Page | What's there |
|---|---|
| 🔭 **View** | VR mode, **stereo method (AER / Same-tick AER)**, world scale, positional tracking, head tracking mode (game camera / shaders), edge fill, **soft edge fill**, **auto zoom**, picture shape, recentre |
| 🎥 **Camera** | Decoupled pitch, third-person camera offsets, **first person** toggle, eye height, first-person X / Y / Z offsets (separate from the third-person ones), resets |
| 🧭 **HUD** | Fit to view, scale, **centre for 5:4 / 1:1**, **size**, **position X / Y** (all live), reset |
| 🖥️ **Display** | Resolution source (headset / game), render scale, aspect ratio, screenshot mode |
| ⚙️ **Engine** | **Frame limit** (off / headset refresh / ×2 / 30–144 fps, live), engine field of view, letterbox removal, draw distance, 4096 shadows, **shadows for the whole view**, **depth of field off**, intro skip |
| 🪟 **Screen** | Flat screen distance and width, panel size and opacity |

---

## 🛠️ Useful settings

| Key | Default | Meaning |
|---|---|---|
| `camera_mode` | `engine` | Head pose on the game camera (no culling). `shader` is the old mode |
| `engine_fov` / `engine_fov_max` | `auto` / `24` | Engine view widened to the headset (`off`, or a factor like `2.0`), up to this factor (narrow 8–15° cutscene shots need about ×10–20) |
| `shadow_fit_wide` / `shadow_fit_margin` | `true` / `1.10` | Shadow cascades cover the whole headset view, with 10 % extra for head movement (Brotherhood, Revelations) *restart* |
| `disable_depth_of_field` | `true` | Cutscene / focus blur off (the sharp picture is passed through) *restart* |
| `camera_offset_x/y/z` | `0` | Third-person camera offsets in metres (live; not used in first person) |
| `edge_fill` / `edge_fill_soft` | `true` / `true` | Fill the headset view around the picture by stretching its edge outward; soft = blurred and seamless (false = sharp) |
| `auto_zoom` | `true` | Enlarges the picture when it stays narrower than the headset (narrow cutscene shots), so no edge fill shows. It eases in over about 0.15 s and out over 0.6 s, and ignores 1–2 frame spikes. Gameplay stays 1:1 |
| `recenter_key` | `space` | Recentre key (`f9` always works too; `none` turns the extra key off) |
| `render_aspect` | `5:4` | Picture shape (`1:1`, `4:3`, `16:9` ...) *restart* |
| `render_resolution` / `render_scale` | `headset` / `1.0` | Render size *restart* |
| `hud_aspect_fix` | `true` | Keeps the HUD centred in 5:4 / 1:1 pictures (the games lay it out for 16:9) |
| `hud_size`, `hud_offset_x`, `hud_offset_y` | `1.0`, `0` (AC II) / `0.27` (ACB, ACR), `0` | HUD fine-tuning on top (live) |
| `first_person_eye_height` | `1.70` | First-person eye height in metres |
| `first_person_forward` | `0.25` | How far in front of Ezio's eyes the first-person view starts, in metres |
| `first_person_offset_x/y/z` | `0` | First-person camera offsets in metres (live; first person only) |
| `stereo_method` | `aer` | `aer` = eyes in turn; `same_tick` = both eyes of a pair share the game camera (live) |
| `same_tick_clock` | `false` | Same tick also holds the game's clock for the second eye (can make motion uneven) |
| `frame_limit` | `headset` | Live frame cap: `off`, `headset`, `headset_x2`, or a number in fps. The log line `frame limit:` shows the refresh rate the headset reports, and whether the cap or the GPU sets your fps. In stereo each eye gets every second frame: `headset_x2` gives each eye the full rate if your PC can keep up. These games were built for 60 fps: if jumps, climbing or a timed mission act up, use `60` |
| `fps_limit` | `0` | AC II's own 60 fps cap: `0` = removed |
| `fov_scale` | `1.0` | Extra shader-only wide view. Keep at 1.0 |

---

## ❓ Stereo methods and frame rate in each eye

The games draw one picture per frame, so both methods render the eyes in turn. Each eye gets half the game's frame rate: at 72 fps, each eye updates 36 times a second. Your head rotation is still corrected for both eyes at the full headset rate.

| Method | What each eye shows | Best for |
|---|---|---|
| **Alternate eye (AER)** (`stereo_method = aer`) | Each eye is one game frame newer than the other | The default. The game world updates at the full frame rate |
| **Same-tick AER** (`stereo_method = same_tick`) | Both eyes see the game camera at the same moment: the second eye reuses the first eye's camera (your head pose still applies to each eye) | Turning, riding, camera pans and cutscenes: no doubled edges between the eyes. Characters can still be a frame apart. The camera then moves in steps of one eye pair; if that feels steppy, Headset ×2 makes the pairs twice as fast |

- **More fps per eye:** set Engine > Frame limit to **Headset ×2** (`frame_limit = headset_x2`). Each eye then gets the full headset rate, if your PC can render twice that fps. Lower `render_scale` (for example `0.8`) to get there. This works with both methods: Same-tick + Headset ×2 is the closest to real stereo, with both eyes at the full rate showing the same moment.
- **Clock hold (optional):** `same_tick_clock = true` also stops the game's clock for the second eye. It is off by default: in these games a held clock makes the world move in uneven steps, which can strain the eyes.
- **Why not draw both eyes in one frame?** These DirectX 9 games can only draw each frame once. Drawing both eyes would mean duplicating every draw call and every screen-sized render target, as NVIDIA 3D Vision's automatic mode did. These games then needed per-shader fixes for fog, lighting and post effects. It would cost the same GPU time as Headset ×2.

---

## 🏗️ Building

Each game folder's `source/` holds the full source. Build with MinGW-w64 (32-bit): `scripts/build.sh` builds AC II, `GAME=acb scripts/build.sh` builds Brotherhood, and `GAME=acr scripts/build.sh` builds Revelations. The technical notes and reverse-engineering details are in `NOTES.md`, and the history is in `CHANGELOG.txt`.

---

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | Dragon Age II VR framework these mods are built on: XrBridge OpenXR host, vrkit VR panel, proxy loader |
| **Sergeanur** | EaglePatchAC2: draw distance, shadow and intro patches, re-found here by signature for all three games (MIT) |
| **HenryPDT** | AC-Definitive: AC II / Brotherhood structures, camera and player data, FPS unlock site, Brotherhood intro skip pattern |
| **Paul44** | AC II Cheat Engine table: player and camera pointer chains |
| **RototRobot** | Tomb Raider: Legend VR: head pose on the engine camera, culling research |
| **junglejuz** | Batman Arkham VR mods: first-person camera placement and lean clamp idea |
| **MonsterDeadWood** | Assassin's Creed (AC1) VR mod: the first-person method |
| **praydog / UEVR** | The synchronized-sequential idea behind Same-tick AER (the game advances once per eye pair) |
| **ACR-3D-6DOF** | Confirmed the camera field of view at +0x40 in Revelations |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Sean Barrett** | stb_image_write (MIT / public domain) |
| **Khronos Group** | OpenXR (Apache 2.0) |

<sub>Assassin's Creed is a trademark of Ubisoft Entertainment. These are unofficial fan mods with no game files included. You need your own copy of each game.</sub>
