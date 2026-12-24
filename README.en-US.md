<div align="center">

<img src="image/socatproxy-log.webp" alt="SocatProxy" width="2800">

# SocatProxy

**ISP Anti-DPI Mining Pool Encrypted Tunnel & Traffic Compression Local Client**

<h4 align="center"> Encrypted Relay & Traffic Compression Client </h4>

<p>
  <img src="https://img.shields.io/badge/Version-Stable%20-8B5CF6?logo=semver&logoColor=white" alt="Version">
  <a href="https://t.me/SocatMiner">
    <img src="https://img.shields.io/badge/Telegram-SocatMiner-2CA5E0?logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-22C55E?logo=open-source-initiative&logoColor=white" alt="License">
  </a>
  <a href="https://github.com/735840086/SocatProxy">
    <img src="https://img.shields.io/github/stars/735840086/SocatProxy?style=flat&color=F59E0B&logo=github" alt="GitHub Stars">
  </a>
  <img src="https://img.shields.io/badge/Performance-10K%20Concurrency-8B5CF6?logo=lightning&logoColor=white" alt="Performance">
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-06B6D4?logo=linux&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Built%20with-Rust-DEA584?logo=rust&logoColor=white" alt="Rust">
</p>

<p>
  <a href="https://github.com/735840086/SocatProxy">Repository</a>
  ·
  <a href="https://github.com/735840086/SocatMiner">SocatMiner</a>
  ·
  <a href="https://t.me/SocatMiner">Telegram</a>
</p>

<p>
  <a href="README.md">📜 简体中文</a>
  ·
  <strong>📜 English</strong>
</p>

<img src="image/socatproxy001.webp" alt="SocatProxy Console Preview" width="900">

</div>

---

## 📚 Overview

