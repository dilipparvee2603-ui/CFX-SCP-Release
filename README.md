# CFX SCP Workstation 2.0 🎬⚡

[![Release](https://img.shields.io/github/v/release/dilipparvee2603-ui/CFX-SCP-Release?color=ef4444&label=Latest%20Release)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-blue.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)
[![Hardware Acceleration](https://img.shields.io/badge/GPU%20Acceleration-NVIDIA%20NVDEC%20%7C%20DirectML-76B900.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)
[![License](https://img.shields.io/badge/License-Proprietary-orange.svg)](https://github.com/dilipparvee2603-ui/CFX-SCP-Release)

> **Official Distribution Repository** for **CFX SCP Workstation** &mdash; the high-performance, AI-powered scenepack, boundary detection, and character video editing workstation engineered by CFX Studios.

---

![CFX SCP Workstation Timeline Studio](assets/screenshots/01_timeline_hero.png)

---

## 🌟 Overview

**CFX SCP Workstation** is a standalone creative workstation purpose-built for video editors, scenepack creators, and post-production studios. It replaces tedious manual video cutting and face tagging with a unified hardware-accelerated pipeline:

$$\mathbf{\text{Media Ingest \& GPU Radar}} \longrightarrow \mathbf{\text{Timeline Studio}} \longrightarrow \mathbf{\text{AI Character Categories}} \longrightarrow \mathbf{\text{Batch Export}}$$

---

## 🚀 Key Features

### 1. ⚡ GPU-Accelerated Boundary Detection (6.0x+ Speed)
- Hardware-accelerated **NVIDIA NVDEC** and **D3D11VA** video decode pipeline offloads 100% of 4K H.264/HEVC decoding from CPU to GPU.
- Scans full-length feature films at **6.0x+ real-time speed** (145+ FPS on NVIDIA GPUs).
- Pre-warms proxy thumbnail LRU caches on the fly.
- Linear progressive workflow: the ingest radar auto-vanishes upon completion, keeping the editor clean and focused.

![GPU Boundary Detection Radar](assets/screenshots/02_gpu_boundary_radar.png)

---

### 2. 🎞️ High-Performance Timeline Studio
- **60 FPS Timeline Canvas**: Ultra-smooth rendering, timecode ruler, and precision playhead navigation.
- **Continuous Playback Engine**: Stream uninterrupted across cut boundaries with zero playback pauses.
- **Keyboard-First Workflow**: Seamless stepping with `↑` / `↓` keys, full-screen preview with `F`, ripple trimming, and quick clip tagging (`Q`).

---

### 3. 👥 AI Character Detection & Custom Import
- **ArcFace 512-dim Embeddings on GPU**: Powered by **DirectML** on NVIDIA GPUs, instantly clustering actor faces across lighting, makeup, and angle variations.
- **Custom Import Selection**: Choose whether to import your **Single Lead (Hero)**, **Top Duo**, **Top 3**, **Top 4**, or any custom combination of detected characters with one click.
- **Character Categories Matrix**: Instantly associates recurring cuts to character roles (Hero, Heroine, Villain, Love Scenes, Fight Scenes, etc.) in milliseconds via pure matrix dot-products.

<div align="center">
  <img src="assets/screenshots/03_face_picker_import.png" alt="AI Face Picker & Custom Import Selection" width="49%" />
  <img src="assets/screenshots/04_character_categories.png" alt="Character Categories Matrix" width="49%" />
</div>

---

### 4. 📦 Multi-Process Batch & Character Exporter
- Export all cuts, selected timeline clips, or **export by specific character/category**.
- Save as individual trimmed MP4s or join into one continuous character supercut.
- Hardware-accelerated rendering using **NVIDIA NVENC** (HEVC / H.264) and Apple ProRes.

![Category & Character Exporter](assets/screenshots/05_category_export_modal.png)

---

### 5. ⚙️ Hardware Acceleration & Engine Preferences
- Fine-grained control over GPU decoders, hardware encoders, face detection batch sizes, and thread pools.
- Built-in hardware detection automatically configures optimal performance profiles for your NVIDIA / AMD / Intel GPU.

![Hardware Acceleration Preferences](assets/screenshots/06_hardware_settings.png)

---

### 6. 🔄 Silent In-Place Software Updates
- Built-in updater engine with **cryptographic SHA-256 hash verification**.
- Seamless background checks for new versions.
- In-place silent installer helper upgrades and relaunches the workstation without manual re-installation.

---

## 📥 Download & Installation

1. Go to the [**Latest Official Release**](https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/latest).
2. Download **`Cfx_SCP_Workstation_Setup.exe`**.
3. Run the installer wizard and follow the prompts.
4. Launch **CFX SCP Workstation** from your desktop or start menu.

> **In-App Updating**: Once installed, CFX SCP automatically checks for updates daily or whenever you click the **`🔄 Updates`** button on the top toolbar.

---

## 💻 System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Processor** | Intel Core i5 / AMD Ryzen 5 (4+ cores) | Intel Core i7 / AMD Ryzen 7 (8+ cores) |
| **Memory (RAM)** | 8 GB RAM | 16 GB - 32 GB RAM |
| **Graphics (GPU)** | DirectX 12 compatible GPU | NVIDIA GeForce RTX / Quadro GPU (4GB+ VRAM) |
| **Storage** | 2 GB free space for installation | NVMe SSD for fast 4K video caching & scrubbing |

---

## 🛡️ Release Integrity & Security

Every release published in this repository includes:
- An official Windows setup executable: `Cfx_SCP_Workstation_Setup.exe`.
- A machine-readable release manifest: `latest.json` containing the **SHA-256 checksum** for cryptographic verification.

```json
{
  "app": "CFX SCP Workstation",
  "version": "2.0.1",
  "minimum_supported_version": "2.0.0",
  "installer_url": "https://github.com/dilipparvee2603-ui/CFX-SCP-Release/releases/download/v2.0.1/Cfx_SCP_Workstation_Setup.exe",
  "sha256": "088C03C64AE0817260C26AEFC41C3F0086101B7B63516081FA5030848BD9FA74"
}
```

---

## 📄 License & Attribution

Copyright &copy; 2026 **CFX Studios**. All rights reserved.  
Engineered for industrial performance video workflows.
