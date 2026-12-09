<div align="center">

# 🎬 CFX SCP ⚡
### The Ultimate ScenePack Creator — Windows Workstation & Android Mobile

[![Release](https://img.shields.io/github/v/release/dilipparvee2603-ui/CFX-SCP-Release?color=e50914&label=Latest%20Release&style=flat-square)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20Android%207.0%2B-blue?style=flat-square)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)
[![Hardware Acceleration](https://img.shields.io/badge/Hardware%20Acceleration-NVIDIA%20NVDEC%20%7C%20DirectML%20%7C%20ARM64-76B900?style=flat-square)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)
[![License](https://img.shields.io/badge/Status-Official%20Production-orange?style=flat-square)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)

<br/>

<!-- ================= TOP DESIGNED DOWNLOAD BUTTONS ================= -->
<p align="center">
  <a href="https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/download/v2.2.8/Cfx_SCP_Workstation_Setup.exe">
    <img src="https://img.shields.io/badge/DOWNLOAD%20FOR%20WINDOWS-v2.2.8%20Installer%20(.exe)-0078D6?style=for-the-badge&logo=windows&logoColor=white&labelColor=161b22" height="48" alt="Download CFX SCP for Windows" />
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/download/v2.2.7/Cfx_SCP_Android.apk">
    <img src="https://img.shields.io/badge/DOWNLOAD%20FOR%20ANDROID-v2.2.7%20Release%20(.apk)-238636?style=for-the-badge&logo=android&logoColor=white&labelColor=161b22" height="48" alt="Download CFX SCP for Android" />
  </a>
</p>
<!-- ================================================================= -->

<br/>

> **Effortless scenepack creation — without the clutter of Premiere Pro.**  
> Cut full movies, find character scenes with AI, and export clean clips in minutes on desktop and mobile.

</div>

---

![CFX SCP Workstation Timeline](assets/screenshots/01_timeline_hero_v4.png)

---

## 📥 Downloads & Installation

Get the latest official builds directly with 1-click:

<table align="center" width="100%">
  <tr>
    <td align="center" width="50%" valign="top">
      <h3>🪟 Windows Desktop</h3>
      <p><b>CFX SCP Workstation v2.2.8</b><br/>Windows 10 / 11 (64-bit)</p>
      <a href="https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/download/v2.2.8/Cfx_SCP_Workstation_Setup.exe">
        <img src="https://img.shields.io/badge/Download-Installer%20(.exe)-0078D6?style=for-the-badge&logo=windows&logoColor=white" height="40" alt="Download Windows Installer" />
      </a>
      <br/><br/>
      <sub>📦 Size: <b>821.53 MB</b> &bull; SHA-256 Verified</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <h3>📱 Android Mobile</h3>
      <p><b>CFX SCP Mobile v2.2.7 (Build 210)</b><br/>Android 7.0+ (ARM64 / ARMv7)</p>
      <a href="https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/download/v2.2.7/Cfx_SCP_Android.apk">
        <img src="https://img.shields.io/badge/Download-Release%20APK%20(.apk)-238636?style=for-the-badge&logo=android&logoColor=white" height="40" alt="Download Android APK" />
      </a>
      <br/><br/>
      <sub>📦 Size: <b>272.97 MB</b> &bull; In-App Auto-Updater</sub>
    </td>
  </tr>
</table>

---

## 🎯 Why CFX SCP?

Making scenepacks in traditional editing software like **Premiere Pro**, **DaVinci Resolve**, or **After Effects** is frustrating:
- ❌ **Hours of manual cutting**: Slicing every shot with the razor tool across a 2-hour movie takes forever.
- ❌ **Cluttered, overwhelming interface**: Dozens of panels, complex tracks, audio mixers, and settings you don't need just to cut scenes.
- ❌ **Manual character hunting**: Scrubbing back and forth to find scenes of a specific character or actor.
- ❌ **Tedious exports**: Manually setting in/out points for every single scene to export individual clips.

**CFX SCP is purpose-built for one job**: turning full movies and episodes into clean, organized scenepacks effortlessly.

```
Drop Movie / Episode ➔ Auto-Cut Scenes (GPU) ➔ Pick Your Characters ➔ Export Clean Clips
```

![Studio Launchpad](assets/screenshots/00_studio_launchpad_v3.png)

---

## 🚀 Key Features

### 1. ⚡ Fast GPU Scene Boundary Radar (No Manual Slicing)
Drop in any video file (1080p, 4K, H.264, HEVC). The built-in GPU engine scans the entire movie and finds every cut point automatically.
- Offloads decoding to your **NVIDIA / Intel / AMD GPU** for high-speed scanning.
- Pre-caches thumbnails so you never wait for frames to load.
- **Distraction-Free**: As soon as detection finishes, the radar cleanly auto-collapses so your workspace stays focused on your cuts.

![GPU Scene Detection](assets/screenshots/02_gpu_boundary_radar_v3.png)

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
  <img src="assets/screenshots/03_face_picker_import_v3.png" alt="AI Face Picker & Custom Lead Selection" width="49%" />
  <img src="assets/screenshots/04_character_categories_v3.png" alt="Character Categories Matrix & Audio Settings" width="49%" />
</div>

---

### 4. 📦 1-Click Clean Export
Export ready-to-edit scenepacks tailored to your workflow:
- **Export by Character**: Export only the scenes where your selected character appears.
- **Individual Clips or Supercut**: Save scenes as separate trimmed MP4 clips or join them into one continuous file.
- **Hardware-Accelerated NVENC**: Multi-process worker pool encodes thousands of clips in parallel with frame-exact accuracy.

![Parallel Batch Exporter](assets/screenshots/05_batch_export_v3.png)

---

### 5. 📱 CFX SCP on Android (Portable Mobile Slicing)
Cut scenepacks anywhere directly on your Android phone or tablet:
- **Mobile Hardware Acceleration**: Native ARM64 keyframe analysis and slicing (`Sensitive` / `Balanced` / `Action` presets).
- **Lossless Embedded FFmpeg**: Embedded `ffmpeg_kit_flutter_new` slices clips in **Lossless True (RAW)**, **Elite (CRF 16)**, or **Balanced (CRF 23)** with 1-tap **Mute Audio**.
- **Direct Gallery & Desktop Sync**: Save exported clips straight to Photos/Gallery (`/DCIM/` & `/Movies/SceneCuts/`), Files, Google Drive, or **Desktop Wi-Fi Sync**.
- **In-App Auto-Updates**: Automatically checks for new versions with 1-click update installation.

<p align="center">
  <img src="assets/screenshots/android_01_home.png" alt="CFX SCP Android Home" width="18%" />
  <img src="assets/screenshots/android_02_scene_finder.png" alt="Scene Finder Presets" width="18%" />
  <img src="assets/screenshots/android_03_scanning.png" alt="Finding Scenes Progress" width="18%" />
  <img src="assets/screenshots/android_04_detected_clips.png" alt="Detected Clips & CRF Export" width="18%" />
  <img src="assets/screenshots/android_05_export_ready.png" alt="Export Ready Save Options" width="18%" />
</p>

---

### 6. 🔄 Automated In-App Updates (Windows & Android)
Stay up to date without manually checking GitHub or reinstalling:
- **Windows**: Built-in background checks verify releases via `latest.json` with cryptographic SHA-256 verification.
- **Android**: Background checks verify `latest-android.json` and download/install APK updates with live progress indicators.

---

## 🛠️ Installation Guides

### 🪟 Windows Setup
1. Download **`Cfx_SCP_Workstation_Setup.exe`** from the [Latest Release](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest).
2. Run the installer wizard and launch **CFX SCP Workstation**.

### 📱 Android Setup
1. Download **`Cfx_SCP_Android.apk`** on your Android device from the [Latest Release](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest).
2. Tap the downloaded file to install (*enable "Install unknown apps" in Android settings if prompted*).
3. Open **CFX SCP** and start cutting clips!

---

## 💻 System Requirements

| Platform | Minimum Specs | Recommended Specs |
| :--- | :--- | :--- |
| **Windows Desktop** | Windows 10 (64-bit), 8 GB RAM, DirectX 12 GPU | Windows 11 (64-bit), 16 GB RAM, NVIDIA GTX/RTX GPU |
| **Android Mobile** | Android 7.0 (Nougat), 3 GB RAM, ARM64 | Android 11+ (API 30+), 6 GB RAM, Snapdragon / Dimensity |

---

## 🛡️ Integrity & Checksums (Latest Releases)

| Asset File | Version | Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| `Cfx_SCP_Workstation_Setup.exe` | v2.2.8 (Windows) | 821.53 MB | `97D24ED03B1A1B784C8989FE5B9849AF659FF01806A616142263B8BEDE42A893` |
| `Cfx_SCP_Android.apk` | v2.2.7 (Android) | 272.97 MB | `25E3101C31A04188E2D62543E67552BF17C1FFAA934C64C575CF544F017F6E1E` |

---

## 📄 License & Community

Copyright &copy; 2026 **CFX Studios**. All rights reserved.  
Built for scenepack makers, fan editors, and video creators.