**SocatProxy** is a **local encrypted relay and traffic compression client** built for the 💥 [SocatMiner](https://github.com/735840086/SocatMiner) ecosystem. Deployed inside a mining farm LAN or on a local server/host, it establishes high-performance multiplexed tunnels with mandatory encryption by default between miners and remote nodes.

Powered by an asynchronous **Rust** networking engine and a high-performance memory allocator, it ships as a zero-dependency static single binary on Linux and a native desktop window with system tray residency on Windows. Combining a **multi-tunnel sharded persistent connection pool**, **streaming + protocol-level deep traffic compression**, **three-tier anti-DPI stealth transport**, and a **built-in visual Web Console**, it helps mining farms dramatically reduce bandwidth overhead, eliminate plaintext signatures, and streamline daily operations.

> **Design Philosophy**: Secure by Default · Extreme Bandwidth Savings · Stealth Against Inspection · Minimalist Operations

---

## 💥 Highlights: Mandatory Encryption × Three-Tier Anti-DPI × Protocol-Level Deep Compression

Mandatory end-to-end encrypted communication with server fingerprint pinning (plaintext downgrade prohibited) is paired with multi-coin protocol-level semantic binary encoding and broadcast template deduplication on top of streaming compression. Together with zero-dependency single-binary deployment and a one-click hot-reload console, it delivers safer, leaner, and more reliable mining farm connectivity.

---

## ✨ Core Features

<div align="center">

| Feature | Description |
|:---:|:---|
| 🔐 **Mandatory Encrypted Tunnel** | End-to-end mandatory encrypted transport with server certificate fingerprint pinning—zero plaintext or signatures for complete link security |
| 🛡️ **Anti-DPI Detection** | On-demand switching across Standard / Enhanced / Extreme tiers to balance low overhead and strong stealth, with automatic legacy-node compatibility |
| 🗜️ **Streaming + Deep Compression** | Global and per-port level `1–6` streaming compression, plus mainstream coin private dictionaries and protocol-level deep encoding to save bandwidth |
| ⚡ **Multi-Tunnel Sharded Pool** | Pre-builds `1–8` multiplexed persistent connections per port with least-session auto-balancing, per-port start/stop, and local port overrides |
| 🔌 **One-Click Push URL Sync** | Imports compact encrypted push URLs with real-time latency probing, automatically syncing enabled server ports with hot-reload activation |
| 📊 **Visual Web Console** | Real-time visibility into traffic, compression ratios, latency, and worker device status |
| 🌐 **Dual-Platform Native Support** | Zero-dependency static Linux binary with a 13-item `systemd` management script; native Windows desktop window with system tray residency |
| 🧱 **Production Stability & Self-Healing** | Multi-endpoint 5-second outage detection, singleflight DNS cache fallback, log rotation, encrypted diagnostics, and automatic backup on config corruption |

</div>

---

## 🏗️ Architecture & Workflow

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">① Miner Access&nbsp;➔</th>
      <th align="center">② Local Proxy&nbsp;➔</th>
      <th align="center">③ Secure Tunnel&nbsp;➔</th>
      <th align="center">④ Remote Node&nbsp;➔</th>
      <th align="center">⑤ Upstream Pool</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>Mining Fleet</b><br><sub>ASIC / GPU / CPU</sub></td>
      <td align="center"><b>SocatProxy<br>Local Client</b><br><sub>High-Concurrency Listen<br>Overridable Ports</sub></td>
      <td align="center"><b>Compression &amp; Secure Tunnel</b><br><sub>Streaming / Deep Compression<br>Anti-DPI Encrypted Wrapper<br>Multi-Tunnel Sharded Pool <code>1–8</code></sub></td>
      <td align="center"><b>SocatMiner<br>Remote Node</b><br><sub>Fingerprint Pinning<br>Smart Protocol Unpacking</sub></td>
      <td align="center"><b>Global Mining Pools</b><br><sub>Stratum Protocol</sub></td>
    </tr>
    <tr>
      <td align="center"><b>Control Plane</b></td>
      <td align="center"><b>↑ Local Control</b><br><sub>Real-Time Hot Reload</sub></td>
      <td colspan="3" align="left"><b>Built-in Web Console / System Tray</b><br><sub>Real-Time Charts</sub><br>Capabilities: <code>Hot Reload</code> · <code>Speed Test</code> · <code>Monitoring</code> · <code>Logs</code> → <b>SocatProxy Local Client</b></td>
    </tr>
  </tbody>
</table>

</div>

- **Miner Access**: Simply point miners to the local `SocatProxy` listen address with no changes to mining pool protocols or worker settings.
- **Conflict-Free Remote Sync**: Local overrides for listen ports, persistent connection counts, and compression levels in the console are preserved across periodic remote syncs and service restarts.
- **Hot-Reload Configuration**: Changes to encryption tiers, compression levels, connection pool sizes, or push URLs take effect immediately, smoothly rebuilding remote connection pools.

---

## 🛡️ Three-Tier Anti-DPI Detection

> Built on a foundational encrypted tunnel with server certificate fingerprint pinning, all communication is strictly encrypted with no plaintext allowed. Under **Encrypted Tunnel Management**, choose from three anti-detection tiers according to your network environment, progressively strengthening ISP anti-DPI protection:

<div align="center">

| Tier | Positioning | Core Mechanism | Overhead Reference |
|:---:|:---:|:---|:---:|
| **Standard**<br><sub>(Default)</sub> | Low-Overhead<br>Balanced | Full-frame encryption + encrypted length headers + light random padding + jittered heartbeats, eliminating fixed packet headers and periodic heartbeat signatures | `~+8%–12%` |
| **Enhanced** | Fingerprint Mimicry<br>Anti-Probing | Builds on Standard with browser fingerprint mimicry (cipher order + ALPN + SNI), paired with real-site fallback that returns normal web pages to unauthorized probes | Near Zero |
| **Extreme** | All 3 Layers<br>Seamless Rotation | All three layers enabled, adding encrypted encapsulation and 15–45 min seamless connection rotation, with stronger bucketed padding to erase long-lived connection and packet-size signatures | `~+15%–25%` |

</div>

- **Active Probing Defense**: Enhanced and Extreme tiers support configuring a genuine fallback website so unauthorized probe requests receive a realistic web page, concealing tunnel signatures.
- **Smooth Backward Compatibility**: Automatically falls back to compatible protocols when connected to lower-capability remote node versions, ensuring smooth transitions with zero downtime.

---

## 🗜️ Deep Traffic Compression

SocatProxy provides **two composable compression layers** that can be tuned globally or per port:

1. **Streaming Compression (Levels 1–6)**: Supports a global default level and per-port overrides. Higher levels yield higher compression ratios; levels `3–4` are recommended for daily operation. Changes hot-reload immediately and are reflected live in the "Compression Level" column and actual tunnel traffic.
2. **Protocol-Level Deep Traffic Compression (Per-Port Toggle)**: Applies private dictionaries, protocol-level semantic binary encoding, and shared-template broadcast deduplication to high-frequency mining messages, further boosting bandwidth savings on top of streaming compression. Any non-standard fields or unknown messages automatically fall back to lossless passthrough, ensuring 100% protocol compatibility.

<div align="center">

<p>
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/btc.svg" alt="BTC" title="Bitcoin (BTC)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/ltc.svg" alt="LTC" title="Litecoin (LTC)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/bch.svg" alt="BCH" title="Bitcoin Cash (BCH)" width="38" height="38" hspace="8">
  <img src="https://cryptologos.cc/logos/bitcoin-sv-bsv-logo.svg" alt="BSV" title="Bitcoin SV (BSV)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/doge.svg" alt="DOGE" title="Dogecoin (DOGE)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/zec.svg" alt="ZEC" title="Zcash (ZEC)" width="38" height="38" hspace="8">
</p>

<p><sub>The coins above support protocol-level deep traffic compression; standard encrypted relaying is compatible with all Stratum ports enabled on the server</sub></p>

</div>

---

## 🖥️ Visual Web Console

| Module | Core Capabilities |
|:---:|:---|
| **Overview Dashboard** | Real-time `24H Combined Traffic` curve and compression ratio stats, raw vs. compressed traffic, inbound/outbound connections, active & disconnected workers, and average remote latency |
| **Host Monitor Card** | Live display of program version, uptime, OS, CPU cores/threads, memory usage, system load, and storage utilization |
| **Port Forwarding List** | Displays coin, remote server & port latency, inbound/outbound traffic, `24H Disconnects`, one-click miner URL copy, `2H Raw/Compressed`, compression ratio/level, connections, online workers, and status (Active / Occupied / Stopped) |
| **Per-Port Fine Control** | Stop, start, or re-check occupied ports individually, override local listen ports, and configure dedicated persistent connections (`1–8`), compression level (`1–6`), and deep compression toggle |
| **System Settings Menu** | Manage push URLs (with live "Address Test" latency probe), change Web port, set Secure Access Path (custom prefix), Encrypted Tunnel Management, compression level, per-port pool size, remote sync interval (`10–3600`s), and admin password |
| **Logs & Experience** | Live runtime log viewer with one-click clear, Light/Dark theme switch, Chinese/English UI toggle, remember password, and 5-second periodic WAN disconnect alerts |

---

## 🚀 Quick Deployment

### System Requirements

| Spec | Linux Minimum | Linux Recommended | Windows Desktop |
|:---:|:---|:---|:---|
| **OS** | Ubuntu 20.04 / Debian 11 / CentOS 8 (x86_64) | Ubuntu 22.04 LTS (x86_64) | Windows 10 / 11 (with WebView2 Runtime) |
| **CPU** | 1 Core | 2+ Cores | 2+ Cores |
| **Memory** | 512 MB | 1 GB or higher | 1 GB or higher |
| **Privileges** | root or `sudo` (with `systemd` support) | root or `sudo` | Standard desktop user |
| **Network** | Access to remote push node & local miner subnet | Stable low-latency link | Access to remote push node & local miner subnet |

### 🌍 Linux One-Click Deployment & Management

> One-click deployment and management script (Domestic Acceleration / China Mirror)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/SocatProxy/main/install.sh)"
```

> One-click deployment and management script (Overseas Acceleration / Global)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/SocatProxy/main/openwrt_x86_64_install.sh)"
```

