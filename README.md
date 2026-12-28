<div align="center">

<img src="image/socatproxy-log.webp" alt="SocatProxy" width="2800">

# SocatProxy

**抗运营商DPI的矿池数据加密隧道与流量压缩本地终端**

<h4 align="center"> Encrypted Relay & Traffic Compression Client </h4>

<p>
  <img src="https://img.shields.io/badge/Version-Stable%20-8B5CF6?logo=semver&logoColor=white" alt="Version">
  <a href="https://t.me/SocatMiner">
    <img src="https://img.shields.io/badge/Telegram-SocatMiner-2CA5E0?logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/许可证-MIT-22C55E?logo=open-source-initiative&logoColor=white" alt="License">
  </a>
  <a href="https://github.com/735840086/SocatProxy">
    <img src="https://img.shields.io/github/stars/735840086/SocatProxy?style=flat&color=F59E0B&logo=github" alt="GitHub Stars">
  </a>
  <img src="https://img.shields.io/badge/性能-10K%20并发-8B5CF6?logo=lightning&logoColor=white" alt="Performance">
  <img src="https://img.shields.io/badge/平台-Linux%20%7C%20Windows-06B6D4?logo=linux&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Built%20with-Rust-DEA584?logo=rust&logoColor=white" alt="Rust">
</p>

<p>
  <a href="https://github.com/735840086/SocatProxy">仓库地址</a>
  ·
  <a href="https://github.com/735840086/SocatMiner">配套 SocatMiner</a>
  ·
  <a href="https://t.me/SocatMiner">Telegram</a>
</p>

<p>
  <strong>📜 简体中文</strong>
  ·
  <a href="README.en-US.md">📜 English</a>
</p>

<img src="image/socatproxy001.webp" alt="SocatProxy 控制台预览" width="1500">

</div>

---

## 📚 简介概述

