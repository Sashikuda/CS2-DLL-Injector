# REDLINE Injector 🔴⚫

![License](https://img.shields.io/badge/license-Free-green.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-black.svg)
![Status](https://img.shields.io/badge/status-Undetected-red.svg)

A professional, high-performance, and **Free** **Manual Map Injector** specifically designed for Counter-Strike 2 (CS2) and modern memory manipulation. Features a completely custom Native Win32 UI with a sleek Pitch Black & Red aesthetic.

---

## ⚡ Core Features

### 🛡️ Advanced Stealth & Evasion (FUD)
- **Manual Mapping:** Bypasses standard injection tracking. The DLL is never registered in the process memory list (PEB).
- **PE Header Erasure:** Automatically zeroes out MZ and PE headers in remote memory after injection to prevent memory scanning.
- **Section Randomization:** Dynamically scrambles PE section names (e.g., `.text` -> `.abcz`) before mapping to bypass static heuristic scans.
- **String Obfuscation:** Internal signatures and logic are obfuscated.
- **Threadless Execution:** Resolves imports and handles relocations inside the target process without calling suspicious remote APIs.

### 🎛️ Premium User Interface
- **Native Rendering:** No heavy frameworks. Pure, lightweight, and blazing fast.
- **REDLINE Aesthetic:** Custom-drawn UI with pitch-black backgrounds, deep red borders, and custom elements.
- **Smart Memory:** Automatically saves the last used DLL path for seamless reuse.
- **Process Poller:** Automatically detects `cs2.exe` and waits for it to launch.

---

## 🛠️ Usage Instructions

1. **Disable Antivirus / Windows Defender**: Injectors modify game memory and are almost always falsely flagged by antiviruses as threats (False Positives). You must add an exclusion or disable your AV to use it.
2. Launch `REDLINE-Injector.exe` as **Administrator**.
3. Click **Browse** and select your x64 `.dll` cheat file.
4. Configure your stealth options (Erase Headers and Randomize Sections are recommended).
5. Launch Counter-Strike 2 (`cs2.exe`).
6. Click **INJECT**. The console will confirm when the mapping is complete.

---

## 💬 Community & Support

This tool is provided **100% Free of charge**. 
If you need help, want to download the latest updates, or are looking for premium CS2 cheats to use with this injector, join our Discord server!

---

## ⚠️ Disclaimer

This software is for **educational purposes only**. It is provided "as is", without warranty of any kind. 

The developers assume no liability and are not responsible for any misuse, account bans, game client instability, or damages caused by using this software. Use at your own risk.
