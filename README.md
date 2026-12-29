<div align="center">

# 🎵 SYMPHONY SOUNDBOARD
### **High-Performance Gaming Soundboard & Direct Hardware Mic Injector**

[![Rust](https://img.shields.io/badge/Rust-1.75%2B-orange?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-1.x-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)](https://tauri.app/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-UI-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Animated_Themes-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Audio DSP](https://img.shields.io/badge/Audio-VST2_%2B_IPC_RingBuffer-4ade80?style=for-the-badge)](#architecture)

<p align="center">
  <strong>Symphony Soundboard</strong> is a lightweight, ultra-low-latency desktop soundboard engineered specifically for gamers and streamers. Built with <strong>Rust</strong> and <strong>Tauri</strong>, it injects audio clips directly into your real hardware microphone stream using a custom lock-free Shared Memory IPC Ring Buffer and a native VST2 plugin—eliminating the need for clunky virtual audio cables.
</p>

</div>

---

## ✨ Key Features

### 🎙️ Direct Hardware Mic Injection (Zero Virtual Cables)
- **Native VST2 Audio Injector (`symphony-vst`):** Mixes soundboard audio directly into your physical microphone pipeline via Equalizer APO (`audiodg.exe`).
- **Lock-Free Shared Memory IPC:** Transfers 48kHz floating-point PCM audio samples between the Tauri host engine and the Windows audio service in real time with zero perceptible latency.
- **Dual Stream Playback:** Simultaneously hear your sound clips locally through your selected headphones/speakers while injecting them into your microphone for Discord and in-game voice chat.

### 🎮 Pro Gaming Controls & Global Hotkeys
- **Low-Level Global Input Hook:** Trigger sounds seamlessly while playing fullscreen games using keyboard keys, function keys (`F1`–`F12`), Numpad keys, or mouse buttons (`M2`, `M3`, `MB4`, `MB5`).
- **Multi-Key Combo Support:** Bind complex key combinations such as `ALT+1`, `CTRL+Q`, or `SHIFT+MB4` to avoid conflicts with in-game controls.
- **Instant Unbind:** Clear any hotkey in a fraction of a second via the dedicated `×` button, **Right-Click**, or pressing `Backspace` / `Delete`.
- **Auto Push-To-Talk (PTT) Hold:** Automatically simulates and holds down your in-game Push-To-Talk key while a sound clip is playing, and releases it the moment the clip ends.
- **Global Kill Switch & Quick Hotkey Mute:** Instantly stop all playing audio with a master kill switch (default `F9`) or temporarily mute all hotkeys from the top bar while typing in chat.

### 🗂️ Smart Templates & Scoped Profiles
- **Per-Game Templates:** Create dedicated categories for different games or moods (e.g., `R6`, `VALORANT`, `MEMES`).
- **Independent Scoped Settings:** The same sound card can have completely different hotkeys, volume levels, trim points, loop states, and border colors in each template without duplicating the audio file.
- **Template Rules:** Configure sound overlap (mix mode), template-specific PTT keys, and hotkey toggles per template.

### 🎚️ Built-In Audio Studio & Waveform Editor
- **Real-Time Waveform Visualization:** Automatically decodes and renders accurate SVG audio waveforms upon import.
- **Precision Trim Markers:** Drag interactive Start and End handles with a live animated playhead to trim out silence or isolate the exact punchline.
- **Built-In Microphone Recorder:** Record voice clips directly inside the app and automatically convert them into standard 16-bit PCM `.wav` files ready for instant injection.
- **Smooth Fade In / Out & Looping:** Prevent harsh audio clicks with smooth volume ramping and one-click repeat looping.

### 🎨 Dynamic Gaming UI & Library Management
- **Animated Flowing Themes:** Choose between *Neon Green*, *Electric Purple*, *Neon Blue*, *Crimson Red*, and *RGB Rainbow* with animated gradient borders and smooth micro-interactions.
- **Drag & Drop Workflow:** Drag audio files directly from Windows Explorer onto the `+` drop zone, and reorder sound cards on the grid via drag-and-drop.
- **Full Library Backup & Restore:** Export your entire library—including audio files, trim points, templates, and keybinds—into a single `.json` backup file and restore it anytime.
- **Background System Tray Execution:** Closing the window (`✕`) minimizes Symphony silently to the Windows System Tray so your hotkeys stay active with minimal RAM/CPU usage.

### 🔄 Signed Automatic Updates
- **Cryptographically Verified (Minisign):** Updates are signed during CI builds and verified against the embedded public key before installation.
- **Zero-Exposure Release Distribution:** Automated GitHub Actions workflow publishes signed installers and `latest.json` directly to the public [`iLotex/symphony-releases`](https://github.com/iLotex/symphony-releases) repository while keeping this source repository private.
- **In-App & Tray Checks:** Checks automatically or on demand from Settings and the System Tray menu (**Check for Updates**), preserving all local sounds and configurations.

---

<a id="architecture"></a>
## 🏗️ Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Desktop Core** | **Rust + Tauri** | Window management, System Tray, native file I/O, updater integration, and Win32 global hotkey listener (`user32.dll`). |
| **Audio Decoder** | **Rodio + CPAL** | Decodes `MP3`, `WAV`, `OGG`, `M4A`, and `FLAC` streams and resamples them to 48,000 Hz mono `f32` PCM. |
| **IPC Transport** | **Win32 File Mapping** | Lock-free atomic ring buffer (`262,144` samples) in `C:\Users\Public` bridging the app and `audiodg.exe`. |
| **Mic Injector** | **Rust VST 2.4 (`cdylib`)** | Real-time audio effect plugin loaded by Equalizer APO to sum clean mic input with injected soundboard samples. |
| **Frontend UI** | **HTML5 / CSS3 / Vanilla JS** | Responsive grid, Web Audio API waveform analyzer, `IndexedDB` persistent storage, and animated themes. |
| **CI/CD & Updates** | **GitHub Actions + Minisign** | Automated Windows build, VST bundling, artifact signing, `latest.json` generation, and release publishing. |

---

## 📂 Project Structure

```text
Tactical_Soundboard/
├── .github/
│   └── workflows/
│       └── build.yml           # Windows CI build, VST bundling, Minisign signing & release publishing
├── index.html                  # Main application UI & modal layouts
├── style.css                   # Animated themes, responsive grid, and component styling
├── script.js                   # Frontend controller, IndexedDB storage, Web Audio DSP & update checks
├── src-tauri/                  # Rust Desktop Backend
│   ├── Cargo.toml              # Rust dependencies (tauri, cpal, rodio, base64, serde)
│   ├── tauri.conf.json         # Window configuration, permissions, updater endpoint/pubkey & bundler settings
│   └── src/
│       ├── main.rs             # Tauri commands, System Tray, Win32 global hotkey & PTT hooks
│       ├── audio_engine.rs     # Audio decoding, resampling, APO config linker, IPC producer
│       └── ipc_memory.rs       # Shared Memory Ring Buffer implementation
└── symphony-vst/               # Native VST2 Microphone Injector Plugin
    ├── Cargo.toml              # VST2 plugin crate configuration
    └── src/
        ├── lib.rs              # Real-time VST audio processing & sample injection
        └── ipc_memory.rs       # Shared Memory consumer for audiodg.exe
```

---

## 🚀 Installation & Release Workflow

### Requirements
- **OS:** Windows 10 / 11 (64-bit)
- **Mic Injection:** Equalizer APO installed for linking the VST2 mic injector plugin

### First-Time Installation
- Download and run the **`.msi` installer** (`Symphony-Soundboard-vX.Y.Z-x64.msi`) from [iLotex/symphony-releases](https://github.com/iLotex/symphony-releases/releases/latest) so automatic in-app updates work properly.

### Publishing a New Release
1. Configure repository secrets under **Settings → Secrets and variables → Actions**:
   - `RELEASES_REPO_TOKEN` (fine-grained token with `Contents: Read and write` scoped to `iLotex/symphony-releases`)
   - `TAURI_PRIVATE_KEY` (private Minisign signing key)
   - `TAURI_KEY_PASSWORD` (optional, only if the signing key is password-protected)
2. Bump the version number in both `src-tauri/tauri.conf.json` and `src-tauri/Cargo.toml`.
3. Commit and push to `main` — GitHub Actions builds, signs, generates `latest.json`, and publishes the release automatically.