**SocatProxy** 是配套💥 [SocatMiner](https://github.com/735840086/SocatMiner) 生态的**本地加密转发与流量压缩终端**，部署在矿场内网或本地服务器/主机侧，在矿机与远端节点之间建立默认强制加密的高性能复用隧道。

程序基于 **Rust** 异步网络引擎与高性能内存分配器构建，Linux 端为静态零依赖单文件，Windows 端提供原生桌面窗口与系统托盘常驻体验。通过**多隧道分片长连接池**、**流式 + 协议级深度流量压缩**、**三档抗 DPI 隐蔽传输**与**内置可视化 Web 控制台**，帮助矿场显著降低带宽开销、消除明文特征并简化日常运维。

> **设计理念**：默认安全 · 极致省流 · 抗检隐蔽 · 极简运维

---

## 💥 核心亮点：默认强制加密 × 三档抗 DPI 检测 × 协议级深度流量压缩

全程强制加密通讯与服务端指纹固定校验（不允许降级明文），在流式压缩基础上叠加多币种协议级语义二进制编码与广播模板去重，配合单文件零依赖部署与一键热更新控制台，让矿场接入更安全、更省流、更稳定。

---

## ✨ 核心特性

<div align="center">

| 特性 | 说明 |
|:---:|:---|
| 🔐 **默认强制加密隧道** | 全程强制加密传输与服务端证书指纹固定校验，零明文/特征，保障链路安全 |
| 🛡️ **抗 DPI 检测** | 支持「标准 / 增强 / 极致」三档按需切换，兼顾低开销与强隐蔽，自动兼容旧节点 |
| 🗜️ **流式 + 深度流量压缩** | 全局与单端口 `1–6` 级流式压缩，并支持主流币种私有字典与协议级深度编码省流 |
| ⚡ **多隧道分片连接池** | 每端口预建 `1–8` 条复用长连接，按会话最少自动均衡分发，支持端口启停与本地端口覆盖 |
| 🔌 **推送地址一键同步** | 支持加密短格式推送地址导入与实时测速，自动同步服务端启用端口列表并热生效 |
| 📊 **可视化 Web 控制台** | 实时查看流量、压缩比、延迟与设备状态 |
| 🌐 **双平台原生支持** | Linux 静态无依赖二进制 + `systemd` 13 项运维脚本；Windows 原生窗口 + 系统托盘常驻 |
| 🧱 **生产级稳定与自愈** | 多端点 5 秒断网检测、单飞 DNS 缓存兜底、日志轮转与加密异常诊断，配置损坏自动备份 |

</div>

---

## 🏗️ 架构与工作流

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">① 矿机接入 ➔</th>
      <th align="center">② 本地代理 ➔</th>
      <th align="center">③ 安全隧道 ➔</th>
      <th align="center">④ 远端节点 ➔</th>
      <th align="center">⑤ 上游矿池</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>矿机集群</b><br><sub>ASIC / GPU / CPU</sub></td>
      <td align="center"><b>SocatProxy<br>本地端</b><br><sub>高并发监听<br>端口可覆盖</sub></td>
      <td align="center"><b>压缩与安全隧道层</b><br><sub>流式 / 深度压缩<br>抗检测加密封装<br>多隧道分片池 <code>1–8</code></sub></td>
      <td align="center"><b>SocatMiner<br>远端节点</b><br><sub>指纹固定校验<br>协议智能解包</sub></td>
      <td align="center"><b>全球主流矿池</b><br><sub>Stratum 协议</sub></td>
    </tr>
    <tr>
      <td align="center"><b>控制面联动</b></td>
      <td align="center"><b>↑ 管控本地端</b><br><sub>配置实时热生效</sub></td>
      <td colspan="3" align="left"><b>内置 Web 控制台 / 系统托盘</b><br><sub>实时图表</sub><br>联动能力：<code>热更新</code> · <code>测速</code> · <code>监控</code> · <code>日志</code> → <b>SocatProxy 本地端</b></td>
    </tr>
  </tbody>
</table>

</div>

- **矿机接入**：矿机只需指向本地 `SocatProxy` 监听地址，无需更改矿池协议与矿工配置。
- **远端同步不冲突**：支持在本地控制台单独覆盖监听端口、长连接数与压缩等级，远端周期同步与服务重启均完整保留。
- **配置热生效**：调整加密等级、压缩等级、连接池规模或推送地址后即时生效，平滑重建远端连接池。

---

## 🛡️ 三档抗 DPI 检测

> 依托基础加密隧道与服务端证书指纹固定校验，全程强制加密通讯且不允许明文。在「**加密隧道管理**」中可按网络环境选择三档抗检测等级，从左到右抗运营商 DPI 检测能力依次增强：

<div align="center">

| 等级 | 定位 | 核心机制 | 流量开销参考 |
|:---:|:---:|:---|:---:|
| **标准**<br><sub>（默认）</sub> | 低开销均衡 | 全帧加密 + 长度头加密 + 轻度随机填充 + 随机心跳抖动，<br>抹除固定包头与规律心跳特征 | 约 `+8%~12%` |
| **增强** | 指纹伪装<br>防探测 | 在标准档基础上叠加浏览器指纹伪装（套件顺序 + ALPN + SNI），<br>配合真实站点回落防主动探测，未鉴权探测返回正常网页 | 几乎零额外 |
| **极致** | 三层全开<br>无感轮换 | 三层全开，叠加加密封装与 15~45 分钟无感连接轮换，<br>配合更强分桶填充，消除超长单连接与包长特征 | 约 `+15%~25%` |

</div>

- **主动探测防护**：增强/极致档可配置真实回落站点，面对未鉴权探测请求返回拟真网页，隐藏隧道特征。
- **平滑向下兼容**：当远端节点处于较低能力版本时自动回落兼容协议，确保老节点平滑过渡、不中断业务。

---

## 🗜️ 深度流量压缩

SocatProxy 提供**两层可组合压缩能力**，可在全局或单端口维度精细调节：

1. **流式压缩（1–6 级）**：支持全局默认等级与单端口独立覆盖，等级越高压缩率越高，日常推荐 `3–4` 级，调整后立即热生效并实时反映到「压缩等级」列与实际隧道流量。
2. **协议级深度流量压缩（按端口开关）**：针对高频挖矿报文调用私有字典、协议级语义二进制编码与共享模板广播去重，在流式压缩基础上进一步提升省流率；遇到任何非标准字段或未知报文自动零损耗回落原样透传，保证协议 100% 兼容。

<div align="center">

<p>
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/btc.svg" alt="BTC" title="Bitcoin (BTC)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/ltc.svg" alt="LTC" title="Litecoin (LTC)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/bch.svg" alt="BCH" title="Bitcoin Cash (BCH)" width="38" height="38" hspace="8">
  <img src="https://cryptologos.cc/logos/bitcoin-sv-bsv-logo.svg" alt="BSV" title="Bitcoin SV (BSV)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/doge.svg" alt="DOGE" title="Dogecoin (DOGE)" width="38" height="38" hspace="8">
  <img src="https://fastly.jsdelivr.net/npm/cryptocurrency-icons@0.18.1/svg/color/zec.svg" alt="ZEC" title="Zcash (ZEC)" width="38" height="38" hspace="8">
</p>

<p><sub>以上币种支持协议级深度流量压缩；标准加密转发兼容服务端启用的所有 Stratum 协议端口</sub></p>

</div>

---

## 🖥️ Web 可视控制台

| 功能区 | 核心能力 |
|:---:|:---|
| **总览仪表盘** | `24H 综合流量` 实时曲线与压缩率统计、原始流量 vs 实际压缩流量，<br>入/出口连接数、活跃与断开设备数、远端平均延迟 |
| **主机监控卡片** | 实时展示程序版本、运行时长、操作系统、CPU 核心/线程、<br>内存占用、系统负载与存储用量 |
| **端口转发列表** | 展示币种、远端服务器与端口延迟、入/出站流量、`24H 断连`、矿机连接地址一键复制，<br>`2H 原流量/压缩后`、压缩率/等级、连接数、在线设备与端口状态（启用/占用/停止） |
| **单端口精细控制** | 支持单独停止/开启/重新检测占用端口、自定义本地监听端口覆盖，<br>指定专属长连接数（`1–8`）、专属压缩等级（`1–6`）与深度压缩开关 |
| **系统管理菜单** | 管理推送地址（含实时「地址检测」测速）、修改 Web 端口、安全访问地址（自定义路径前缀），<br>加密隧道管理、数据压缩等级、端口长连接数、远端同步间隔（`10–3600` 秒）、修改管理密码 |
| **日志与体验** | 运行日志实时查看与一键清空、亮/暗双主题切换、中/英双语切换、<br>记住密码、外网断开 5 秒周期自动检测告警 |

---

## 🚀 快速部署

### 系统要求

| 配置 | Linux 最低要求 | Linux 推荐配置 | Windows 桌面端 |
|:---:|:---|:---|:---|
| **系统** | Ubuntu 20.04 / Debian 11 / CentOS 8（x86_64） | Ubuntu 22.04 LTS（x86_64） | Windows 10 / 11（含 WebView2 运行时） |
| **CPU** | 1 核 | 2 核及以上 | 2 核及以上 |
| **内存** | 512 MB | 1 GB 及以上 | 1 GB 及以上 |
| **权限** | root 或 `sudo`（支持 `systemd` 守护） | root 或 `sudo` | 普通桌面用户 |
| **网络** | 可访问远端推送节点与本地矿机网段 | 稳定低延迟链路 | 可访问远端推送节点与本地矿机网段 |

### 🌍 Linux 一键部署与管理

> 一键部署安装与运维管理脚本（国内加速）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/SocatProxy/main/install.sh)"
```

> 一键部署安装与运维管理脚本（海外加速）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/SocatProxy/main/openwrt_x86_64_install.sh)"
```

