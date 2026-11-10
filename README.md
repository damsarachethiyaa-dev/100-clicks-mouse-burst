<div align="center">

  <a href="https://github.com/damsarachethiyaa-dev/100-clicks-mouse-burst">
    <img src="app_icon.png" width="112" alt="100-Clicks Mouse Burst icon" />
  </a>

  # 100-Clicks Mouse Burst

  ### Desktop App — Windows 10 & 11

  **One click in. One hundred clicks out.**  
  *Hardware-speed mouse multiplier with a 60 FPS particle test arena • hotkeys • emergency stop.*

  <br />

  <p>
    <a href="https://github.com/damsarachethiyaa-dev/100-clicks-mouse-burst/raw/main/100ClicksBurst.exe"><img src="https://img.shields.io/badge/DOWNLOAD-100CLICKSBURST.EXE-ffd600?style=for-the-badge&labelColor=23272e&logo=windows&logoColor=white" alt="DOWNLOAD 100CLICKSBURST.EXE" /></a>
    &nbsp;
    <a href="https://github.com/damsarachethiyaa-dev/100-clicks-mouse-burst/releases/latest"><img src="https://img.shields.io/badge/RELEASE-V1.0.0-00e676?style=for-the-badge&labelColor=23272e&logo=github&logoColor=white" alt="RELEASE V1.0.0" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/PLATFORM-WINDOWS_10_%7C_11-0078D6?style=for-the-badge&labelColor=23272e&logo=windows&logoColor=white" alt="PLATFORM WINDOWS 10 | 11" />
    &nbsp;
    <img src="https://img.shields.io/badge/PYTHON-3.10+-3776AB?style=for-the-badge&labelColor=23272e&logo=python&logoColor=white" alt="PYTHON 3.10+" />
    &nbsp;
    <img src="https://img.shields.io/badge/GUI-CUSTOMTKINTER-00f0ff?style=for-the-badge&labelColor=23272e" alt="GUI CUSTOMTKINTER" />
    &nbsp;
    <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-ff6d00?style=for-the-badge&labelColor=23272e" alt="LICENSE MIT" /></a>
  </p>

  <p>
    <a href="https://github.com/damsarachethiyaa-dev/100-clicks-mouse-burst/releases">
      <img src="https://img.shields.io/github/downloads/damsarachethiyaa-dev/100-clicks-mouse-burst/total?style=for-the-badge&logo=github&logoColor=white&label=TOTAL%20DOWNLOADS&labelColor=23272e&color=00e676" alt="Total downloads" />
    </a>
  </p>

  <p>
    <img src="docs/readme-stats.svg" width="606" alt="100 clicks per press, 1 millisecond timer precision, F8 F6 and Escape hotkeys" />
  </p>


</div>

<br />

---

## 🌟 Highlights & Features

- **🚀 1 Click = 100 Clicks**: Instantly fires 100 rapid synthetic clicks at hardware speed on physical mouse press or hotkey.
- **🎨 Cyber Elite Dark UI**: Built with CustomTkinter featuring glowing neon elements, high-contrast text, and Windows 11 Fluent styling.
- **🎆 60 FPS Particle Physics Arena**: An interactive testing zone inside the app with neon spark explosions, expanding shockwave rings, and live CPS measurement.
- **⚡ 1ms Precision Multimedia Engine**: Powered by `winmm.timeBeginPeriod(1)` and native Win32 `mouse_event` for ultra-consistent click registration in games (Roblox, Minecraft, Unity, Unreal Engine, clicker games).
- **🖱️ Multi-Button Targeting**: Easily switch between **Right Click** (Default), **Left Click**, or **Middle Click**.
- **🎛️ Click Presets & Speed Slider**: Quick-select presets (`50`, `100`, `250`, `500`, `1000`) and customizable delay down to 1ms (350+ CPS).
- **🛑 Safety & Anti-Runaway Debounce**: Automatic physical button release detection prevents unwanted infinite click loops.
- **📦 Zero-Install Standalone Executable**: Pre-compiled single `.exe` with embedded icon included.

---

## ⌨️ Global Shortcuts & Hotkeys

| Shortcut | Function | Description |
|---|---|---|
| **`Right Click`** | **Burst Trigger** | Fires 100 rapid clicks automatically *(configurable to Left or Middle click)* |
| **`F8`** | **Instant Burst** | Fires 100 clicks right at your current cursor without clicking your mouse |
| **`F6`** | **Toggle Active / Pause** | Instantly enable or disable burst mode (with audio chime confirmation) |
| **`ESC`** | **Emergency Stop** | Immediately halts any active click stream and pauses the engine |

---

## 🚀 Quick Start (No Python Required)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/damsarachethiyaa-dev/100-clicks-mouse-burst.git
   cd 100-clicks-mouse-burst
   ```
2. Run the standalone executable:
   * Double-click [**`100ClicksBurst.exe`**](100ClicksBurst.exe)
   * *(Optional: Double-click [**`Run_As_Administrator.bat`**](Run_As_Administrator.bat) if using inside games with elevated anti-cheat like Roblox or Minecraft).*

---

## 🛠️ Running from Source

Requirements: Python 3.10+ on Windows.

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Launch the application:
   ```bash
   python burst_clicker.py
   ```
3. To rebuild the standalone `.exe`:
   ```bash
   python -m PyInstaller --onefile --noconsole --icon=app_icon.ico --collect-all customtkinter --name="100ClicksBurst" burst_clicker.py
   ```

---

## 📂 Project Structure

```
├── 100ClicksBurst.exe      # Compiled standalone Windows executable (Ready to run)
├── burst_clicker.py        # Main Python source code with CustomTkinter & Canvas engine
├── burst_clicker.ahk       # Alternative AutoHotkey script (v1/v2 compatible)
├── app_icon.ico            # High-resolution multi-size Windows icon
├── app_icon.png            # PNG logo asset
├── test_clicks.html        # Interactive browser click test page
├── Start_100Clicks.bat     # One-click Windows batch launcher
├── Run_As_Administrator.bat# Elevated launcher for protected games
├── requirements.txt        # Python package dependencies
├── .gitignore              # Git ignore rules
├── LICENSE                 # MIT License
└── README.md               # Documentation
```

---

## 🧪 Browser Testing Arena

Open [**`test_clicks.html`**](test_clicks.html) in any web browser to test your click bursts with live counters and CPS gauges!

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
