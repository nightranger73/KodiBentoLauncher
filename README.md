## WARNING: Experimental port of PlayOnTV

# Bento Launcher for Kodi (Script + Matching Skin) — v0.1.0

**Bento Launcher** turns Kodi into a modern, tile-based 10-foot TV dashboard (**Bento Grid**) designed for comfortable couch navigation with a **TV remote (HDMI-CEC or IR)**, **gamepad**, or **keyboard**.

This release includes two complementary Kodi packages built to work seamlessly together:

1. **Bento Launcher (`script.bentolauncher-0.1.0.zip`)** — the customizable tile launcher for launching Kodi sections, Kodi add-ons, desktop applications, PC games, and fullscreen streaming web apps (PWAs) from one unified grid.
2. **Bento Launcher Skin (`skin.bentolauncher-0.1.0.zip`)** — the matching dark minimalist Kodi skin that brings the same wallpaper, dimming scrim, accent focus color, and 10-foot clarity to every screen in Kodi.

---

## Script Features (`script.bentolauncher`)

- **Resizable Bento Grid**: Organize tiles in `1×1`, `2×1`, `1×2`, or `2×2` sizes without image stretching, with per-tile choice between full-bleed cover art or centered logo fit (no crop).
- **Couch-Friendly Management**: Open the context menu (`Menu` / `C` / right-click) to reorder tiles with the D-pad, move tiles across category tabs, resize, rename, or group items into subfolders.
- **Built-in Kodi Category**: Instant access to *Movies*, *TV Shows*, *Live TV*, *Music*, *Favourites*, *Games*, *Add-ons*, and *Settings*, plus automatic detection of your installed Kodi add-ons.
- **External Apps, Games & Streaming Web Apps (PWAs)**: Automatically discovers installed desktop apps alphabetically (including `~/.local/share/applications`, Flatpak, Snap, Steam, RetroArch, VLC) with quick search/filter. For web apps (Netflix, YouTube, Prime Video, Disney+, etc.), choose your preferred browser and whether to launch with an **Isolated Profile** (dedicated TV window & cookies) or your **Shared Browser Profile** (existing logins). Kodi automatically pauses playback and suspends system audio while external apps run, restoring everything when you return.
- **Live Cover & Logo Search**: Searches `"<tile name> logo"` on Google Images, Steam Store, and Apple App Store with live visual previews before applying artwork.
- **First-Run System Check**: Detects your operating system on first launch and informs you if optional external typing tools are recommended.

---

## Skin Features (`skin.bentolauncher`)

- **Unified Visual Identity**: Shares the same dark obsidian palette, wallpaper dimming scrim, and focus accent color across all of Kodi.
- **Quick-Access Home Hub**: Clean top category bar, icon-backed Quick Launch cards (including direct launch into *Bento Launcher*), and a Recently Added Movies showcase.
- **Estuary-Style Playback & Live TV Controls**: Full icon-based Video & Live TV OSD (Play/Pause, Stop, Rewind/Fast Forward, Previous/Next or Channel +/-, Live TV Record, quick channel zapper, EPG guide, subtitles, audio, video settings, and info) plus dedicated Live TV Channels, EPG Guide, Recordings, and Timers views.
- **Full Add-on & Settings Management**: Includes *My Add-ons*, *Install from Repository*, *Install from ZIP*, *Available Updates*, *Search*, complete Add-on Info controls (Install, Uninstall, Update, Enable/Disable, Configure), and full Add-on Settings support.
- **Redesigned Virtual Keyboard & Pointer**: High-contrast 10-foot Kodi keyboard with full D-pad navigation and crisp transparent arrow mouse cursors.

---

## Kodi Compatibility & Installation

Compatible with **Kodi 19 (Matrix)**, **Kodi 20 (Nexus)**, and **Kodi 21 (Omega)**.

### How to Install

1. Download both ZIP archives from this repository:
   - `script.bentolauncher-0.1.0.zip` (Bento Launcher script add-on)
   - `skin.bentolauncher-0.1.0.zip` (Matching Kodi skin)
2. Open Kodi and go to **Settings → Add-ons → Install from zip file**.
   *(If prompted for the first time, enable "Unknown sources" in Kodi system settings).*
3. Install `script.bentolauncher-0.1.0.zip` first.
4. Install `skin.bentolauncher-0.1.0.zip` next and select **Yes** when Kodi asks to switch to the new skin.
5. Open **Bento Launcher** from the Home screen (or enable auto-start in Bento Launcher add-on settings to boot directly into the Bento grid when Kodi starts).