SocatProxy Installation script preview
<img src="image/socatproxy003.webp" alt="SocatProxy Installation script preview" width="1000">

On initial installation, the script automatically avoids common reserved system ports, assigns a random secure Web port (`10000–60000`), registers a `systemd` service enabled at boot, and includes full `sysctl` high-concurrency kernel tuning (memory-tiered presets for BBR / `fq` / socket buffers / connection queues).

<details>
<summary><strong>📋 View 13-Item Interactive Management Menu</strong></summary>

| Group | Menu Items | Description |
|:---:|:---|:---|
| **Deploy** | `1. Fresh / Reset Install` / `2. Upgrade (Keep Config)` | Clean installation or seamless upgrade while preserving local configuration |
| **Control** | `3. Start Service` / `4. Stop Service` / `5. Restart Service` | One-click `systemd` service lifecycle management |
| **Config** | `6. Change Port` / `7. Raise Connection Limits` | Change Web console port; apply memory-tiered high-concurrency kernel tuning |
| **Logs** | `8. Runtime Logs` / `9. Error Logs` | Quickly inspect runtime status, startup issues, and network errors |
| **Maintain** | `10. Uninstall` / `11. Reset Password` / `12. Service Status` / `13. Verify Tuning` | Clean removal, self-service password reset, and item-by-item kernel tuning verification |

</details>

### ⚡ 4-Step Initial Setup

1. After installation completes, open the console URL printed by the script (`http://<server-ip>:<random-port>`) in your browser.
2. On the **Initial Setup** page, paste the **Push URL** provided by your remote **SocatMiner** server and click **Address Test** to verify connectivity and latency.
3. Set an admin password of at least `4` characters and click **Confirm Configuration**. The client automatically pulls enabled ports and begins listening locally.
4. In the **Port Forwarding** list, click to copy a miner connection address and enter it into your miners to route pool traffic through the encrypted, compressed tunnel.

### 💻 Windows Desktop

- Bundles a native WebView2 desktop shell—double-click to open the graphical console directly without launching a browser manually or keeping a terminal window open.
- Supports **system tray residency**; clicking the window close button (`X`) minimizes to the tray by default so background relaying continues uninterrupted.

---

