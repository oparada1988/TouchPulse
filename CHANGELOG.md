# Changelog

All notable changes and release milestones for **TouchPulse** will be documented in this file.

---

## [1.0.0] - 2026-08-29 (Initial Public Release)

Following two full weeks of continuous daily driving and rigorous performance testing, **TouchPulse** is officially released to the StreamController Store!

### 🌟 Modular Canvas Architecture
- **Three Independent Canvas Sections**: Full-width 800x100 Touch Bar divided into **Section A** (Left, 200px), **Section B** (Center, 400px), and **Section C** (Right, 200px).
- **Flexible Slot Layouts**:
  - **Full Slot (100px)**: Dedicated full-height single widget display for rich visualizations and graphs.
  - **Split Slot (50px Top / 50px Bottom)**: Stack two independent widgets per section, allowing up to 6 concurrent live widgets across the touch strip.
- **Custom Background Wallpapers**: Support for custom PNG/JPG background images scaled cleanly across the entire 800x100 touch strip.

### 📊 9 Integrated Widget Engines
1. **Media Player (`media`)**:
   - MPRIS2 media player integration (auto-detect active player or target Spotify, VLC, Firefox, Chrome, etc.).
   - Dual animated audio visualizers: **Wave Stepped Bars** and **Wave Curves**.
   - Visualizer styling options: StreamController Accent Color, Custom Solid Color, or Dynamic 3-Color Gradients.
   - Album artwork extraction and background caching.
   - Full typography customization for song title and artist labels with stroke outlines.
2. **CPU Monitor (`cpu`)**:
   - Real-time processor utilization percentage, active process count, and live scrolling utilization graph.
3. **RAM Usage Monitor (`ram`)**:
   - Memory usage percentage, Used / Total GB mode, and live memory graph.
4. **Disk Usage Monitor (`disk`)**:
   - Custom mount point and directory monitoring (`/`, `/home`, external drives) with partition name, GB used/free, and progress bar mode.
5. **Network Activity Monitor (`net`)**:
   - Upload (TX) and Download (RX) throughput monitoring with selectable units (KB/s, MB/s, Kbit/s, Mbit/s) and live traffic graph.
6. **Live Weather (`weather`)**:
   - Current temperature, WMO weather condition icons, and location reporting via Open-Meteo API with configurable refresh intervals and Fahrenheit/Celsius units.
7. **World Clock (`worldclock`)**:
   - Real-time multi-timezone clocks with Digital and round Analog clock face view modes, time offset badges (+/- hours, Tomorrow/Yesterday), and IANA timezone resolution.
8. **Stacked Date & Time (`stacked`)**:
   - Dual-line compact date and clock display for full-height section slots.
9. **Time & Date (`time`, `date`)**:
   - Standalone digital clock and date widgets with comprehensive format strings (12h/24h, optional seconds, custom GTK font picker, text fill, and stroke outline thickness).

### 🎛️ Stream Deck + Rotary Dial & Touch Controls
- **Hardware Dial Mapping**:
  - **Dial 1 (Section A)**: Turn/click controls for left section widget; double-click toggles focus between Top and Bottom split sub-sections.
  - **Dial 2 & Dial 3 (Section B)**:
    - In Full Mode: Dial 2 controls Track Skip (Prev/Next) & Play/Pause; Dial 3 controls Volume & Mute with on-screen Touch Bar Volume HUD overlay.
    - In Split Mode: Dial 2 controls Top widget; Dial 3 controls Bottom widget; double-click toggles sub-section focus.
  - **Dial 4 (Section C)**: Turn/click controls for right section widget; double-click toggles sub-section focus.
- **Interactive LCD Touch Screen**: Direct tap to Play/Pause media player, tap Date to launch desktop Calendar application, or tap Weather to trigger refresh.
- **Settings Dial Highlighting**: Opening section settings in StreamController preferences visually highlights the mapped physical dials on the device.

### ⚡ Performance, Low Overhead & Power Efficiency
- **Paced Frame Loop**: Default 18 FPS (~55ms interval) animation loop preventing USB buffer saturation and screen tearing on the Stream Deck + LCD (configurable to 30 FPS in plugin preferences).
- **Adaptive Visualizer Sleep**: Visualizer animation loop pauses automatically when media is stopped or disconnected to conserve CPU cycles.
- **Screen Lock Detection**: Automatically detects system lock events via DBus / Logind and blanks the LCD to prevent burn-in and save power.

### 🌐 Internationalization
- Full localization support for English (`en_US`) and German (`de_DE`).