SocatProxy 安装脚本预览
<img src="image/socatproxy003.webp" alt="SocatProxy 安装脚本预览" width="1000">

脚本首次安装会自动避开常见系统保留端口，分配随机安全 Web 端口（`10000–60000`），写入 `systemd` 服务并开机自启，同时支持完整 `sysctl` 内核高并发调优（BBR / `fq` / 缓冲区 / 连接队列按内存分级预设）。

<details>
<summary><strong>📋 查看脚本 13 项交互运维菜单</strong></summary>

| 分组 | 菜单项 | 说明 |
|:---:|:---|:---|
| **部署** | `1. 全新/重置安装` / `2. 升级/保留配置覆盖安装` | 支持纯净安装或无缝升级并完整保留本地配置 |
| **控制** | `3. 启动服务` / `4. 停止服务` / `5. 重启服务` | 一键托管 `systemd` 服务生命周期 |
| **配置** | `6. 修改端口` / `7. 解除连接数限制` | 修改 Web 管理端口；按内存规模应用高并发内核调优 |
| **日志** | `8. 运行日志` / `9. 错误日志` | 快速排查运行状态与启动/网络错误 |
| **维护** | `10. 卸载服务` / `11. 重置密码` / `12. 服务状态` / `13. 验证调优` | 清理安装、忘记密码自助重置、逐项核验内核调优结果 |

</details>

### ⚡ 首次初始化 4 步上手

1. 安装完成后，浏览器打开脚本输出的控制台地址（`http://服务器IP:随机端口`）。
2. 在「**开始配置**」页面填入远端 **SocatMiner** 提供的**推送地址**，点击「**地址检测**」确认连通与延迟。
3. 设置至少 `4` 位管理密码并点击「**确认配置**」，系统将自动拉取启用端口并开始本地监听。
4. 在「**端口转发**」列表中一键复制矿机连接地址，填入矿机即可通过加密压缩隧道接入矿池。

### 💻 Windows 桌面端

