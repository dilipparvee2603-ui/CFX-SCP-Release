# CFX SCP — ScenePack Creator 🎬⚡

[![Release](https://img.shields.io/github/v/release/dilipparvee2603-ui/CFX-SCP-Release?color=ef4444&label=Latest%20Release)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest)
[![Platform - Windows](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-blue.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest)
[![Platform - Android](https://img.shields.io/badge/Platform-Android%207.0%2B-green.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest)
[![Hardware Acceleration](https://img.shields.io/badge/GPU%20Acceleration-NVIDIA%20NVDEC%20%7C%20DirectML-76B900.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)
[![License](https://img.shields.io/badge/License-Proprietary-orange.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)

> **Effortless scenepack creation — without the clutter of traditional video editors.**  
> Cut full movies, find character scenes with AI, and export clean clips in minutes on **Windows** and **Android**.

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

---

## 📥 Download Packages

Download the latest version for your platform:

| Platform | Download Package | Format | Compatibility | Direct Link |
| :--- | :--- | :--- | :--- | :--- |
| **🪟 Windows Desktop** | `Cfx_SCP_Workstation_Setup.exe` | Inno Setup (64-bit) | Windows 10 & 11 | [Download Windows Setup](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest) |
| **📱 Android Mobile** | `Cfx_SCP_Android.apk` | Standalone APK | Android 7.0+ (ARM64 / v7a) | [Download Android APK](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest) |

---

## 💻 Windows Workstation Features

### 1. ⚡ Fast GPU Scene Boundary Radar
Drop in any video file (1080p, 4K, H.264, HEVC). The built-in GPU engine scans the entire movie and finds every cut point automatically.
- Offloads decoding to your **NVIDIA / Intel / AMD GPU** for fast scanning.
- Pre-caches thumbnails so you never wait for frames to load.
- **Distraction-free**: Radar overlay auto-collapses as soon as detection finishes.

![GPU Scene Detection](assets/screenshots/02_gpu_boundary_radar_v2.png)

---

### 2. 🎞️ Clean, Fast Timeline Studio
- **Fluid 60 FPS playback**: Smooth scrubbing and continuous playback across scene cuts without stutter.
- **Studio Transport Bar**: Monospace `Cascadia Code` timecode telemetry with `IN` and `OUT` chips.
- **Translucent Card Architecture**: High-contrast Obsidian & Crimson dark theme designed to reduce eye strain.

---

### 3. 👥 AI Character Detection & Selection
- **Smart Face Clustering**: AI scans detected scenes and automatically groups recurring faces using DirectML ArcFace GPU embeddings.
- **One-Click Lead Selection**: Instant presets for **Single Lead (Hero)**, **Top Duo**, **Top 3**, **Top 4**, or custom roster selection.
- **Mute Audio Option**: Toggle audio off with a single click to produce pristine muted scenepacks for editors.

<div align="center">
  <img src="assets/screenshots/03_face_picker_import_v2.png" alt="AI Face Picker & Custom Lead Selection" width="49%" />
  <img src="assets/screenshots/04_character_categories_v2.png" alt="Character Categories Matrix & Audio Settings" width="49%" />
</div>

---

### 4. 📦 1-Click Parallel GPU Exporter
- **Export by Character**: Export only scenes containing your selected character.
- **Individual Clips or Supercut**: Save scenes as separate trimmed MP4 clips or join them seamlessly into one continuous supercut.
- **Hardware-Accelerated NVENC**: Multi-process worker pool encodes thousands of clips in parallel with frame-exact accuracy.

![Parallel Batch Exporter](assets/screenshots/05_batch_export_v2.png)

---

### 5. 🔄 Automated Silent In-App Updates
Stay up to date without manually checking GitHub or reinstalling. Background update checks with cryptographic SHA-256 verification.

---

## 📱 Android Mobile Workstation Features

CFX SCP for Android brings high-speed scene cutting to your mobile device:

* **⚡ Mobile Hardware Acceleration**: Native ARM64 `ffmpeg_kit_flutter_new` engine splits scenes without re-encoding or quality loss.
* **📂 Direct Gallery Integration**: Exported clips save automatically to your phone's Camera Roll / Gallery (`/Movies/SceneCuts/`).
* **🔄 Seamless Mobile Auto-Updates**: In-app self-updater checks [CFX-SCP-Release](https://github.com/dilipparvee2603-ui/CFX-SCP-Release) and updates your APK with one tap.
* **💾 Auto-Save Sessions**: Pause and resume your scene cutting sessions anytime without losing progress.
* **🛡️ 100% Offline & Private**: Zero cloud uploads required; your media stays on your device.

---

## ⚙️ System Requirements

### Windows
| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Processor** | Intel Core i5 / AMD Ryzen 5 | Intel Core i7 / AMD Ryzen 7 |
| **RAM** | 8 GB | 16 GB or more |
| **Graphics (GPU)** | DirectX 12 compatible GPU | NVIDIA GeForce GTX / RTX (4GB+ VRAM) |
| **Storage** | 2 GB free disk space | SSD for fast 4K video scrubbing |

### Android
| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Android 7.0 (Nougat, API 24) | Android 11+ (API 30+) |
| **Architecture** | ARM64-v8a / armeabi-v7a | ARM64-v8a (64-bit) |
| **RAM** | 4 GB | 6 GB or more |
| **Storage** | 500 MB free space | Fast UFS storage for 4K video export |

---

## 📄 License & Community

Copyright &copy; 2026 **CFX Studios**. All rights reserved.  
Built for scenepack makers, fan editors, and video creators.
