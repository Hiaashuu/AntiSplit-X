<div align="center">

# 🧩 AntiSplit-X

**On-device Split APK Merger, DEX/Smali & Resource Patcher, Signature Killer, and Signer for Android.**

[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.1-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Shizuku](https://img.shields.io/badge/Shizuku-Supported-5C6BC0?style=flat-square)](https://shizuku.rikka.app/)
[![License](https://img.shields.io/badge/License-MIT-00BFA5.svg?style=flat-square)](#-license)

**[Overview](#-overview)** · **[Features](#-features)** · **[Screenshots](#-screenshots)** · **[User Guide](#-user-guide)** · **[Patch Creation Guide](#-patch-creation-guide)** · **[Permissions](#-permissions)** · **[Support](#-support)** · **[Credits](#-credits--acknowledgements)** · **[License](#-license)**

</div>

---

## 📖 Overview

**AntiSplit-X** is a self-contained Android utility written in **Kotlin**, **Java**, **C (JNI/xHook)**, and **Jetpack Compose**. It merges split application bundles (`.apks`, `.xapk`, `.apkm`, `.zip`, or loose split `.apk` files) into a single installable `.apk`, and supports full on-device patching, signature killing, signing, and silent installation — **without a PC or root access.**

### 🏗️ Architecture at a Glance

| Layer | Description |
| :--- | :--- |
| 🧬 **Merge Engine** | Alignment-safe `APKEditor` (`ApkBundle` / `ApkModule`) with OOM fallback and native library preservation. |
| 🧩 **DEX / Smali Engine** | Multi-threaded `dexlib2` pre-filtering + `Baksmali` / `Smali` recompilation with sequential rule execution. |
| 🎨 **Resource Engine** | In-memory Binary XML, `resources.arsc`, and `assets/` / `res/raw/` UTF-8 patching. |
| 📦 **Patch Pack Runner** | Executes APK Editor `.zip` / `patch.txt` scripts, Python `.py` patch scripts, and direct file/DEX/folder injections. |
| 🔐 **Signature Killer** | 5-tier Java, Binder, native `xHook`, and experimental `seccomp-bpf` signature-verification bypass. |
| ✍️ **Signing & Install** | V1/V2/V3 `apksig` signing, signature-conflict auto-backup, and Shizuku silent installation. |

---

## ✨ Features

### 1️⃣ Merging, Extraction & Storage

| Capability | Details |
| :--- | :--- |
| **Bundle & Standalone Support** | Merge `.apks`, `.xapk`, `.apkm`, and `.zip` bundles, combine multiple loose `.apk` split files, or load a standalone `.apk` directly for patching and signing. |
| **Batch Processing** | Pick multiple split archives at once for sequential batch merging. |
| **Installed App Scanner** | Browse User and System split apps installed on the device, merge them to standalone `.apk`, or export raw `.apks` backups. |
| **Smart Split Filtering** | Toggle between merging all splits or filtering CPU ABI splits for the current device while retaining required base modules and density/icon resources. |
| **Compression Control** | Four ZIP deflate modes: **Stored** (fastest), **Best Speed** (Level 1), **Default** (Level 6), and **Best Compression** (Level 9). |
| **Low-Memory Recovery** | Automatically retries with device-relevant splits if a large multi-language bundle exhausts heap memory. |
| **Smart Output Paths** | Defaults to `/storage/emulated/0/MT2/apks`, with options for `Downloads/AntiSplit`, Same as Source, Custom Directory, or Ask Each Time. |
| **Output APKs Viewer** | Built-in Home screen file browser (newest-first) with search, install, share, and delete actions. |

### 2️⃣ Signature Killer (Bypass Schemes)

AntiSplit-X includes an integrated **Signature Killer** pipeline with five selectable hook tiers (accessible from the **Kill** pill on the Home screen or **Settings → APK Patching & Silent Install**):

| Mode | Badge | How It Works |
| :--- | :--- | :--- |
| **PM-Only** | `LITE` | Pure-Java `PackageInfo.CREATOR` hook. Minimal overhead (~15 KB); does not bundle `.so` or `origin.apk`. |
| **Binder+** | `JAVA+` | Adds an `IPackageManager` dynamic Binder proxy (`getPackageInfo`, `hasSigningCertificate`, `checkSignatures`) and hidden-API exemption on top of `PM-Only`. Pure Java. |
| **PM+Open** | `STD` | Combines `PackageInfo.CREATOR` with native `libSignatureKiller.so` (`xHook` `open`/`openat` redirection to bundled `assets/SignatureKiller/origin.apk`). |
| **Ultra** *(Default)* | `REC` | Full stack: `Binder+` + early `AppComponentFactory` initialization + I/O v2 hooks (`fopen`, `stat`, `lstat`, `fstatat`, `access`, `faccessat`, `readlink`, `dlopen` auto-refresh). |
| **SVC+** | `EXP` | Experimental `seccomp-bpf` `SIGSYS` syscall trap layered over `Ultra` to intercept raw `svc #0` `openat` calls. |

> 💡 Existing custom `Application` classes and `AppComponentFactory` declarations are automatically detected, hooked/wrapped, and preserved.

### 3️⃣ On-Device Patching Engines

| Engine | Capabilities |
| :--- | :--- |
| **DEX / Smali Rules** | Sequential `#1 → #2 → #3` execution, `dexlib2` anchor pre-filtering (skips unrelated classes before disassembly), single-line `.` safety, `[\s\S]*?` multi-line matching, Method Stubs (`Void`, `Null`, `True`, `False`, `0`, `""`, or custom Smali), and `$0–$99` / `${GROUP0}–${GROUP99}` / `\0–\9` capture groups. |
| **Binary XML, ARSC & Assets** | Patch `AndroidManifest.xml` and `res/**/*.xml` in-memory, edit compiled `resources.arsc` entries by `type/name` (e.g. `string/app_name`), and run regex/text replacements across UTF-8 files in `assets/` and `res/raw/`. |
| **Patch Packs (`.zip` / `.txt` / `.py`)** | Multi-select import, package-name filtering, interactive sub-patch checklist for `.py` scripts, and sequential reordering. |
| **File, DEX & Folder Injector** | Inject individual files (`.dex` files auto-assign to the next `classesN.dex`), inject entire folders (compiling `.smali` files into `classesN.dex`), or delete entries with **Remove Path**. |

### 4️⃣ Protection Scanner, Signing & Reliability

- 🛡️ **Protection Scanner** — Detects PairIP (`libpairipcore.so`, `VMRunner`, `SignatureCheck`, `LicenseActivity`), Qihoo 360 Jiagu, Tencent Legu, SecNeo/Bangcle, DexProtector, LIAPP, Baidu Protect, iJiami, APKProtect, NPProtect, AppGuard, AppSealing, Promon SHIELD, Arxan, and Verimatrix.
- 🧹 **Manifest Cleaner** — Structurally removes Play Stamp metadata, split metadata (`com.android.vending.splits`, `derived.apk.id`, `fused.modules`), and `CHECK_LICENSE` by default, plus 8 optional manifest patches (Ads, Ad ID, Analytics, PairIP components, PlayCore dialog, Internet, Location).
- ✍️ **Signing & Key Sources** — Signs with **V1**, **V2**, and **V3** schemes (`V1+V2+V3` default) using the built-in debug keystore, custom `.jks`/`.p12` keystores, or `.pk8` + `.pem`/`.key` pairs.
- ✅ **Post-Build Verification & DexRepair** — Verifies ZIP structure and DEX `magic` / `SHA-1` / `Adler32` checksums, repairing DEX headers automatically if needed.
- ⚡ **Shizuku Integration** — Silent background APK installation (`pm install-create` / `install-write` / `install-commit`) with optional Play Store installer spoofing (`-i com.android.vending`), plus automatic `.apks` backup before uninstalling mismatched signatures.
- 🎨 **Theming & UI** — Material You Dynamic Color (Android 12+) with 10 dynamic shades, 8 built-in palettes, Light/Dark/System modes, true pitch-black AMOLED mode, adjustable card corner morphing (`6dp–30dp`), inline or dialog terminal logs, and built-in GitHub OTA update checker.

---

## 📸 Screenshots

<div align="center">

| <img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Home.jpg" width="210" alt="Home Screen"> | <img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/AppList.jpg" width="210" alt="Installed Apps List"> | <img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Settings1.jpg" width="210" alt="Settings Part 1"> | <img src="https://raw.githubusercontent.com/Hiaashuu/AntiSplit-X/main/Screenshots/Settings2.jpg" width="210" alt="Settings Part 2"> |
|:---:|:---:|:---:|:---:|
| **Home** | **Installed Apps** | **Settings — Categories** | **Settings — Options** |

</div>

---

## 📘 User Guide

### Merging or Patching an APK

1. Open **AntiSplit-X** and tap **Tap to Pick APK / Split** (or share/open any `.apk`, `.apks`, `.xapk`, `.apkm`, or `.zip` from a file manager).
2. Use the **Patches & Options** deck on the Home screen before or during selection:
   - **`DEX (N)` / `XML (N)` / `Packs (N)`** — Tap the left side to toggle each engine ON/OFF, or tap the dropdown arrow (`▾`) to open its rule/pack manager.
   - **`Kill: <Mode>` / `Kill Sig: OFF`** — Tap the left side to arm/disarm Signature Killer, or tap `▾` to switch between `PM-Only`, `Binder+`, `PM+Open`, `Ultra`, and `SVC+`.
   - **`Sign: ON/OFF` & `Clean: ON/OFF`** — Toggle APK signing and default Manifest metadata cleanup.
   - **`Auto: ON/OFF` & `Splits: All/Device`** — When `Auto: OFF`, AntiSplit-X pauses at **File Ready** so you can inspect splits or adjust rules before tapping **Merge Splits → Single APK** (or **Patch Standalone APK**).
   - **`Skip All Patches`** — One-tap toggle to disable or re-enable all patch engines at once.
3. When finished, tap **Install APK**, **Share**, **Path**, or **Logs**. Open the top-right **Folder** icon anytime to browse, install, share, or delete files in your active output folder.

### Extracting an Installed App

1. Tap **Choose from Installed Apps** on the Home screen.
2. Switch between **User Apps** and **System Apps**, or search by app name/package ID.
3. Tap **`.APKS`** on a row to export an unmodified raw split archive, or tap the app card itself to merge/patch it into a standalone `.apk`.

### Custom Signing & Shizuku Setup

- **Custom Keystore / Keys** — Go to **Settings → Signing & Keystore** → enable **Sign Output APK** → pick **Signature Scheme** (`V1+V2+V3`, etc.) and **Signing Method** (`Debug`, `Custom Keystore (.jks, .p12)`, or `Custom Keys (.pk8, .pem, .key)`).
- **Shizuku Silent Install** — Start the Shizuku service, tap **`Shizuku: ON`** on the Home screen (or enable **Shizuku Silent APK Installer** in **Settings → APK Patching & Silent Install**), and grant permission when prompted. Optionally enable **Spoof Play Store Installer Source** so apps detect `com.android.vending` as their installer.

---

## 🛠️ Patch Creation Guide

### A. Creating DEX / Smali Rules

Open **`DEX (N) ▾`** → **Add Rule**. Every enabled rule runs sequentially (`#1 → #2 → #3`, reorderable via `↑` / `↓`).

#### Option 1 — Method Stub Mode

Replaces the entire body of any matching method while preserving its signature.

- **Method Name (or Regex):** `bindToLicensingService` (or `isPremium|hasProAccess` with **Use Regex** enabled).
- **Stub Return Value:** Choose `Return Void`, `Return Null`, `Return True`, `Return False`, `Return 0 (Int)`, `Return ""`, or enter a custom Smali body:
  ```smali
  .locals 1
  const/4 v0, 0x1
  return v0
  ```

#### Option 2 — Smali Find & Replace Mode

- **Single-line `.` safety** — `.` matches within one line only. To span multiple lines, use `[\s\S]*?`.
- **Capture groups** — Both MT Manager (`$0`, `$1`–`$99`) and APK Editor (`${GROUP0}`–`${GROUP99}`) syntaxes are supported, along with `\n`, `\t`, and `\$` (literal `$`).
- **Example — Force a boolean check to return true:**
  - Class Filter: `com/example/billing` *(optional; leave blank to scan all classes using fast dexlib2 pre-filtering)*
  - Find: `(^\.method\s+[^\r\n]*?\bisSubscribed\(\)Z\r?\n)[\s\S]*?(^\.end method)`
  - Replace: `$1    .locals 1\n    const/4 v0, 0x1\n    return v0\n$2`
- **Example — Comment out an ad-load call:**
  - Find: `(invoke-.*loadAd\(.*\)V)`
  - Replace: `#$0`

### B. Creating Binary XML, resources.arsc & Asset Rules

Open **`XML (N) ▾`** → **Add Rule** and select one of three targets:

1. **Binary XML** (`AndroidManifest.xml` and `res/**/*.xml`)
   - Path Filter: `AndroidManifest.xml` or `res/layout/` (blank = all binary XMLs).
   - Find: `(<.*AdView[^>]*android:layout_width=")[^"]*(")`
   - Replace: `$10.0dip$2`
2. **resources.arsc** (Compiled resource table values)
   - Find (type/name): `string/app_name`
   - Replace: `My Patched App`
   - Path Filter *(optional)*: Only update entries whose current string contains this text.
3. **Assets / Raw** (UTF-8 text files under `assets/` and `res/raw/`)
   - Path Filter: `assets/config.json` (blank = all UTF-8 text assets; binary files are skipped).
   - Find: `"ads_enabled"\s*:\s*true`
   - Replace: `"ads_enabled": false`

### C. Creating Patch Packs (`.txt` & `.zip`)

AntiSplit-X supports APK Editor-compatible `patch.txt` scripts (standalone `.txt`, or bundled inside a `.zip` alongside resource files/nested zips). Multiple packs can be selected and imported at once via **`Packs (N) ▾`** → **Import .zip / .txt / .py**.

**Supported Script Tags**

```txt
[AUTHOR]
YourName

[PACKAGE]
com.example.app

[MATCH_REPLACE]
TARGET:
    smali/com/example/
MATCH:
    const/4 v0, 0x0\n    return v0
REGEX:
    false
REPLACE:
    const/4 v0, 0x1\n    return v0
[/MATCH_REPLACE]

[ADD_FILES]
TARGET:
    assets/
EXTRACT:
    true
SOURCE:
    extra_assets.zip
[/ADD_FILES]

[REMOVE_FILES]
TARGET:
    assets/ads/
    lib/armeabi/
[/REMOVE_FILES]

[MERGE]
SOURCE:
    smali_patch.zip
[/MERGE]
```

- **Targeting** — `TARGET: *.smali` or `smali/com/pkg/` routes to the DEX engine; `AndroidManifest.xml` or `res/...` routes to the Binary XML engine; `assets/...` or `res/raw/...` routes to the Assets engine.
- **Control Flow & Variables** — `[MATCH_ASSIGN]`, `[MATCH_GOTO]`, `[GOTO]`, and `[DUMMY] (NAME:)` are supported for conditional branching and `${VAR}` substitution.
- **Smali Compilation** — Any `.smali` files inside `[ADD_FILES]` (`EXTRACT: true`) or `[MERGE]` zips are automatically compiled into the next available `classesN.dex`.
- **Package Scope** — Use `*` in `[PACKAGE]` to apply to all APKs, or comma-separated package IDs to restrict execution.

### D. Creating Python (`.py`) Patch Scripts

Import `.py` files directly (or a `.zip` containing `.py` scripts) via **`Packs (N) ▾`** → **Import .zip / .txt / .py**. After importing, tap the **Checklist** icon on the pack card to enable/disable individual sub-patches or edit the target package.

**Supported Python Patterns**

- **Metadata** — `@author: YourName` and `@package: com.example.app` (or `TARGET_PACKAGE = "com.example.app"`).
- **Regex Replacements** — `apply_regex(content, pattern, replacement)` and `re.sub(pattern, replacement, content)` (including `enumerate(...)` / `zip(...)` loops).
- **Method Replacement & Injection** — `modify_method(file, "method_sig", code_list)`, `modify_del_method(file, "method_sig", code_list)`, and `copy_method(file, orig_sig, new_sig)`.
- **Embedded Smali Classes** — Triple-quoted strings containing `.class ...` and `.super ...` are automatically compiled into `classesN.dex` when referenced by active rules.
- **Sub-Patch Menu Discovery** — Dictionary mappings of `(title, function)` or `(title, lambda: ...)` are parsed into selectable sub-patch checkboxes in the UI.

```python
# @author: Modder
# @package: com.example.app

def unlock_pro(smali_code):
    pattern = r"(\.method\s+public\s+isPro\(\)Z\r?\n)[\s\S]*?(\.end method)"
    replace = r"\1    .locals 1\n    const/4 v0, 0x1\n    return v0\n\2"
    return apply_regex(smali_code, pattern, replace)

PATCHES = {
    "1": ("Unlock Pro Features", unlock_pro),
}
```

### E. Direct File, DEX & Folder Injection

From **`Packs (N) ▾`**:

- **Inject File / DEX** — Pick any file. For `.dex` files, leave **APK Target Path** blank to auto-assign the next `classesN.dex`; otherwise specify a path such as `assets/config.json` or `lib/arm64-v8a/libmod.so`.
- **Inject Folder** — Pick any folder from storage and enter a target APK directory (default `assets/<folder>`). Any `.smali` files inside the folder are compiled into a new `classesN.dex`.
- **Remove Path** — Enter any file or folder prefix (e.g., `assets/ads/` or `lib/armeabi/`) to strip it during merge/patching.

---

## 🔑 Permissions

| Permission | Purpose |
| :--- | :--- |
| **Storage / All Files Access** | Read split bundles, keystores, and patch packs, and write output APKs. |
| **Query All Packages** | List installed split applications for extraction and conflict backup. |
| **Request Install / Delete Packages** | Trigger installation of built APKs and resolve signature conflicts. |
| **Internet & Network State** | Check for new releases on GitHub (can be disabled in Settings). |
| **Post Notifications** | Display status notifications on Android 13+. |

---

## ❤️ Support

If AntiSplit-X helps your workflow:

- ⭐ **Star** the repository on GitHub
- 🐛 **Report** issues or request features via GitHub Issues
- 💖 **Sponsor** ongoing development via GitHub Sponsors

---

## 🙏 Credits & Acknowledgements

| Contributor / Project | Role |
| :--- | :--- |
| **Hiaashuu (Aashuu)** | Creator — UI/UX design, Jetpack Compose architecture, and core engine integration. |
| **[ApkSignatureKiller](https://github.com/L-JINBIN)** by L-JINBIN | Signature-verification bypass design powering AntiSplit-X Signature Killer (PackageInfo, Binder proxy, and native open/openat redirection). |
| **[APKEditor](https://github.com/REAndroid/APKEditor)** by REAndroid | Split APK merging, binary XML, and `resources.arsc` processing. |
| **Smali / Baksmali / dexlib2** | On-device DEX inspection, disassembly, and recompilation. |
| **[apksig-android](https://github.com/MuntashirAkon)** by MuntashirAkon | On-device AOSP apksig port for V1/V2/V3 signing. |
| **[Shizuku](https://shizuku.rikka.app/)** by RikkaApps | Elevated package-manager shell APIs for silent installation. |
| **AndroidHiddenApiBypass** by LSPosed & **xHook** by iQIYI | Hidden API exemption and native ELF PLT/GOT hooking used by Signature Killer. |

---

## 📄 License

This project is licensed under the **MIT License**. Upstream libraries remain governed by their respective licenses.

```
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

<div align="center">

**Made with ⚙️ on-device — no PC, no root.**

</div>
