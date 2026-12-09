# SENO Browser 🚀🔐

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)
![Framework](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)
![Engine](https://img.shields.io/badge/Engine-WebView2-00A4EF?style=for-the-badge&logo=microsoftedge)
![Release](https://img.shields.io/github/v/release/PhiloLuk/Seno?style=for-the-badge&color=2ea44f)
![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)

**SENO** is not just another web browser—it is a portable, fully encrypted browsing environment built on **Microsoft Edge WebView2** and **.NET 8**. Engineered for minimal RAM consumption, strict container isolation, and seamless two-way sync across your other browsers.

---

### 🖥️ Main Interface Preview
<img width="3344" height="1882" alt="60414b5a-87a5-4cb0-ba8d-2263122d3446" src="https://github.com/user-attachments/assets/df2c9fe0-54fc-446e-9957-04a04c1b721a" />



---

### ✨ Core Features

#### 🔐 1. Encrypted Vault & Zero-Trust Security (`vault.enc`)
* **Military-Grade Encryption:** All passwords, bookmarks, history, profiles, and settings are sealed inside a single `vault.enc` file encrypted with **Argon2id**.
* **Flexible Unlock:** Use a strong Master Password or enable **Passwordless Mode** via **Windows DPAPI** and **Windows Hello / Passkeys** for instant local access.
* **Auto-Lock Kill Switch:** If `vault.enc` is deleted or the host USB drive is unplugged, SENO (and all linked browser extensions) terminates immediately without warning.
* **Isolated Multi-Profiles:** Create and switch between fully isolated profiles (separate cookies & sessions) inside one vault without re-entering your password.

#### ⚡ 2. Ultra-Light Performance & Smart Tab Freezing
* **Hard Freeze by Default:** Inactive tabs automatically enter **Hard Freeze** (auto-pausing audio/video) with instant resume and zero page reloads, paired with `EmptyWorkingSet` memory trimming on minimize or tab switch.
* **Per-Tab Control:** Set any tab to **Normal**, **Keep Alive 📌**, or **Freeze ❄**.
* **One-Click Ultra-Light Mode:** Instantly disables extensions, hides non-essential UI elements, and freezes background tabs for maximum CPU & RAM savings.

#### 📊 Task Manager & Browser Benchmarks
| Memory Footprint (Task Manager) | Browser Performance Comparison |
| :---: | :---: |
<img width="1536" height="1024" alt="a55c80d9-50c6-4dda-906a-318e03a21c2f" src="https://github.com/user-attachments/assets/f0f89f7d-d8fa-489f-b9a7-23c72a9873e4" />
---

#### 💬 3. Zero-Overhead Sidebar Messenger & Web Panel
* **0 MB RAM / 0% CPU by Default:** Completely disabled until activated via `⚙ Settings → General`.
* **Built-In & Custom Web Apps:** Ready-to-use vector icons for **WhatsApp Web**, **Messenger**, **Telegram Web**, and **Discord**, plus a `+` button to add any custom URL with automatic favicon fetching.
* **Lazy Loading & 20s Auto-Hibernate:** Apps never load at startup. Closing the panel starts a **20-second timer**: active sessions drop to ultra-low memory mode with a silent red notification dot, while logged-out apps are completely destroyed (`0 MB`).
* **Split-View & Floating Modes:** Pin side-by-side or float as an overlay, with full right-click controls (*Enable/Disable, Reload, Clear Session, Remove*).

#### 🧩 4. Seno Vault Companion Extension (Chrome / Edge / Firefox)
* **Real-Time 2-Way Sync:** Automatically syncs passwords, bookmarks (preserving icon-only nameless bookmarks), and browsing history with `vault.enc` via an **MV3 Offscreen Document**.
* **Smart Inline Autofill:** Detects login, email, and phone fields to suggest and autofill credentials inline.
* **100% Background Favicon Recovery:** Silently fetches and caches all bookmark and subfolder icons in Base64 (`0% → 100%` progress) without opening tabs, including offline HTML + icons export.
* **Auto-Updater:** Checks and installs extension updates directly from GitHub.

#### 🛡️ 5. Privacy, Built-In Tools & Exclusive Media Downloader
* **Enhanced Mode & New ID:** Built-in **Tor SOCKS5** routing, strict anti-tracking, and one-click digital fingerprint rotation without logging out.
* **Stealth Ad Blocker & Seno VPN:** Integrated ad blocking and built-in **Seno VPN**.
* **Full Extension & Script Manager:** Drag-and-drop support for Chrome extensions (`.crx`, `.zip`, unpacked folders) and **Userscripts**, alongside toggleable built-in modules.
* **Seno Media Downloader (`SenoCore.dat`):** Encrypted core engine that detects and downloads videos, audio, and subtitles exclusively inside SENO.
* **Multilingual & Instant Translation:** Full UI in **English, Arabic, and Russian** with automatic web page translation into Arabic.

---

### 📸 Screenshots Gallery

| Settings & Vault Security | Sidebar Messenger Panel |
| :---: | :---: |
<img width="856" height="858" alt="fds" src="https://github.com/user-attachments/assets/32177f60-25b9-4d00-9f70-204f76b39cf0" />

| Extensions & Media Downloader | Ultra-Light Mode / Profiles |
| :---: | :---: |
<img width="1149" height="716" alt="Screenshot 2026-12-09 165428" src="https://github.com/user-attachments/assets/4ad45377-f247-4688-8054-47f91c77f128" />

---

### 📥 Download & Installation

1. Visit the [**Releases**](https://github.com/PhiloLuk/Seno-Browser/releases/download/v1.4.0/PLK_Seno_Setup.exe) page on the right side of this repository.
2. Download **`PLK_Seno_Setup.exe`** (Installer) or the **Portable `.zip`** archive.
3. Run the installer or extract the portable folder to launch SENO immediately.

### 💻 System Requirements
* **OS:** Windows 10 or Windows 11 (64-bit)
* **Runtime:** .NET 8 & Microsoft Edge WebView2 Runtime (pre-installed on Windows 11)
* *(Optional)* Install the [**Seno Vault Companion Extension**](https://github.com/PhiloLuk/Seno/releases/download/v1.4/SenoVaultExtension.zip) on Chrome, Edge, or Firefox for automatic 2-way sync.
---

### 🔒 License & Copyright
Copyright © 2026 **PhiloLuk**. All Rights Reserved.  
This software is freeware for personal use. Decompiling, reverse-engineering, or redistributing modified binaries without explicit permission is strictly prohibited.
