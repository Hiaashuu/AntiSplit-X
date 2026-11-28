<div align="center">

# ⚡ AntiSplit-X

**A modern, on-device Android utility to merge Split APK bundles into standalone, installable `.apk` files — fast, clean, and built with Material Design 3.**

[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Shizuku](https://img.shields.io/badge/Shizuku-Supported-5C6BC0?style=for-the-badge)](https://shizuku.rikka.app/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](#%EF%B8%8F-license)

[✨ Features](#-key-features) • [📸 Screenshots](#-screenshots) • [🚀 How to Use](#-how-to-use) • [🔐 Permissions](#-permissions) • [💖 Sponsor](#-sponsor-this-project) • [🏆 Credits](#-credits--acknowledgements)

</div>

---

## 📖 Overview

**AntiSplit-X** converts split application packages (`.apks`, `.xapk`, `.apkm`, `.zip`, or loose split `.apk` files) into a single, universal `.apk` directly on your Android device — no PC or root required.

Designed from the ground up with **Kotlin** and **Jetpack Compose**, it pairs a sleek, customizable Material You interface with reliable resource/icon preservation, flexible signing options, batch processing, and optional Shizuku integration.

---

## ✨ Key Features

### 🔧 Merging & Split Management
| Feature | Description |
| :--- | :--- |
| 📦 **Universal Format Support** | Merge `.apks`, `.xapk`, `.apkm`, and `.zip` split bundles seamlessly. |
| 🧩 **Batch & Multi-APK Merging** | Select multiple split archives at once for sequential batch merging, or pick multiple loose `.apk` split files to combine into one APK. |
| 🤖 **Smart Device Matching** | Automatically detects your device's ABI and screen density while preserving adaptive launcher icons and required native libraries. |
| 📱 **Installed App Extraction** | Pick any installed split app from your device to extract, merge, and export as a standalone `.apk` or `.apks` backup. |
| 🗜️ **Compression Control** | Choose between Fastest (Stored), Speed (Level 1), Balanced (Level 6), or Maximum (Level 9). |
| 🧠 **Low-Memory Recovery** | Automatically retries with device-relevant splits if a massive multi-language bundle hits memory limits. |

### ✍️ Signing, Protection & Reliability
| Feature | Description |
| :--- | :--- |
| 🔐 **Built-in APK Signer** | Sign output APKs on-device with **V1**, **V2**, and **V3** signature schemes (or export unsigned). |
| 🗝️ **Flexible Key Sources** | Supports the built-in Debug Keystore, custom `.jks`/`.p12` keystores, and `.pk8` + `.pem`/`.key` pairs. |
| 🛡️ **Protection & Manifest Tools** | Scans for integrity/tamper protections, warns before risky re-signing, and cleans Play Store split/license metadata from `AndroidManifest.xml`. |
| 🗄️ **Signature Conflict Backup** | Automatically backs up an installed app to `.apks` before uninstalling it to resolve signature mismatches. |
| ✅ **Post-Build Verification** | Verifies output APK entries and DEX checksums after merging. |

### 🎨 UI, Automation & Power-User Controls
| Feature | Description |
| :--- | :--- |
| 🎭 **Material You & AMOLED** | Dynamic Color (Android 12+), custom color palettes, Light/Dark/System themes, pure black AMOLED mode, and adjustable card corner radius. |
| ⚡ **Shizuku Integration** | Optional streamlined APK installation via Shizuku without extra prompts. |
| 💻 **Live Terminal Logs** | Watch real-time, color-coded progress inline on the home screen or in a dedicated dialog. |
| 📁 **Flexible Output & Naming** | Save to `Downloads/AntiSplit`, the source folder, a custom directory, or prompt every time — with customizable filename suffixes. |
| 🧹 **Auto-Cleanup & Auto-Merge** | One-tap workflows for power users with automatic cleanup of temporary cache files. |

---

## 📸 Screenshots

<div align="center">

|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Home.jpg" width="210" alt="Home Screen">|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/AppList.jpg" width="210" alt="Installed Apps List">|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Settings1.jpg" width="210" alt="Settings Part 1">|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Settings2.jpg" width="210" alt="Settings Part 2">|
|:---:|:---:|:---:|:---:|
| **🏠 Home Screen** | **📱 Installed Apps** | **⚙️ Settings (1/2)** | **🎨 Settings (2/2)** |

</div>

---

## 🚀 How to Use

### 1. Merging a Split Bundle (`.apks` / `.xapk` / `.apkm` / `.zip`)
1. Open **AntiSplit-X** and tap the **Select File** drop-zone (or **Share / Open With** directly from any file manager).
2. *(Optional)* Review or filter the detected splits in the **Split Selection** dialog, or enable **Auto-Select Splits** in Settings.
3. Tap **Merge** — AntiSplit-X combines the modules, cleans split metadata, and signs the APK.
4. Tap **Install APK** or **Share** when finished.

### 2. Merging Multiple Files or Loose `.apk` Splits
* **Multiple Archives (Batch):** In the file picker, long-press to select multiple `.apks`/`.xapk`/`.apkm` files — AntiSplit-X will merge them one after another automatically.
* **Loose `.apk` Splits:** Select multiple split `.apk` files (e.g., `base.apk`, `split_config.arm64_v8a.apk`, `split_config.xxhdpi.apk`) together in the file picker to combine them into a single APK.

### 3. Extracting & Merging an Installed App
1. Tap **Installed Apps** on the home screen.
2. Search or select any split-installed application.
3. Choose **Merge** to build a standalone APK (or export a raw `.apks` backup).

### 4. Custom Signing & Shizuku (Optional)
* **Custom Signing:** Go to **Settings → Signing** to pick a `.jks`/`.p12` keystore or `.pk8` + `.pem` key files and choose your preferred signature scheme (`V1`, `V2`, `V3`).
* **Shizuku:** Ensure the Shizuku service is running, enable **Shizuku Install** in Settings, and grant permission when prompted.

---

## 🔐 Permissions

| Permission | Purpose |
| :--- | :--- |
| **Storage / All Files Access** | Read split bundles and save merged APKs to your chosen directory. |
| **Query All Packages** | List installed split apps for extraction and backup. |
| **Request Install Packages** | Launch the installer after a merge completes. |
| **Notifications** | Show merge/install status updates on Android 13+. |
| **Internet** | Check for app updates on GitHub (can be toggled off in Settings). |

---

## 💖 Sponsor This Project

If **AntiSplit-X** saves you time or helps your workflow, consider supporting its ongoing development:

<div align="center">

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Hiaashuu)
[![Star Repo](https://img.shields.io/github/stars/Hiaashuu/AntiSplit-X?style=for-the-badge&logo=github&color=gold)](https://github.com/Hiaashuu/AntiSplit-X/stargazers)

</div>

* ⭐ **Star the repository** to help others discover AntiSplit-X.
* 🐛 **Report bugs or suggest features** via [GitHub Issues](https://github.com/Hiaashuu/AntiSplit-X/issues).
* 🤝 **Share** AntiSplit-X with friends and fellow Android modders/developers.

---

## 🏆 Credits & Acknowledgements

AntiSplit-X is crafted by **[Hiaashuu (Aashuu)](https://github.com/Hiaashuu)** and powered by amazing open-source work:

* **[Hiaashuu (Aashuu)](https://github.com/Hiaashuu)** — UI/UX design, Jetpack Compose architecture, and core app integration.
* **[APKEditor](https://github.com/REAndroid/APKEditor) by REAndroid** — Core APK merging engine and binary XML/resource handling.
* **[apksig-android](https://github.com/MuntashirAkon/apksig-android) by MuntashirAkon** — On-device AOSP `apksig` port for V1/V2/V3 APK signing.
* **[Shizuku](https://github.com/RikkaApps/Shizuku-API) by RikkaApps** — Elevated ADB/system API integration for streamlined installs.

---

## ⚖️ License

This project is licensed under the **MIT License**.

> **Note:** Upstream open-source libraries used by this project (such as APKEditor, apksig-android, and Shizuku) are governed by their own respective licenses.

```text
MIT License

Copyright (c) 2026 Hiaashuu (Aashuu)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