- 发布包无需安装，双击启动即可直接打开图形控制台，无需手动打开浏览器或保留黑框命令行。
- 支持**系统托盘图标**常驻，支持**开机自启**，支持**自动配置防火墙**，点击窗口关闭按钮（`X`）默认最小化到托盘继续在后台稳定转发。

<p>
  <img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows_10%2F11-x64-2f81f7?style=flat-square&logo=windows&logoColor=white" />
  <img alt="Windows 7 SP1 x64" src="https://img.shields.io/badge/Windows_7_SP1-x64_v109-3fb950?style=flat-square" />
  <img alt="WebView2" src="https://img.shields.io/badge/Runtime-WebView2-6e7681?style=flat-square" />
  <img alt="Version" src="https://img.shields.io/badge/Release-vX.Y.Z-30363d?style=flat-square" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Win10 / Win11 SocatProxy加密端（推荐）</strong><br />
      <sub>适用系统：Windows 10 / 11 (x64)</sub>
      <ul>
        <li>调用系统自带 WebView2，无需安装，体积更轻量</li>
        <li>多功能系统监控</li>
        <li>开机自启</li>
        <li>自动配置防火墙</li>
      </ul>
      <p>
        文件名：<code>SocatProxy-win10-11-x64.exe</code><br />
        版本：<code>Stable</code> · 大小：9.11MB<br />
        SHA-256：<code>&lt;b13ca538ce6c01ac4eb75a99f020c73d3f64fde160990d9ec22345189e32e0be&gt;</code>
      </p>
      <p><a href="https://hhroot-1309865058.cos.ap-beijing.myqcloud.com/SocatProxy-win10-11-x64.exe"><strong>下载 Win10/11 （推荐）</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <strong>Win7 SP1 SocatProxy加密端（兼容版）</strong><br />
      <sub>适用系统：Windows 7 SP1 (x64)</sub>
      <ul>
        <li>内置运行库，适配老机器运行环境，（缺点体积大）</li>
        <li>多功能系统监控</li>
        <li>开机自启</li>
        <li>自动配置防火墙</li>
      </ul>
      <p>
        文件名：<code>SocatProxy-win7-sp1-v109-x64.exe</code><br />
        版本：<code>Stable</code> · 大小：145.86MB<br />
        SHA-256：<code>&lt;0830cc3dd5153a0b8a4e6842fe7f429d818d475f0d9f1ea5540bea2e1b0fc93e&gt;</code>
      </p>
      <p><a href="https://hhroot-1309865058.cos.ap-beijing.myqcloud.com/SocatProxy-win7--x64.exe"><strong>下载 Win7 （兼容版）</strong></a></p>
    </td>
  </tr>
</table>

<details open>
  <summary><strong>常见浏览器 / SmartScreen 提示怎么处理（展开查看）</strong></summary>
  <br />
  <p>兼容版 Windows 7 提示：如遇“初始化内置 WebView2 v109 失败”，请确认系统已升级至 Windows 7 SP1，并安装微软官方 KB4474419（SHA-2 代码签名补丁）与 KB2533623。出错时程序会弹出中文提示并记录详情至 logs\startup_error.log，绝不静默闪退。</p>
  
  <p>新版本发布早期下载 Edge / Chrome 与 SmartScreen 可能会弹出「很少有人下载」「发布者：未知」等提示。请按以下步骤核验后使用：</p>
  <ol>
    <li><strong>确认官方来源并校验哈希</strong>：仅从官方发布地址下载，不要使用不明第三方转存链接。在 PowerShell 中运行：<br /><code>Get-FileHash .\SocatProxy-win10-11-x64.exe -Algorithm SHA256</code>（Win7 替换为对应文件名），核对结果与发布页 <code>&lt;SHA256_校验值占位&gt;</code> 一致。</li>
    <li><strong>Edge 下载栏提示「很少有人下载」</strong>：弹窗主按钮为「删除」时，切勿直接点击删除；点击条目右侧 <code>…</code> → <strong>「保留」</strong> → <strong>「仍然保留」</strong>。Chrome 提示时同样选择「保留」。</li>
    <li><strong>列表显示「已删除」</strong>：若误点了「删除」按钮，文件已被浏览器移除，回到官方发布地址重新下载并再次核对校验值即可。</li>
    <li><strong>首次打开弹 SmartScreen（发布者：未知）</strong>：确认哈希校验无误后，点击弹窗中的 <strong>「更多信息」</strong> → <strong>「仍要运行」</strong>。</li>
  </ol>
</details>

---

## 🔒 安全与稳定性设计

