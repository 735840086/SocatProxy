<div align="center">

<img src="image/log.png" alt="SocatProxy" width="220">

# SocatProxy

**轻量高性能的矿池加密隧道与流量压缩本地终端**

<h4 align="center"> Encrypted Relay & Traffic Compression Client </h4>

<p>
  <img src="https://img.shields.io/badge/Version-Stable%20v3.0.0-8B5CF6?logo=semver&logoColor=white" alt="Version">
  <a href="https://t.me/SocatMiner">
    <img src="https://img.shields.io/badge/Telegram-SocatMiner-2CA5E0?logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/许可证-MIT-22C55E?logo=open-source-initiative&logoColor=white" alt="License">
  </a>
  <a href="https://github.com/735840086/SocatProxy">
    <img src="https://img.shields.io/github/stars/735840086/SocatProxy?style=flat&color=F59E0B&logo=github" alt="GitHub Stars">
  </a>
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

<img src="image/banner.png" alt="SocatProxy 控制台预览" width="900">

</div>

---

## 📚 简介概述

**SocatProxy** 是配套 [SocatMiner](https://github.com/735840086/SocatMiner) 生态的**本地加密转发与流量压缩终端**，部署在矿场内网或本地服务器/主机侧，在矿机与远端节点之间建立默认强制加密的高性能复用隧道。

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
| 🔐 **默认强制加密隧道** | 全程强制加密传输与服务端证书指纹固定校验，不允许降级明文，保障链路安全 |
| 🛡️ **三档抗 DPI 检测** | 支持「标准 / 增强 / 极致」三档按需切换，兼顾低开销与强隐蔽，自动兼容旧节点 |
| 🗜️ **流式 + 深度流量压缩** | 全局与单端口 `1–6` 级流式压缩，并支持主流币种私有字典与协议级深度编码省流 |
| ⚡ **多隧道分片连接池** | 每端口预建 `1–8` 条复用长连接，按会话最少自动均衡分发，支持端口启停与本地端口覆盖 |
| 🔌 **推送地址一键同步** | 支持加密短格式推送地址导入与实时测速，自动同步服务端启用端口列表并热生效 |
| 📊 **可视化 Web 控制台** | 亮/暗双主题、中/英双语，内嵌离线图表与字体，实时查看流量、压缩比、延迟与设备状态 |
| 🌐 **Linux / Windows 双端** | Linux 静态无依赖二进制 + `systemd` 13 项运维脚本；Windows 原生窗口 + 系统托盘常驻 |
| 🧱 **生产级稳定与自愈** | 独立多端点 5 秒断网检测、单飞 DNS 缓存兜底、日志轮转与加密异常诊断，配置损坏自动备份 |

</div>

---

## 🏗️ 架构与工作流

```mermaid
flowchart LR
    A["矿机集群<br/>ASIC / GPU / CPU"] --> B["SocatProxy 本地端<br/>高并发监听 · 端口可覆盖"]
    B --> C["压缩与安全隧道层<br/>流式/深度压缩 · 抗检测加密封装<br/>多隧道分片池 (1–8)"]
    C --> D["SocatMiner 远端节点<br/>指纹固定 · 智能解包"]
    D --> E["全球主流矿池<br/>Stratum 协议"]
    W["内置 Web 控制台 / 系统托盘<br/>双主题 · 双语 · 实时图表"] -.->|"热更新 · 测速 · 监控 · 日志"| B
```

- **矿机零改造接入**：矿机只需指向本地 `SocatProxy` 监听地址，无需更改矿池协议与矿工配置。
- **远端同步不冲突**：支持在本地控制台单独覆盖监听端口、长连接数与压缩等级，远端周期同步与服务重启均完整保留。
- **配置热生效**：调整加密等级、压缩等级、连接池规模或推送地址后即时生效，平滑重建远端连接池。

---

## 🛡️ 三档抗 DPI 检测

> 依托基础加密隧道与服务端证书指纹固定校验，全程强制加密通讯且不允许降级为明文。在「**加密隧道管理**」中可按网络环境选择三档抗检测等级，从左到右抗运营商 DPI 检测能力依次增强：

<div align="center">

| 等级 | 定位 | 核心机制 | 流量开销参考 |
|:---:|:---|:---|:---:|
| **标准**（默认） | 低开销均衡 | 全帧加密 + 长度头加密 + 轻度随机填充 + 随机心跳抖动，抹除固定包头与规律心跳特征 | 约 `+8% ~ 12%` |
| **增强** | 指纹伪装 + 防探测 | 在标准档基础上叠加浏览器指纹伪装（套件顺序 + ALPN 协商 + 域名 SNI）与真实站点回落防主动探测，回拨探测返回正常网页 | 几乎零额外流量 |
| **极致** | 三层全开 + 无感轮换 | 三层全开，叠加加密封装、15~45 分钟无感连接轮换与更强分桶填充，消除超长单连接与包长特征 | 约 `+15% ~ 25%` |

</div>

- **主动探测防护**：增强/极致档可配置真实回落站点（环境变量 `SOCAT_DPI_FALLBACK_ADDR`），面对未鉴权探测请求返回拟真网页，隐藏隧道特征。
- **平滑向下兼容**：当远端节点处于较低能力版本时自动回落兼容协议，确保老节点平滑过渡、不中断业务。

---

## 🗜️ 深度流量压缩

SocatProxy 提供**两层可组合压缩能力**，可在全局或单端口维度精细调节：

1. **流式压缩（1–6 级）**：支持全局默认等级与单端口独立覆盖，等级越高压缩率越高，日常推荐 `3–4` 级，调整后立即热生效并实时反映到「压缩等级」列与实际隧道流量。
2. **协议级深度流量压缩（按端口开关）**：针对高频挖矿报文调用私有字典、协议级语义二进制编码与共享模板广播去重，在流式压缩基础上进一步提升省流率；遇到任何非标准字段或未知报文自动零损耗回落原样透传，保证协议 100% 兼容。

<div align="center">

<img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/btc.svg" alt="BTC" title="Bitcoin (BTC)" height="38" hspace="8">
<img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/ltc.svg" alt="LTC" title="Litecoin (LTC)" height="38" hspace="8">
<img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/bch.svg" alt="BCH" title="Bitcoin Cash (BCH)" height="38" hspace="8">
<img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/bsv.svg" alt="BSV" title="Bitcoin SV (BSV)" height="38" hspace="8">
<img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/doge.svg" alt="DOGE" title="Dogecoin (DOGE)" height="38" hspace="8">
<img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/zec.svg" alt="ZEC" title="Zcash (ZEC)" height="38" hspace="8">

<sub>以上币种支持协议级深度流量压缩；标准加密转发兼容服务端启用的所有 Stratum 协议端口</sub>

</div>

---

## 🖥️ Web 控制台功能一览

控制台内置于单二进制中，图表库（ECharts）与中文字体均离线打包，内网无外网环境也能秒开：

| 功能区 | 核心能力 |
|:---|:---|
| **总览仪表盘** | `24H 综合流量` 实时曲线与压缩率统计、原始流量 vs 实际压缩流量、入/出口连接数、活跃与断开设备数、远端平均延迟 |
| **主机监控卡片** | 实时展示程序版本、运行时长、操作系统、CPU 核心/线程、内存占用、系统负载与存储用量 |
| **端口转发列表** | 展示币种、远端服务器与端口延迟、入/出站流量、`24H 断连`、矿机连接地址一键复制、`2H 原流量/压缩后`、压缩率/等级、连接数、在线设备与端口状态（启用/占用/停止） |
| **单端口精细控制** | 支持单独停止/开启/重新检测占用端口、自定义本地监听端口覆盖、指定专属长连接数（`1–8`）、专属压缩等级（`1–6`）与深度压缩开关 |
| **系统管理菜单** | 管理推送地址（含实时「地址检测」测速）、修改 Web 端口、安全访问地址（自定义路径前缀）、加密隧道管理、数据压缩等级、端口长连接数、远端同步间隔（`10–3600` 秒）、修改管理密码 |
| **日志与体验** | 运行日志实时查看与一键清空、亮/暗双主题切换、中/英双语切换、记住密码、外网断开 5 秒周期自动检测告警 |

---

## 🧩 核心模块与设计参数

| 模块 / 指标 | 能力 / 规格 | 说明 |
|:---|:---:|:---|
| **默认句柄上限** | 目标 `262,144` | 启动时自动查询并尝试抬升 `RLIMIT_NOFILE`，避免大并发连接耗尽句柄 |
| **监听连接队列** | `8,192` | 高 backlog 接入监听，缓解断网重连瞬间的建连丢包 |
| **单端口隧道池** | `1–8` 条长连接 | 默认 `4` 条复用通道，按会话最少分发，支持全局与单端口覆盖 |
| **远端同步间隔** | `10–3,600` 秒 | 默认 `60` 秒，自动拉取启用端口列表与证书指纹，保留本地覆盖项 |
| **外网连通检测** | 每 `5` 秒并发探测 | 国内外多端点双端口 TCP 探测，避免单点误报，断网自动提示与恢复 |
| **DNS 单飞缓存** | TTL `60` 秒 | 并发合并解析请求，上游瞬断时自动回落陈旧记录兜底 |
| **设备追踪容量** | 单类上限 `10,000` | 在线/离线设备表封顶并按最老时间戳淘汰，防止异常流量撑爆内存 |
| **运行日志轮转** | `10 MiB` / `3 天` / `30 MiB` | 单文件上限、保留天数与总量硬封顶，失败退避防 I/O 风暴 |
| **加密诊断日志** | 按小时分片 / `72 小时` / `32 MiB` | 与运行日志隔离，认证加密落盘捕获崩溃与核心异常，防长期运行爆盘 |

---

## 🚀 快速部署

### 系统要求

| 配置 | Linux 最低要求 | Linux 推荐配置 | Windows 桌面端 |
|:---|:---|:---|:---|
| **操作系统** | Ubuntu 20.04 / Debian 11 / CentOS 8（x86_64） | Ubuntu 22.04 LTS（x86_64） | Windows 10 / 11（含 WebView2 运行时） |
| **CPU** | 1 核 | 2 核及以上 | 2 核及以上 |
| **内存** | 512 MB | 1 GB 及以上 | 1 GB 及以上 |
| **权限** | root 或 `sudo`（支持 `systemd` 守护） | root 或 `sudo` | 普通桌面用户 |
| **网络** | 可访问远端推送节点与本地矿机网段 | 稳定低延迟链路 | 可访问远端推送节点与本地矿机网段 |

### 🌍 Linux 一键部署与管理

> 一键安装与运维管理脚本（请替换为仓库实际发布地址）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/SocatProxy/main/install.sh)"
```

> OpenWrt（x86_64）环境脚本（见仓库 `openwrt_x86_64_install.sh`）：
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/SocatProxy/main/openwrt_x86_64_install.sh)"
```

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