---

## Couch Controls

| Action | TV Remote / Keyboard | Gamepad |
|---|---|---|
| Move between tiles | Arrow keys | D-Pad / Left Stick |
| Launch tile / Confirm | `OK` / `Enter` | `A` (Xbox) / `✕` (PlayStation) |
| Context menu (Reorder, Resize, Cover, Edit) | `Menu` / `C` / Right-click | `Start` / `Y` (or Kodi Menu button) |
| Switch category tab | `Channel -` / `Channel +` / `PgUp` / `PgDn` | `LB` / `RB` |
| Go back / Kodi Home | `Back` / `Esc` | `B` (Xbox) / `○` (PlayStation) |

---

## Platform Support & Limitations

All built-in Kodi features (Bento grid, skin, Kodi libraries, Live TV, Kodi add-ons, and cover search) work across supported Kodi platforms. Differences mainly apply to launching **external desktop apps**, **web browsers**, and **external gamepad/virtual keyboard control**:

| Platform | Skin & Kodi Features | External Apps & PWA Browsers | External Virtual Keyboard | AntiMicroX (Gamepad in External Apps) | Notes & Key Limitations |
|---|---|---|---|---|---|
| **Windows 10 / 11** | Full | Full | Built-in (`TabTip.exe`) + LAN Mobile | Full | Simplest all-in-one HTPC setup; Windows Touch Keyboard is built in. |
| **Linux Desktop (X11)** *(Ubuntu, Mint, Debian, Arch, Fedora)* | Full | Full | Full (`Onboard` + `xdotool`) + LAN Mobile | Full | Full support for both floating on-screen keyboard and Kodi auto-paste bridge. |
| **Linux Desktop (Wayland)** *(Modern Ubuntu, Fedora, KDE/GNOME)* | Full | Full | Partial (`Maliit` / `Squeekboard` / `wvkbd`) + LAN Mobile | Supported (requires `uinput` permissions) | Wayland restricts cross-window key injection by design; the built-in **LAN Mobile Web Keyboard** is the most reliable option. |
| **Raspberry Pi OS (Desktop)** *(Pi 4 / Pi 5)* | Full | Supported (hardware dependent) | Partial (`wvkbd` / `Squeekboard` on Wayland, `Onboard` on X11) + LAN Mobile | Supported | Recommended on Raspberry Pi 4 (4+ GB) or Pi 5. Modern web browsers and DRM streaming are slow on Pi 3 / Zero. |
| **LibreELEC / CoreELEC / OSMC** | Full | **Not supported** *(Kodi-only OS)* | Not needed (Kodi-only) | **Not supported** | Minimal appliance distributions without a desktop environment cannot launch native desktop apps or PC browsers. Ideal for using Bento Launcher with Kodi libraries, Live TV/IPTV, and Kodi add-ons. |
| **Android TV / Fire TV / Google TV** | Full | **Limited** *(Kodi add-ons only / Android sandboxing)* | Handled by Android TV | **Not supported** | Android security restrictions prevent launching desktop binaries or AntiMicroX. |
| **macOS** | Full | Supported | LAN Mobile (recommended) | Limited | Launching macOS apps and browsers works, but external keyboard and gamepad automation require manual Accessibility permissions. |

---

## Optional External Tools (Why They Help & Where to Get Them)

If you use Bento Launcher **only for Kodi libraries, Live TV, and Kodi add-ons**, **you do not need to install anything else**.

If you run Kodi on a **Windows or Linux HTPC** and also launch **streaming websites (Netflix, Prime Video, Disney+, YouTube)**, **PC games**, or **desktop apps**, the following optional tools make the experience seamless from the couch:

---

### 1. External Virtual Keyboard (Typing inside Browsers & External Apps)

**Why you may need it:**
Inside Kodi, you can type effortlessly using Kodi's built-in on-screen keyboard. However, once an external browser or desktop app is in front (for example, signing into Netflix or searching on YouTube), Kodi's internal keyboard cannot float on top of another OS window.

Bento Launcher offers **3 selectable modes** in the add-on settings:

1. **Floating System Keyboard (Recommended):** Opens a native OS on-screen keyboard over your browser without hiding what you are watching.
   - **Windows 10/11:** Already built in (`TabTip.exe`) — **nothing to install**.
   - **Linux (X11) — Onboard:**
     - Project page: <https://github.com/onboard-osk/onboard>
     - Quick install (Ubuntu / Debian / Mint / Raspberry Pi X11):
       ```bash
       sudo apt install onboard
       ```
   - **Linux (Wayland / KDE / GNOME / Raspberry Pi OS Bookworm):**
     - **Maliit Keyboard** (great for KDE Plasma): <https://maliit.github.io/> (`sudo apt install maliit-keyboard`)
     - **Squeekboard** (great for GNOME / Phosh): <https://gitlab.gnome.org/World/Phosh/squeekboard> (`sudo apt install squeekboard`)
     - **wvkbd** (lightweight for Wayland/wlroots): <https://github.com/jjsullivan5196/wvkbd>
2. **Kodi Keyboard Bridge (with Auto-Paste):** Briefly brings up Kodi's native keyboard (ideal for HDMI-CEC TV remotes) and automatically pastes your text into the external browser field.
   - **Windows:** Works out of the box with no extra software.
   - **Linux (X11):** Requires `xdotool` and `xclip`:
     - `xdotool` project page: <https://github.com/jordansissel/xdotool>
     - Quick install:
       ```bash
       sudo apt install xdotool xclip
       ```
   - **Linux (Wayland):** Requires `ydotool` and `wl-clipboard`:
     - `ydotool` project page: <https://github.com/ReimuNotMoe/ydotool>
     - Quick install:
       ```bash
       sudo apt install ydotool wl-clipboard
       ```
3. **LAN Mobile Web Keyboard (Zero Installs — Works Everywhere):**
   - Requires no extra software on your HTPC. Simply open the local URL shown by Bento Launcher on any phone connected to the same Wi-Fi network to type text and passwords straight onto your TV without covering the screen.

---

### 2. AntiMicroX (Using a Gamepad inside Browsers & External Apps)

**Why you may need it:**
Kodi supports Xbox, PlayStation, and generic controllers natively, but **web browsers** (streaming sites like Netflix, Prime Video, or YouTube) and many desktop apps **do not respond to gamepads**.

**AntiMicroX** runs quietly in the background while a PWA or external app is open and turns your gamepad into a couch remote:
- Left stick moves the mouse cursor and navigates pages.
- Face buttons act as click, Enter, Space (Play/Pause), and Back.
- A shortcut combo (e.g. Guide button → `Alt+F4`) closes the browser cleanly and returns straight to Bento Launcher in Kodi.
- A dedicated button (e.g. `L3` click) triggers the external virtual keyboard whenever you need to type.

**Download & Install AntiMicroX:**
- **Windows (Installer & Portable) and Linux AppImage:**
  <https://github.com/AntiMicroX/antimicrox/releases>
- **Linux (Ubuntu / Debian / Mint / Raspberry Pi OS):**
  ```bash
  sudo apt install antimicrox
  ```
- **Linux (Universal Flatpak):**
  <https://flathub.org/apps/io.github.antimicrox.antimicrox>

---

### 3. Web Browser for Streaming Web Apps / PWAs (Optional)

**Why you may need it:**
When you add Web App (PWA) tiles for YouTube, Netflix, Prime Video, Disney+, or Plex Web, Bento Launcher opens them in **fullscreen kiosk/app window mode** (no address bar or tabs) using your chosen browser, with either an **Isolated Profile** or your **Shared Browser Profile**:

- **Google Chrome** (recommended on Windows/Linux for Widevine DRM streaming): <https://www.google.com/chrome/>
- **Chromium** (lightweight option on Linux / Raspberry Pi): <https://www.chromium.org/getting-involved/download-chromium/> (`sudo apt install chromium` or `chromium-browser`)
- **Microsoft Edge** (pre-installed on Windows 10/11): <https://www.microsoft.com/edge>
- **Brave Browser**: <https://brave.com/download/>
- **Mozilla Firefox**: <https://www.mozilla.org/firefox/>

---

## Quick Troubleshooting

- **Live TV shows no channels:** Enable a PVR/IPTV client add-on in Kodi (*Settings → Add-ons → Install from repository → PVR clients*, such as *PVR IPTV Simple Client*). If none is enabled, Bento Launcher automatically opens the PVR Clients browser for you.
- **No sound in external apps launched from Kodi:** Make sure *"Suspend Kodi Audio Engine during external apps"* is enabled in Bento Launcher's add-on settings.
- **A logo looks cropped on a rectangular tile:** Open the context menu on that tile and choose **Image Fit: Keep Logo (No Crop)** to center the full logo without cropping.
- **External apps or OS keyboards do not launch on LibreELEC / Android TV:** This is a platform limitation (see the compatibility table above); use Bento Launcher with Kodi libraries, Kodi add-ons, and Live TV.
