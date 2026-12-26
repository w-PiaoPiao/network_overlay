# Network Status Overlay

> [简体中文](README.zh-CN.md) · English

A tiny always-on-top floating window that shows your **live network status** at a glance —
WiFi SSID + signal strength, or wired/other connections. Designed to stay out of the way
while gaming, watching fullscreen video, or running any fullscreen app.

## Features

- **📶 Live network status** — shows the WiFi SSID + signal strength first, falls back to Ethernet/other connections
- **🔓 Drag mode** — unlocked: left-drag the window anywhere; the border highlights while dragging
- **🔒 Lock mode** — locked: position fixed and the window is *truly click-through* (clicks pass to the app below; the 🔒 stays clickable to unlock)
- **🖥 System tray icon** — dot color reflects the network state; left-click toggles lock, right-click opens the full menu (the reliable entry after lock-through)
- **🔅 Adjustable opacity** — via right-click menu or mouse wheel (20% ~ 100%)
- **🔤 Adjustable font size** — 9px ~ 16px; the signal icon scales with it
- **⏱ Auto refresh** — 1 / 2 / 3 / 5 / 10 s intervals (default: 1 s)
- **💾 Remembers everything** — position and all settings are atomically saved to `overlay_config.json` (with automatic `.bak` fallback)
- **📝 Diagnostic log** — exceptions/crashes go to `overlay_log.txt`, openable from the menu
- **☑ Start with Windows** — built-in, via registry (no admin, no shortcut juggling)
- **💬 Hover tooltip** — connection type, signal, lock state, refresh interval
- **🌐 Multilingual UI** — 简体中文 / 繁體中文 / English; switch instantly from **「🌐 Language」** in the right-click menu (persisted, no restart needed)
- **🚫 Single instance** — never starts twice

## Quick Start

- Windows 10 / 11, Python 3.7+ (bundled tkinter), **zero third-party dependencies**.
- **Option A**: double-click `network_overlay.pyw` (no console window).
- **Option B**: double-click `启动悬浮窗.bat`.
- **Option C** (silent): double-click `启动悬浮窗(静默).vbs`.

**Start with Windows**: right-click the overlay → menu → tick **「☑ Start with Windows」**
(HKCU registry via `winreg`, no admin rights needed).

## Usage

| Action | Effect |
|--------|--------|
| Right-click overlay | Open the settings menu |
| Left-drag (🔓 unlocked) | Move the window (border highlights) |
| Click 🔒 | Toggle lock / unlock |
| Click ✕ | Confirm-quit menu (prevents accidental exit) |
| Mouse wheel | Adjust opacity |
| Hover overlay | Show details (type / signal / lock / interval) |
| Left-click tray icon | Toggle lock / unlock |
| Right-click tray icon | Tray menu: **「Quit」** on top + full settings entry |

> When locked, the window is fully click-through — use the **system tray icon** to unlock or quit.
> A one-time hint bubble appears on first launch.

## Right-click Menu

- **Toggle Lock / Unlock** — click-through when locked
- **Opacity** — 50% / 65% / 75% / 85% / 95% (radio marks the current value)
- **Font Size** — 9px ~ 16px (radio marks the current value)
- **Refresh Interval** — 1 / 2 / 3 / 5 / 10 seconds
- **Refresh Now** — force refresh
- **Manage WiFi Categories** — classify remembered WiFi networks
- **Open Diagnostic Log** — view `overlay_log.txt` with the default editor
- **Start with Windows** — checkbox, one-click toggle
- **Language** — 简体中文 / 繁體中文 / English; applies instantly and is saved
- **Reset Position** — back to the top-right corner
- **Quit**

## Status Colors

- 🟢 Green — WiFi connected and in the "green" category
- 🔴 Red — newly connected WiFi (default) or in the "red" category
- ⚪ Gray — wired / other connection
- Gray text + red ✕ icon — no network (distinct from the red text of red-category WiFi)

## WiFi Category Manager

Every WiFi starts as **red**. Right-click → **「Manage WiFi Categories」**:

- ✔ tick — set to the green category (shown green when connected)
- ✖ untick — back to red
- 🗑 delete — remove the record
- Changes apply and save immediately; the currently connected network is highlighted with a green dot
- `Escape` / `Return` closes the window

## Files

```
network_overlay.pyw        # main program (single file, zero dependencies)
启动悬浮窗.bat              # batch launcher
启动悬浮窗(静默).vbs         # silent launcher (recommended for autostart)
overlay_config.json        # settings (auto-generated)
overlay_log.txt            # diagnostics (auto-generated, rotated at 512 KB)
```

## Troubleshooting

- **No overlay after boot?** Check the system tray dot first — the app is probably already running (the slim translucent bar in the top-right corner is easy to miss).
- **"Already running" but no lock file?** Normal. Single-instance detection relies on a Windows named mutex (`Global\NetworkOverlay_SingleInstance`); `.overlay.lock` is only a PID helper and is removed on a successful launch.
- **Black block / no text?** Restart via tray → Quit, then launch again (a legacy layered-window rendering glitch was fixed in v1.2.1).
- **Want to self-diagnose?** Open the diagnostic log from the menu; every clean exit writes a "normal exit" line — its absence means a crash or forced kill.
- **Overlay gone after unplugging a monitor?** Since v1.3.0 it auto-repositions itself within the visible screen every second.

## Version History

- **v1.4.0** — Multilingual UI: 简体中文 / 繁體中文 / English with instant language switching (menu → 「🌐 Language」), fonts follow the language, settings persisted in `overlay_config.json`.
- **v1.3.0** — Robustness pack: atomic config saves with `.bak` fallback, diagnostic logs, monitor hot-plug auto-repositioning, debounced opacity saves.
- **v1.2.x** — Tray-menu improvements; fixed the black-block rendering issue in lock mode; selective click-through (🔒 stays clickable).

---

## License

This project is licensed under the [MITNC-1.1 (MIT + No Capture License)](LICENSE) — see [LICENSE](LICENSE).

Copyright (c) 2026 w-PiaoPiao