- 发布包内置原生 WebView2 桌面外壳，双击启动即可直接打开图形控制台，无需手动打开浏览器或保留黑框命令行。
- 支持**系统托盘图标**常驻，点击窗口关闭按钮（`X`）默认最小化到托盘继续在后台稳定转发。

---

## 🔧 常用命令与环境变量

<details>
<summary><strong>⌨️ 点击展开 CLI 参数、脚本子命令与可选环境变量</strong></summary>

**二进制常用参数**

```bash
./SocatProxy --version              # 查看当前版本
./SocatProxy --web-port 18080       # 指定本地 Web 控制台端口
./SocatProxy --devlog-path          # 查看加密诊断日志落盘路径
```

**管理脚本快捷子命令（支持非交互运维）**

```bash
install | update | start | stop | restart | status
set-port | reset-password | tune | verify | logs | error-logs | uninstall
```

**可选环境变量**

| 变量名 | 作用 |
|:---|:---|
| `SOCATPROXY_WEB_PORT` | 覆盖 Web 控制台监听端口 |
| `SOCAT_PROXY_TUNNEL_CONNS` | 显式指定每端口隧道长连接数（`1–8`） |
| `SOCAT_DPI_ROTATE_SECS` | 自定义极致档连接轮换周期（秒） |
| `SOCAT_DPI_SNI_HOST` | 自定义增强/极致档伪装 SNI 域名 |
| `SOCAT_DPI_FALLBACK_ADDR` | 配置主动探测时的真实回落站点地址 |