- **配置加密与防损保护**：本地配置以加密文件持久化保存；若遭遇异常断电或文件损坏，自动隔离备份（上限 `5` 份）并记录错误日志，杜绝静默覆写原配置。
- **后台防扫描与防爆破**：支持设置自定义**安全访问地址**前缀（设置后根路径 `/` 返回 `404`）；管理密码哈希存储、登录失败按源 IP 限流退避（返回 `429`），会话表超限仅有序淘汰最老条目。
- **轻量可靠的网络容错**：支持单端口占用检测与一键重试、下游连接异常零阻塞回收、Web 服务意外退出短退避自恢复，并内置多目标外网连通性后台巡检。

---

## 🔗 与 SocatMiner系统 协同说明

| 组件 | 定位 | 核心职责 |
|:---:|:---:|:---|
| **[SocatMiner](https://github.com/735840086/SocatMiner)** | 高性能的矿池代理与全链路节点管理系统 | 对接各大矿池、管理 Stratum 节点、生成推送地址与下发加密端口清单 |
| **SocatProxy**<br><sub>本项目</sub> | 本地加密与<br>流量压缩端 | 部署于矿机侧，负责本地监听、流式/深度压缩、三档抗 DPI 加密隧道转发与可视化运维 |

---

## ❓ 常见问题

<details>
<summary><strong>1. 推送地址从哪里获取？</strong></summary>
登录你的 SocatMiner 管理端，复制为加密端生成的客户端推送地址填入 SocatProxy 即可。填写后可点击「地址检测」验证延迟与连通性。
</details>

<details>
<summary><strong>2. 修改本地监听端口后，远端同步会把我改回默认值吗？</strong></summary>
不会。你在控制台「端口设置」中修改的本地监听端口、专属长连接数和压缩等级均持久化保存在本地配置中，远端端口同步与服务重启均不会覆盖。
</details>

<details>
<summary><strong>3. 抗 DPI 检测三档应该怎么选？</strong></summary>
默认「标准」档已可抹除固定包头与规律心跳特征且开销较低；若网络存在主动探测风险推荐开启「增强」档；若需进一步消除超长连接与包长分布特征，可切换至「极致」档并搭配深度流量压缩使用。
</details>

<details>
<summary><strong>4. 端口列表提示「占用」怎么办？</strong></summary>
说明本机已有其他进程占用了该本地监听端口。你可以释放占用进程后点击「重新检测」，或直接在端口设置中修改为其他空闲的本地监听端口（矿机地址同步改为新端口即可）。
</details>

<details>
<summary><strong>5. 开启「安全访问地址」后怎么访问控制台？</strong></summary>
设置自定义路径前缀（例如 `/my-panel`）后，请使用 `http://服务器IP:端口/my-panel` 访问控制台，原根路径 `/` 将返回 `404` 以降低被扫描风险。
</details>

---

## 🌐 社区与支持

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Telegram群组-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/SocatMiner)
[![GitHub Issues](https://img.shields.io/badge/GitHub-提交问题-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/735840086/SocatProxy/issues)

</div>

如需定制、技术支持或合作，请通过以下方式联系我们：

- 📧 咨询邮箱：`18628808761h@sina.cn`
- 💬 Telegram：`@cm1388s`

---

## ⚖️ 协议声明

> [!WARNING]
> **合规使用提示**
>
> 不同国家和地区对数字货币挖矿及相关网络工具的监管要求存在差异。使用本软件前，请确保您所在司法管辖区允许开展相关活动，并自行承担因违反当地法律法规而产生的全部责任。

<details>
<summary><strong>📜 完整服务条款</strong></summary>

### 1. 软件性质
SocatProxy 是一款配套矿池通信的本地加密转发与流量压缩客户端，不属于通用 VPN 或网络代理类产品，不具备突破网络限制或访问被禁止内容的功能。

### 2. 使用前提
- 您确认拥有所接入矿机与本地主机的合法所有权或管理权限
- 所有接入设备均由设备所有者主动配置本地连接地址
- 您所在地区允许开展数字货币挖矿及相关技术服务活动

### 3.受限地区
本软件不向以下地区用户提供服务：

中国大陆地区
古巴、伊朗、朝鲜、叙利亚等受国际制裁国家
其他明确禁止数字货币挖矿活动的司法管辖区

### 4. 免责声明
- 本软件按「现状」提供，不提供任何明示或暗示的担保
- 因使用本软件或配置不当产生的任何直接或间接损失，开发者不承担责任
- 使用本软件即视为您已阅读并同意以上全部条款

</details>

---

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源发布。

---

<div align="center">

**如果本项目对您有帮助，欢迎点亮 ⭐ Star 支持我们**

Made with ❤️ by SocatProxy Team

</div>