## 🔒 Security & Stability Design

- **Encrypted Config & Corruption Protection**: Local configuration is persisted in an encrypted file; on unexpected power loss or file corruption, up to `5` isolated backups are automatically saved with error logs to prevent silent overwrites.
- **Anti-Scan & Brute-Force Protection**: Supports configuring a custom **Secure Access Path** prefix (the root path `/` returns `404` once set); admin passwords are stored hashed, failed logins trigger per-source-IP rate-limit backoff (returning `429`), and session table overflow evicts only the oldest entries in order.
- **Lightweight, Resilient Network Fault Tolerance**: Supports per-port occupancy detection with one-click retry, non-blocking reclamation of failed downstream connections, short-backoff self-recovery if the Web server exits unexpectedly, and built-in multi-endpoint background WAN health checks.

---

## 🔗 Working with SocatMiner

| Component | Positioning | Core Responsibilities |
|:---:|:---:|:---|
| **[SocatMiner](https://github.com/735840086/SocatMiner)** | High-performance mining pool proxy &<br>full-link node management system | Connects to major mining pools, manages Stratum nodes, generates push URLs, and distributes encrypted port lists |
| **SocatProxy**<br><sub>This Project</sub> | Local encrypted relay &<br>traffic compression client | Deployed on the miner side for local listening, streaming/deep compression, three-tier anti-DPI encrypted relaying, and visual management |

---

## ❓ FAQ

<details>
<summary><strong>1. Where do I get the Push URL?</strong></summary>
Log in to your SocatMiner management panel, copy the client Push URL generated for encrypted clients, and paste it into SocatProxy. You can then click "Address Test" to verify latency and connectivity.
</details>

<details>
<summary><strong>2. Will remote sync revert my custom local listen port?</strong></summary>
No. Any custom local listen port, dedicated persistent connection count, and compression level configured under "Port Settings" are persisted locally and will never be overwritten by remote port syncs or service restarts.
</details>

<details>
<summary><strong>3. How should I choose among the three anti-DPI tiers?</strong></summary>
The default "Standard" tier already removes fixed headers and periodic heartbeat patterns with low overhead. If your network faces active probing risks, enable "Enhanced". To further eliminate long-lived connection and packet-size distribution signatures, switch to "Extreme" and pair it with deep traffic compression.
</details>

<details>
<summary><strong>4. What if a port shows as "Occupied"?</strong></summary>
Another process on the host is already using that local listen port. Either stop the conflicting process and click "Re-check", or assign an unused local listen port in Port Settings (and update your miners to the new port accordingly).
</details>

<details>
<summary><strong>5. How do I access the console after enabling "Secure Access Path"?</strong></summary>
Once a custom path prefix (such as `/my-panel`) is set, access the console via `http://<server-ip>:<port>/my-panel`. The original root path `/` will return `404` to reduce exposure to scanners.
</details>

---

## 🌐 Community & Support

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Telegram%20Group-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/SocatMiner)
[![GitHub Issues](https://img.shields.io/badge/GitHub-Submit%20Issue-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/735840086/SocatProxy/issues)

</div>

For customization, technical support, or partnership inquiries, please contact us via:

- 📧 Email: `18628808761h@sina.cn`
- 💬 Telegram: `@cm1388s`

---

## ⚖️ Legal Notice

> [!WARNING]
> **Compliance Notice**
>
> Regulatory requirements for cryptocurrency mining and related network tools vary across countries and regions. Before using this software, please ensure that such activities are permitted in your jurisdiction. You are solely responsible for any consequences arising from violation of local laws and regulations.

<details>
<summary><strong>📜 Full Terms of Service</strong></summary>

### 1. Nature of the Software
SocatProxy is a local encrypted relay and traffic compression client built specifically for mining pool communication. It is not a general-purpose VPN or network proxy product and does not provide capabilities to circumvent network restrictions or access prohibited content.

### 2. Prerequisites for Use
- You confirm legal ownership or administrative authorization over all connected miners and local hosts
- All connected devices are actively configured by the device owner to use the local connection address
- Cryptocurrency mining and related technical services are permitted in your jurisdiction

### 3. Restricted Regions
This software does not provide services to users in the following regions:

- Mainland China
- Cuba, Iran, North Korea, Syria, and other internationally sanctioned countries
- Other jurisdictions that explicitly prohibit cryptocurrency mining

### 4. Disclaimer
- This software is provided "as is", without any express or implied warranties
- The developers assume no liability for any direct or indirect losses resulting from use or misconfiguration of this software
- By using this software, you acknowledge that you have read and agreed to all of the terms above

</details>

---

## 📄 License

This project is released as open source under the [MIT License](LICENSE).

---

<div align="center">

**If you find this project helpful, please support us with a ⭐ Star**

Made with ❤️ by SocatProxy Team

</div>