</details>

---

## 🔒 安全与稳定性设计

- **配置加密与防损保护**：本地配置以加密文件持久化保存；若遭遇异常断电或文件损坏，自动隔离备份（上限 `5` 份）并记录错误日志，杜绝静默覆写原配置。
- **后台防扫描与防爆破**：支持设置自定义**安全访问地址**前缀（设置后根路径 `/` 返回 `404`）；管理密码哈希存储、登录失败按源 IP 限流退避（返回 `429`），会话表超限仅有序淘汰最老条目。
- **日志隐私脱敏**：运行日志与诊断日志对推送地址密钥统一脱敏处理，绝不落盘明文凭证；发行版诊断日志仅保留加密写入与路径查询，不暴露明文解密入口。
- **轻量可靠的网络容错**：支持单端口占用检测与一键重试、下游连接异常零阻塞回收、Web 服务意外退出短退避自恢复，并内置多目标外网连通性后台巡检。

---

## 🔗 与 SocatMiner 协同说明

| 组件 | 定位 | 核心职责 |
|:---:|:---|:---|
| **[SocatMiner](https://github.com/735840086/SocatMiner)** | 矿池代理与节点管理端 | 对接各大矿池、管理 Stratum 节点、生成推送地址与下发加密端口清单 |
| **SocatProxy**（本项目） | 本地加密与流量压缩端 | 部署于矿机侧，负责本地监听、流式/深度压缩、三档抗 DPI 加密隧道转发与可视化运维 |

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

### 3. 免责声明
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

<!--
上线前请按需替换以下 3 处占位：
1. 图片路径与静态文件：image/log.png（Logo）、image/banner.png（控制台预览图）、LICENSE 及可选的 README.en-US.md（当前仓库尚未包含这些文件，上传后即可正常显示）。
2. 安装脚本与镜像：仓库当前已存在 install.sh 与 openwrt_x86_64_install.sh，请确认其中下载源指向你的最新版发布包；如有国内 Gitee 镜像可一并补充。
3. 社区与联系方式：若 SocatProxy 使用独立 Telegram 群组、联系邮箱或开源协议，请一并替换。
-->
