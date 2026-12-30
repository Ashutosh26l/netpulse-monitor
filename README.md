<div align="center">

<img src="build/icon.png" alt="NetPulse Monitor" width="96" height="96" />

<h1>NetPulse Monitor</h1>

<p><strong>All-in-One Windows Internet Speed Test, Per-App Network Data Monitor &amp; Firewall Guard</strong></p>

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Platform: Windows 10/11 (x64)" />
  <a href="https://github.com/ashutosh26l/netpulse-monitor/releases/latest">
    <img src="https://img.shields.io/github/v/release/ashutosh26l/netpulse-monitor?style=flat-square&color=0ea5e9" alt="Latest Release" />
  </a>
  <a href="https://github.com/ashutosh26l/netpulse-monitor/releases">
    <img src="https://img.shields.io/github/downloads/ashutosh26l/netpulse-monitor/total?style=flat-square&color=10b981" alt="Total Downloads" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-f59e0b?style=flat-square" alt="License: All Rights Reserved" />
  </a>
</p>

<p>
  <a href="#-download--installation">Download</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-interface-screenshots">Screenshots</a> •
  <a href="#%EF%B8%8F-tech-stack">Tech Stack</a> •
  <a href="#%EF%B8%8F-architecture">Architecture</a> •
  <a href="#-privacy--local-first-design">Privacy</a> •
  <a href="#-bug-reports--feature-requests">Support</a>
</p>

<p>
  <a href="https://github.com/ashutosh26l/netpulse-monitor/releases/latest">
    <img src="https://img.shields.io/badge/Download%20for%20Windows-v1.0.0-0ea5e9?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" />
  </a>
</p>

<br />

<img src="docs/screenshots/dashboard.png" alt="NetPulse Monitor Dashboard" width="100%" />

</div>

---

## ✨ Key Features

- **Real-Time Per-App ETW Monitoring** — Tracks live IPv4/IPv6 TCP &amp; UDP traffic for every running application using Windows Kernel Event Tracing (`Microsoft-Windows-Kernel-Network`) via a lightweight native C# `.NET 8` sidecar.
- **Timeframes, Search &amp; Sorting** — Explore your bandwidth usage across **Today (Hourly)**, **This Week**, **This Month**, and **Custom Date Ranges** with instant search and sorting by total, download, or upload usage.
- **Network Profiles &amp; Custom Data Caps** — Automatically separates usage by **Wi-Fi SSID** and **Ethernet adapter**. Set daily or monthly data caps per profile with progress bars and deduplicated Windows toast alerts at **80%** and **100%**.
- **Background "Data Hog" Spike Alerts** — Get notified immediately when any background or minimized app unexpectedly consumes heavy data (configurable threshold; default `200 MB` in `5 minutes`).
- **Built-in Cloudflare Speed Test &amp; ISP Health Log** — Measure **Download (Mbps)**, **Upload (Mbps)**, **Ping (ms)**, and **Jitter (ms)** on demand, or enable the idle-only background scheduler to track ISP reliability and latency spikes over time.
- **One-Click Windows Defender Firewall App Blocker** — Block or unblock internet access for any app directly from the usage table using Windows Defender Firewall rules with single-prompt UAC elevation.
- **Translucent Floating Mini-Pill Overlay** — Keep a sleek, draggable, always-on-top live speed pill on your desktop. Automatically hides when you open fullscreen apps or games.
- **System Tray, Startup &amp; Data Export** — Minimize-to-tray on close with quick actions (*Open Dashboard*, *Run Quick Speed Test*, *Pause/Resume Tracking*, *Quit Completely*), optional **Launch on Windows Startup** (`--minimized`), RFC-4180 **CSV / JSON** export, and transactional history reset.

---

## 📸 Interface Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/dashboard.png" alt="Dashboard — Live Traffic & Per-App Usage" width="100%" />
      <br />
      <sub><strong>Dashboard</strong> — Live throughput, usage charts, per-app table &amp; firewall toggle</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/speedtest.png" alt="Speed Test — Cloudflare Gauge & ISP Health" width="100%" />
      <br />
      <sub><strong>Speed Test</strong> — Cloudflare gauge (Download, Upload, Ping, Jitter) &amp; ISP history</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/profiles.png" alt="Network Profiles & Data Caps" width="100%" />
      <br />
      <sub><strong>Network Profiles</strong> — Wi-Fi SSID / Ethernet separation &amp; custom data caps</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/settings.png" alt="Settings, Alerts & Data Export" width="100%" />
      <br />
      <sub><strong>Settings &amp; Export</strong> — Startup, tray, overlay, spike alerts &amp; CSV/JSON export</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="docs/screenshots/overlay.png" alt="Floating Mini-Pill Overlay" width="380" />
  <br />
  <sub><strong>Floating Mini-Pill Overlay</strong> — Always-on-top translucent speed monitor with fullscreen auto-hide</sub>
