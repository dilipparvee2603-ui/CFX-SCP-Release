# CFX SCP Workstation 🎬⚡

[![Release](https://img.shields.io/github/v/release/dilipparvee2603-ui/CFX-SCP-Release?color=ef4444&label=Latest%20Release)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-blue.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)
[![Hardware Acceleration](https://img.shields.io/badge/GPU%20Acceleration-NVIDIA%20NVDEC%20%7C%20DirectML-76B900.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)
[![License](https://img.shields.io/badge/License-Proprietary-orange.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)

> **Effortless scenepack creation — without the clutter of Premiere Pro.**  
> Cut full movies, find character scenes with AI, and export clean clips in minutes.

---

![CFX SCP Workstation Timeline](assets/screenshots/01_timeline_hero_v2.png)

---

## 🎯 Why CFX SCP?

Making scenepacks in traditional editing software like **Premiere Pro**, **DaVinci Resolve**, or **After Effects** is frustrating:
- ❌ **Hours of manual cutting**: Slicing every shot with the razor tool across a 2-hour movie takes forever.
- ❌ **Cluttered, overwhelming interface**: Dozens of panels, complex tracks, audio mixers, and settings you don't need just to cut scenes.
- ❌ **Manual character hunting**: Scrubbing back and forth to find scenes of a specific character or actor.
- ❌ **Tedious exports**: Manually setting in/out points for every single scene to export individual clips.

**CFX SCP is built for one job**: turning full movies and episodes into clean, organized scenepacks effortlessly.

```
Drop Movie / Episode ➔ Auto-Cut Scenes (GPU) ➔ Pick Your Characters ➔ Export Clean Clips
```

![Studio Launchpad](assets/screenshots/00_studio_launchpad_v2.png)

---

## 🚀 How It Works

### 1. ⚡ Fast GPU Scene Detection (No Manual Slicing)
Drop in any video file (1080p, 4K, H.264, HEVC). The built-in GPU engine scans the entire movie and finds every cut point automatically.
- Offloads decoding to your **NVIDIA / Intel / AMD GPU** for fast scanning.
- Pre-caches thumbnails so you never wait for frames to load.
- **Distraction-free**: As soon as detection finishes, the detection radar hides itself automatically so your workspace stays clean and focused on your timeline.

![GPU Scene Detection](assets/screenshots/02_gpu_boundary_radar_v2.png)

---

### 2. 🎞️ Clean, Fast Timeline Studio
No multi-track mess or nested timelines. Just a clean, responsive single timeline built specifically for reviewing cuts.
- **Smooth 60 FPS playback**: Fluid scrubbing and continuous playback across scene cuts without stutter.
- **Continuous Playback**: Stream seamlessly across scene cuts with dedicated transport repeat toggle (`Ctrl+Shift+Space`).
- **Visual Category Overlays**: Color-coded character badges (`1 HERO`, `2 HEROINE`, etc.) directly on the filmstrip.
- **Translucent Card Architecture**: Refined, low-opacity card section borders designed to reduce eye strain during long editorial sessions.
- **Keyboard-first shortcuts**: Use `↑` / `↓` to jump between cuts, `Space` to play/pause, and `F` for full-screen preview.

---

### 3. 👥 AI Character Detection & Selection
Stop manually hunting through 2 hours of footage to find scenes of your favorite character.
- **Smart Face Clustering**: AI scans detected scenes and automatically groups recurring faces using GPU-accelerated DirectML ArcFace embeddings.
- **Custom Character Selection**: Choose to import your **Single Lead (Hero)**, **Top Duo**, **Top 3**, **Top 4**, or select custom characters with one click.
- **De-cluttered Category Matrix**: Clean middle column with frame-exact timecodes and thumbnails, without redundant buttons.
- **Mute Audio Option**: Toggle audio off with a single click to produce pristine muted scenepacks for edits.

<div align="center">
  <img src="assets/screenshots/03_face_picker_import_v2.png" alt="AI Face Picker & Custom Lead Selection" width="49%" />
  <img src="assets/screenshots/04_character_categories_v2.png" alt="Character Categories Matrix & Audio Settings" width="49%" />
</div>

---

### 4. 📦 1-Click Clean Export
Export ready-to-edit scenepacks tailored to your workflow:
- **Export by Character**: Export only the scenes where your selected character appears.
- **Individual Clips or Supercut**: Save scenes as separate trimmed MP4 clips or join them into one continuous file.
- **Hardware-Accelerated NVENC**: Multi-process worker pool encodes thousands of clips in parallel with frame-exact accuracy.

![Parallel Batch Exporter](assets/screenshots/05_batch_export_v2.png)

---

### 5. ⚙️ Hardware & Performance Settings
Customize performance to match your PC. Configure GPU encoders (NVENC, AMF, CPU), playback behavior, memory cache limits, and run built-in system diagnostics from the unified Settings center.

![Hardware & Playback Settings](assets/screenshots/06_hardware_settings_v2.png)

---

### 6. 🔄 One-Click In-App Updates
Stay up to date without manually checking GitHub or reinstalling. Click **`🔄 Updates`** in the top bar to check for new releases and update automatically.

---

## 📥 Download & Installation

1. Go to the [**Latest Release**](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest).
2. Download **`Cfx_SCP_Workstation_Setup.exe`**.
3. Run the installer and launch **CFX SCP Workstation**.

---

## 💻 System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Processor** | Intel Core i5 / AMD Ryzen 5 | Intel Core i7 / AMD Ryzen 7 |
| **RAM** | 8 GB | 16 GB or more |
| **Graphics (GPU)** | DirectX 12 compatible GPU | NVIDIA GeForce GTX / RTX (4GB+ VRAM) |
| **Storage** | 2 GB free disk space | SSD for fast 4K video scrubbing |

---

## 📄 License

Copyright &copy; 2026 **CFX Studios**. All rights reserved.  
Built for scenepack makers, fan editors, and video creators.
