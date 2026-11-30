<div align="center">

# ⚡ AntiSplit-X

**A modern, on-device Android utility to merge Split APK bundles into standalone `.apk` files and patch DEX, Binary XML, `resources.arsc`, Assets & Patch Packs — fast, clean, and built with Material Design 3.**

[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Smali](https://img.shields.io/badge/Smali%20%2F%20dexlib2-FF6D00?style=for-the-badge&logo=openjdk&logoColor=white)](https://github.com/google/smali)
[![Shizuku](https://img.shields.io/badge/Shizuku-Supported-5C6BC0?style=for-the-badge)](https://shizuku.rikka.app/)
[![License](https://img.shields.io/badge/License-MIT-00BFA5.svg?style=for-the-badge)](#%EF%B8%8F-license)

[✨ Features](#-key-features) • [📸 Screenshots](#-screenshots) • [🚀 How to Use](#-how-to-use) • [🔐 Permissions](#-permissions) • [💖 Sponsor](#-sponsor-this-project) • [🏆 Credits](#-credits--acknowledgements)

</div>

---

## 📖 Overview

**AntiSplit-X** converts split application packages (`.apks`, `.xapk`, `.apkm`, `.zip`, or loose split `.apk` files) into a single, universal `.apk` — and lets you patch standalone `.apk` files directly on your Android device with **no PC or root required**.

Built from scratch with **Kotlin** and **Jetpack Compose**, it pairs a sleek Material You interface with alignment-safe APKEditor merging, a multi-core `dexlib2`/Smali patching engine, in-memory Binary XML / `resources.arsc` / `assets/` patching, `.zip`/`.txt` Patch Pack execution, V1/V2/V3 signing, and Shizuku silent installation.

---

## ✨ Key Features

### 🔧 Merging & Split Management
| Feature | Description |
| :--- | :--- |
| 📦 **Universal Format Support** | Merge `.apks`, `.xapk`, `.apkm`, and `.zip` split bundles — or load standalone `.apk` files directly for patching & signing. |
| 🧩 **Batch & Multi-APK Merging** | Select multiple split archives at once for sequential batch merging, or pick multiple loose `.apk` split files to combine into one APK. |
| 🤖 **Smart Device Matching** | Automatically detects your device's ABI and screen density while preserving adaptive launcher icons and required native libraries. |
| 📱 **Installed App Extraction** | Pick any installed split app from your device to extract, merge, and export as a standalone `.apk` or `.apks` backup. |
| 🗜️ **Compression Control** | Choose between Fastest (Stored), Speed (Level 1), Balanced (Level 6), or Maximum (Level 9). |
| 🧠 **Low-Memory Recovery** | Automatically retries with device-relevant splits if a massive multi-language bundle hits memory limits. |

### 🧬 DEX / Smali, XML & Resource Patching
| Feature | Description |
| :--- | :--- |
| ⚡ **Multi-Core DEX / Smali Engine** | Fast `dexlib2` pre-filtering skips unrelated classes before Baksmali disassembly, running across CPU cores with sequential rule order (`#1 → #2 → #3`). |
| 🎯 **MT & APK Editor Capture Groups** | Supports single-line `.` regex safety, `[\s\S]` multi-line matching, Method Stubs (`Void`, `Null`, `True`, `False`, `0`, `""`, or custom Smali), and `$0–$99`, `${GROUP0}–${GROUP99}`, `\0–\9`, `\n`/`\t`. |
| 📄 **Binary XML Patcher** | Patch `AndroidManifest.xml` and `res/**/*.xml` string pools in-memory without full `apktool` decompilation. |
| 🏷️ **`resources.arsc` & Assets Patcher** | Update compiled string resources by `type/name` (e.g. `string/app_name`), and run regex/literal Find & Replace on UTF-8 files in `assets/` and `res/raw/`. |
| 🔍 **Search, ⓘ Guides & Confirmations** | Built-in search bars, `ⓘ` Info usage guides, theme-matched full-width editor dialogs, and Yes/No delete confirmations. |

### 🧰 Patch Packs (`.zip` / `.txt`) & File/Folder Injector
| Feature | Description |
| :--- | :--- |
| 📥 **Multi-Select Patch Pack Import** | Import multiple `.zip` or `.txt` patch packs at once with atomic saving and sequential `#1 → #2 → #3` ordering. |
| 📜 **APK Editor `patch.txt` Engine** | Supports `[PACKAGE]`, `[AUTHOR]`, `[MATCH_REPLACE]`, `[ADD_FILES]`, `[REMOVE_FILES]`, `[MERGE]`, `[MATCH_ASSIGN]`, `[MATCH_GOTO]`, `[GOTO]`, and `[DUMMY]`. |
| 📂 **Direct File, DEX & Folder Injection** | Inject any file (`.dex` files with blank target auto-assign to `classesN.dex`), inject entire folders (auto-compiles `.smali` files into `classesN.dex`), or strip paths with **Remove Path**. |

### ✍️ Signing, Protection Scanner & Reliability
| Feature | Description |
| :--- | :--- |
| 🔐 **Built-in APK Signer** | Sign output APKs on-device with **V1**, **V2**, and **V3** signature schemes (`V1+V2+V3` default) or export unsigned. |
| 🗝️ **Flexible Key Sources** | Supports the built-in Debug Keystore, custom `.jks`/`.p12` keystores, and `.pk8` + `.pem`/`.key` pairs. |
| 🛡️ **Expanded Protection Scanner** | Detects PairIP, Qihoo 360 Jiagu, Tencent Legu, SecNeo/Bangcle, DexProtector, LIAPP, Baidu Protect, iJiami, APKProtect, NPProtect, AppGuard, AppSealing, Promon SHIELD, Arxan, and Verimatrix — with hardened-APK alerts. |
| 🧹 **Manifest Cleanup** | Structurally strips `CHECK_LICENSE`, PairIP, PlayCore, and Stamp metadata from `AndroidManifest.xml`. |
| 🗄️ **Signature Conflict Backup** | Automatically backs up an installed app to `.apks` in your active output folder before uninstalling to resolve signature mismatches. |
| ✅ **Alignment-Safe & Verified** | Rewrites APKs via `ApkModule` to preserve ZIP/`resources.arsc`/`.so` alignment and verifies ZIP entries + DEX Adler32 checksums. |

### 🎨 UI, Quick Pipeline & Power-User Controls
| Feature | Description |
| :--- | :--- |
| 🎛️ **Home Quick Patch Pipeline** | Responsive 1-tap pills right on the Home screen for `DEX`, `XML`, `Packs`, `Sign: ON/OFF` (red highlight when OFF), `Auto-Merge: ON/OFF`, and `Skip All Patches`. |
| 📦 **Output APKs Viewer** | Browse generated APKs newest-first right from the Home screen with Search, Install, Share, and Delete. |
| 🎭 **Material You & AMOLED** | Dynamic Color (Android 12+), 8 color palettes, Light/Dark/System themes (in Settings), pure black AMOLED mode, marquee scrolling, and adjustable card corner radius. |
| ⚡ **Shizuku Silent Install** | Optional streamlined background APK installation via Shizuku without extra prompts. |
| 💻 **Live Terminal Logs** | Watch real-time, color-coded progress inline on the Home screen or in a dedicated dialog. |
| 📁 **Smart Output Directory** | Defaults to `/storage/emulated/0/MT2/apks` — or save to `Downloads/AntiSplit`, the source folder, a custom directory, or prompt every time. |

---

## 📸 Screenshots

<div align="center">

|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Home.jpg" width="210" alt="Home Screen">|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/AppList.jpg" width="210" alt="Installed Apps List">|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Settings1.jpg" width="210" alt="Settings Part 1">|<img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Settings2.jpg" width="210" alt="Settings Part 2">|
|:---:|:---:|:---:|:---:|
| **🏠 Home Screen** | **📱 Installed Apps** | **⚙️ Settings (1/2)** | **🎨 Settings (2/2)** |

</div>

---

## 🚀 How to Use

### 1. Merging a Split Bundle or Patching a Standalone `.apk`
1. Open **AntiSplit-X** and tap the **Tap to Pick APK / Split** card (or **Share / Open With** directly from any file manager).
2. *(Optional)* Use the **Patches & Options** card on the Home screen to arm **DEX**, **XML**, or **Packs**, toggle **Sign**, or switch **Auto-Merge: OFF** if you want to review splits/options before running.
3. Tap **Merge Splits → Single APK** (or **Patch Standalone APK**).
4. Tap **Install APK** or **Share** when finished — or open the **Output APKs** button on the Home screen anytime to view recent builds.

### 2. Using DEX, XML & Resource Rules
* Tap **`DEX (N)`** or **`XML (N)`** on the Home screen (or go to **Settings → APK Patching & Silent Install**).
* Tap **Add Rule**, pick **Smali Find & Replace** / **Method Stub** (or **Binary XML** / **`resources.arsc`** / **Assets / Raw**), and tap **`ⓘ`** anytime for syntax & capture-group examples.
* Use the **`↑` / `↓`** arrows on DEX rule cards to control exact sequential execution order.

### 3. Importing Patch Packs (`.zip` / `.txt`) & Injecting Files/Folders
* Tap **`Packs (N)`** on the Home screen.
* Tap **Import `.zip` / `.txt`** to select one or multiple patch packs at once.
* Use **Inject File / DEX**, **Inject Folder**, or **Remove Path** to add assets, libraries, `.dex` files, or `.smali` folders directly into your output APK.

### 4. Extracting & Merging an Installed App
1. Tap **Installed Apps** on the Home screen.
2. Search or select any split-installed application.
3. Choose **Merge** to build a standalone APK (or export a raw `.apks` backup).

### 5. Custom Signing & Shizuku (Optional)
* **Custom Signing:** Go to **Settings → Signing & Keystore** to pick a `.jks`/`.p12` keystore or `.pk8` + `.pem` key files and choose your signature scheme (`V1`, `V2`, `V3`).
* **Shizuku:** Ensure the Shizuku service is running, enable **Shizuku Install** in Settings, and grant permission when prompted.

---

## 🔐 Permissions

| Permission | Purpose |
| :--- | :--- |
| **Storage / All Files Access** | Read split bundles, patch packs, and save output APKs (default: `/storage/emulated/0/MT2/apks`). |
| **Query All Packages** | List installed split apps for extraction and backup. |
| **Request Install Packages** | Launch the installer after a build completes. |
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
* **[Smali / Baksmali / dexlib2](https://github.com/google/smali)** — On-device DEX disassembly, Smali patching, and recompilation.
* **[apksig-android](https://github.com/MuntashirAkon/apksig-android) by MuntashirAkon** — On-device AOSP `apksig` port for V1/V2/V3 APK signing.
* **[Shizuku](https://github.com/RikkaApps/Shizuku-API) by RikkaApps** — Elevated ADB/system API integration for streamlined installs.

---

## ⚖️ License

This project is licensed under the **MIT License**.

> **Note:** Upstream open-source libraries used by this project (such as APKEditor, Smali/dexlib2, apksig-android, and Shizuku) are governed by their own respective licenses.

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