</div>

---

## 🛠️ Tech Stack

### Desktop &amp; UI
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![React 19](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=for-the-badge&logo=chartdotjs&logoColor=white)

### Native Windows Sidecar
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Kernel ETW](https://img.shields.io/badge/Windows%20Kernel%20ETW-0078D6?style=for-the-badge&logo=windows&logoColor=white)

### Storage &amp; Packaging
![SQLite](https://img.shields.io/badge/SQLite%20(better--sqlite3)-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Electron Builder](https://img.shields.io/badge/Electron%20Builder-2B2E3A?style=for-the-badge&logo=electron&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)

---

## 🏗️ Architecture

NetPulse Monitor uses a dual-process architecture to keep kernel packet accounting fast and isolated from the UI:

```mermaid
flowchart LR
  Kernel["Windows Kernel ETW<br/>(TCP/UDP Events)"] --> Sidecar["C# .NET 8 Sidecar<br/>(NetPulse.EtwSidecar.exe)"]
  Sidecar -- "JSON-lines IPC" --> Main["Electron Main Process<br/>(SQLite · Caps · Firewall · SpeedTest · Tray)"]
  Main -- "ContextBridge IPC" --> UI["React + Tailwind UI<br/>&amp; Floating Overlay"]
```

---

## ⬇️ Download &amp; Installation

Get the latest Windows release from the [Releases page](https://github.com/ashutosh26l/netpulse-monitor/releases/latest). No Node.js, .NET SDK, or extra runtimes are required — everything is bundled inside.

| Package | File Name | Best For |
| :--- | :--- | :--- |
| **Installer (Recommended)** | `NetPulse Monitor Setup 1.0.0.exe` | Standard Windows install with Start Menu &amp; Desktop shortcuts and custom install folder |
| **Portable** | `NetPulse Monitor 1.0.0.exe` | Running directly from any folder or USB drive without installation |

### Quick Install Steps
1. Open the [**Latest Release**](https://github.com/ashutosh26l/netpulse-monitor/releases/latest) page.
2. Under **Assets**, download `NetPulse Monitor Setup 1.0.0.exe` (or the portable `.exe`).
3. Run the downloaded file and launch **NetPulse Monitor**.

<details>
<summary><strong>⚠️ Windows SmartScreen shows "Windows protected your PC"</strong></summary>

<br />

Because NetPulse Monitor is an independent release without a paid code-signing certificate, Windows SmartScreen may show a warning on the first launch:
1. Click **More info**.
2. Click **Run anyway**.

</details>

<details>
<summary><strong>🛡️ Administrator Privileges for Live ETW Monitoring</strong></summary>

<br />

Windows restricts kernel ETW sessions (`Microsoft-Windows-Kernel-Network`) to **Administrators** or members of the **Performance Log Users** group:
- **Option 1 (Easiest):** Launch normally and click **Restart as Administrator** in the top banner when prompted.
- **Option 2:** Right-click the NetPulse Monitor shortcut and choose **Run as administrator**.
- **Option 3 (Non-admin):** Add your Windows user account to the **Performance Log Users** group and sign out/in.

*(Without elevation, the app still opens safely — Speed Tests and historical reports continue to work normally.)*

</details>

---

## 🔒 Privacy &amp; Local-First Design

- **100% Local Storage** — All per-app traffic history, network profiles, settings, and speed test logs stay exclusively on your PC inside a local SQLite database.
- **Zero Telemetry &amp; Zero Ads** — NetPulse Monitor does not collect analytics, send usage reports, or phone home.
- **On-Demand External Requests** — Outbound internet requests are made **only** when you run a Cloudflare Speed Test (or enable the optional idle-only scheduler).

---

## 🐛 Bug Reports &amp; Feature Requests

Found a bug or have an idea for a new feature? Open an issue on the [GitHub Issues page](https://github.com/ashutosh26l/netpulse-monitor/issues).

---

## 📄 License

**All Rights Reserved — Free for Personal Use.**

NetPulse Monitor is free to download and use for personal, non-commercial purposes from official GitHub Releases. Copying, modifying, reverse-engineering, or redistributing the software or its components without written permission is prohibited. See the [LICENSE](./LICENSE) file for full terms.
