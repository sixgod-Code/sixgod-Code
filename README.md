# sixgod-Code

### 10 年 SRE / 运维 · 纯净网络架构 · 自研多端 AI & 电视应用 · HomeLab 软硬件实战

这里是个人全栈实战与沉淀仓库，围绕**云+端纯净跨境网络**、**智能电视去广告与直播**、**手机端私密 AI 与随身路由**、**斐讯 N1 / 全志 H618 / AMD 迷你主机 HomeLab** 以及 **云端 AI 网关与安全控本** 持续打磨。所有公开项目均配有详细的中文小白安装与实操指南。

---

## 🔥 核心精选：云 + 端纯净网络双件套

> 云端只留纯净多协议直连，路由端按本地真实宽带物理测速动态优选前置 CDN 与零 VPS 兜底——两套组合，永久抗封、零垃圾节点、全自动免维护。

| 顺位 | 仓库 | 干什么用的 | 快速入口 |
| :---: | :--- | :--- | :--- |
| **#1** | [`vps-pure-proxy-deploy`](https://github.com/sixgod-Code/vps-pure-proxy-deploy) | **基础底座版：纯净 VPS 多协议直连方案** — 一键关闭 30+ 未实测公共优选源，仅留纯净核心协议（Reality / AnyTLS / Hy2 / CF-WS），含清晰中文协议命名、SSH 纯公钥防爆破与 GCP 195 GiB 流量熔断守护 | [查看项目](https://github.com/sixgod-Code/vps-pure-proxy-deploy) |
| **#2** | [`luci-app-cfedge`](https://github.com/sixgod-Code/luci-app-cfedge) | **增强优选版：OpenWrt / ImmortalWrt 极简原生 LuCI2 边缘优选插件** — ~16 KB 全架构通用、零常驻内存，物理直连绕过代理实测，1 次测速驱动「VPS-CF加速」与「CF-Workers 多国兜底」，0 秒热重载 OpenClash + 零三方私有订阅 Worker + 一键离线二维码 | [查看项目](https://github.com/sixgod-Code/luci-app-cfedge) · [实测报告](https://github.com/sixgod-Code/luci-app-cfedge/blob/main/docs/CFNEW_BENCHMARK_REPORT.md) |

---

## 📺 安卓智能电视：极简去广告 & 零广告直播

> 把满屏开机广告、卡顿臃肿的客厅电视，还原成“打开就能看、长辈也会用”的纯净极速大屏。

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`sixgod-tv`](https://github.com/sixgod-Code/sixgod-tv) | **SixGod TV：零广告原生安卓 IPTV 电视直播播放器（Media3 ExoPlayer）** — 并发聚合 M3U/TXT 源、6.5 秒卡顿自动换源、全屏手势与画中画，电视/手机通吃 | [下载 v1.1.0](https://github.com/sixgod-Code/sixgod-tv/releases/tag/v1.1.0) · [查看项目](https://github.com/sixgod-Code/sixgod-tv) |
| [`android-tv-debloat-aerial-guide`](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) | **TCL / 小米智能电视免 Root 无损精简指南** — 一键卸载 20+ 广告与埋点预装包、替换 Aerial 极简桌面、配置长辈开机直达机顶盒并支持完整无损还原 | [查看项目](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) |

---

## 📱 移动端实战：自研私密 AI 客户端 & 随身路由玩法

> 涵盖安卓 / iOS 自研私有大模型客户端（文字、视觉、100% 离线实时语音）、闲置旧手机赛博 AI 桌宠，以及把 Root 安卓机改造成随身透明代理路由器。

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`sixgod-chat`](https://github.com/sixgod-Code/sixgod-chat) | **SixGod AI（Android）** — 轻量私有大模型聊天 App，直连自建 OpenAI 兼容接口，支持 SSE 流式输出、深度思考折叠、tok/s 实时测速与多模型 PK 竞技场 | [查看项目](https://github.com/sixgod-Code/sixgod-chat) |
| [`self-ai-chat`](https://github.com/sixgod-Code/self-ai-chat) | **自建 AI 对话（Android）** — 100% 零第三方私密文字 + 实时语音对话客户端，配套离线 `sherpa-onnx`（SenseVoice STT + Kokoro TTS）语音网关，全链路不经任何云语音平台 | [下载 v1.0.0](https://github.com/sixgod-Code/self-ai-chat/releases/tag/v1.0.0) · [查看项目](https://github.com/sixgod-Code/self-ai-chat) |
| [`self-ai-chat-ios`](https://github.com/sixgod-Code/self-ai-chat-ios) | **自建 AI 对话（iOS）** — 原生 SwiftUI 苹果客户端，完整支持私密文字、多模态视觉识图与 100% 离线实时语音对话 | [查看项目](https://github.com/sixgod-Code/self-ai-chat-ios) |
| [`cyber-desk-ai`](https://github.com/sixgod-Code/cyber-desk-ai) | **赛博 AI 桌宠（`Gemini Desk` + `Muse Desk`）** — 把闲置旧安卓手机变成 7×24 发光大眼睛 AI 语音桌宠，支持旁路充电挂机 | [下载 v1.2.0](https://github.com/sixgod-Code/cyber-desk-ai/releases/tag/v1.2.0) · [查看项目](https://github.com/sixgod-Code/cyber-desk-ai) |
| [`android-travel-proxy-router`](https://github.com/sixgod-Code/android-travel-proxy-router) | **Root 安卓随身透明代理路由器** — `FlClash` + `VPN Hotspot` 实现无线中继 / 并发热点 / USB 共享一拖多无感代理，含内核级流量图解、零泄露验收与保姆级教程 | [查看项目](https://github.com/sixgod-Code/android-travel-proxy-router) |

---

## 📡 斐讯 N1 旁路由生态：刷机、双核调优与自研插件

> 2W 低功耗 ARM64 神机全套玩法（配套核心自研插件见置顶 [`#2 luci-app-cfedge`](https://github.com/sixgod-Code/luci-app-cfedge)，更多规划插件见页底 Roadmap）。

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`phicomm-n1-immortalwrt-homeproxy`](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) | **斐讯 N1 刷 ImmortalWrt（k6.12）实战手册** — 写入内置 eMMC、HomeProxy / OpenClash 双引擎共存架构、单臂防降速优化与双机 1:1 冷备克隆方案 | [查看项目](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) |
| [`homeproxy-vs-openclash-playbook`](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) | **HomeProxy（sing-box）vs OpenClash（Mihomo）深度实测对比** — 旁路由双内核性能/内存/分流实测与零冲突一键热切换脚本 | [查看项目](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) |

---

## 🖥️ AMD 迷你主机 & 本地满血私有 AI 集群

> 4.6W 静音待机的客厅级 AMD 小主机：一套 Proxmox VE 9 同时承载 52 GB 核显统一显存私有大模型、离线语音与纯净虚拟机集群。

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`pve-amd-igpu-ai-hub`](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub) | **本地满血私有 AI 全栈** — PVE 9 + AMD 核显 52 GB Vulkan 统一显存实战（无审查三强 + 双多模态视觉 + 100% 离线语音 + 匿名联网 + 6 步一键部署与 SSE 压测套件） | [查看项目](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub) · [保姆级教程](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub/blob/main/README.md#%E4%BB%8E%E9%9B%B6%E5%88%B0%E4%B8%80%E5%AE%8C%E6%95%B4%E9%83%A8%E7%BD%B2%E6%95%99%E7%A8%8B%E4%BF%9D%E5%A7%86%E7%BA%A7) |
| [`pve-mini-pc-homelab-guide`](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) | **AMD 迷你主机 Proxmox VE 9 调优手册** — 从零安装、压到 4.6W 深度节能、温度功耗监控栏与纯净 Ubuntu 虚拟机集群模板 | [查看项目](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) |
| [`lumen-chat`](https://github.com/sixgod-Code/lumen-chat) | **LumenChat：本地私有大模型桌面客户端** — Windows `.exe` + 本地 Web，专为 `llama.cpp` / `llama-swap` / `Ollama` / `vLLM` 打造，支持多模型并排盲测对比 | [下载 Releases](https://github.com/sixgod-Code/lumen-chat/releases) · [保姆级指南](https://github.com/sixgod-Code/lumen-chat/blob/main/docs/GUIDE.md) |

---

## 📦 全志 H618 低功耗 ARM 矿渣盒专区

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`h618-armbian-guide`](https://github.com/sixgod-Code/h618-armbian-guide) | **全志 H618（4G+128G 千兆）刷 Armbian 进内置 eMMC 手册** — DTB 避坑、ZRAM / Ramlog 护盘优化、多机母版量产与 eMMC 寿命体检脚本 | [查看项目](https://github.com/sixgod-Code/h618-armbian-guide) |

---

## ☁️ 云端 AI 网关、跨境压测与 SRE 安全控本工具箱

> 面向云端自建服务的实战工具集：AI 网关容灾、流量与账单硬熔断、多协议长周期压测、安全体检审计与免费全球拨测。

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`prism-ai-gateway`](https://github.com/sixgod-Code/prism-ai-gateway) | **Prism AI Gateway v2.1** — 轻量自建 OpenAI 兼容 AI 中转网关（429/502 自动切流、美元硬限额、SSRF 防护、暗黑/浅色中文控制台与在线测试台） | [查看项目](https://github.com/sixgod-Code/prism-ai-gateway) |
| [`ai-bill-breaker`](https://github.com/sixgod-Code/ai-bill-breaker) | **AI & 流量账单熔断器 v2.0** — 零依赖 Linux 流量（`vnstat` + 月底预测）与多平台 AI API（OpenAI / OpenRouter / Anthropic / Prism）硬预算熔断守护 | [查看项目](https://github.com/sixgod-Code/ai-bill-breaker) |
| [`selfhosted-ai-stack-hardening`](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) | **云端私有 AI 工作栈生产加固复盘** — Docker + Caddy + UFW + Streamable HTTP MCP 安全隔离架构与 SRE 控本实战 | [查看项目](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) |
| [`cross-border-ai-bench`](https://github.com/sixgod-Code/cross-border-ai-bench) | **72 小时跨境 AI 与多协议代理压测套件** — 自动化对比 Reality / AnyTLS / Hysteria2 / CF-WS 晚高峰表现并生成交互式图表看板 | [在线看板](https://sixgod-code.github.io/cross-border-ai-bench/) · [查看项目](https://github.com/sixgod-Code/cross-border-ai-bench) |
| [`adspower-proxy-playbook`](https://github.com/sixgod-Code/adspower-proxy-playbook) | **Linux AdsPower + Mihomo 多端口防漏流实战** — 指纹浏览器一对一独立代理、Fail-Closed 防漏流、批量探测导出与 SunBrowser 损坏内核无损修复 | [查看项目](https://github.com/sixgod-Code/adspower-proxy-playbook) |
| [`vibe-vps-audit`](https://github.com/sixgod-Code/vibe-vps-audit) | **给 AI 编程新手的 VPS 一键安全体检脚本** — 纯只读 24+ 项基线扫描，自动生成可视化 HTML 体检报告 | [在线演示](https://sixgod-code.github.io/vibe-vps-audit/) · [查看项目](https://github.com/sixgod-Code/vibe-vps-audit) |
| [`docker-compose-sec-lint`](https://github.com/sixgod-Code/docker-compose-sec-lint) | **Docker Compose / Dockerfile 静态安全审计器** — 零依赖 40 项规则扫描、A–F 评分与 SARIF 2.1.0 CI 集成 | [查看项目](https://github.com/sixgod-Code/docker-compose-sec-lint) |
| [`uptime-edge-lite`](https://github.com/sixgod-Code/uptime-edge-lite) | **0 元全球网站监控与暗黑状态页** — 基于 Cloudflare Workers + D1 + Cron 免费额度的轻量边缘拨测系统 | [查看项目](https://github.com/sixgod-Code/uptime-edge-lite) |

---

## 🗺️ 规划与待办方案（Roadmap · 待开发）

> 延续 `luci-app-cfedge` 的「纯 POSIX、全架构 `noarch` ~15 KB、零常驻内存、原生 LuCI2 可视化、刷机可持久复刻」设计哲学，后续计划补齐以下 2 个 ImmortalWrt / OpenWrt 旁路由原生插件：

| 状态 | 拟定项目名 | 核心定位 | 解决什么痛点 |
| :---: | :--- | :--- | :--- |
| 📝 规划中 | **`luci-app-bypass-tune`** | **旁路由单臂极致调优与硬件健康体检面板** | 告别换机/重刷固件后到处翻笔记重敲 `sysctl`、`rc.local` 网卡多核绑核与单臂防火墙排坑命令，网页一键勾选持久化 + 红绿灯体检打分 |
| 📝 规划中 | **`luci-app-proxyguard`** | **OpenClash / HomeProxy 双核互锁秒切与自愈看门狗** | 解决旁路由双代理内核切换繁琐、半夜主力节点断流或核心僵死导致家里断网的痛点，实现一键安全互锁切核 + 无感降级自愈 |

<details>
<summary><b>📋 点击展开查看两项待办的详细设计方案</b></summary>

### 1. `luci-app-bypass-tune`（旁路由单臂极致调优 & 体检面板）
* **设计原则**：纯 POSIX `sh` + 原生 LuCI2 JS + `rpcd`，零 Python 依赖、零常驻进程，自动写入 `/etc/sysupgrade.conf` 保证升级不丢配置。
* **Tab 1 — 一键体检评分**：
  * **硬件健康**：实时读取 SoC 温度、可用内存、`/tmp` 占用、ARM 盒子内置 **eMMC 磨损寿命**（`life_time` / `pre_eol_info`）；
  * **单臂防坑自检**：自动核查 `dhcp.lan.ignore=1`、`lan.masq=0`、`syn_flood=0`、`mtu_fix=0`、`drop_invalid=0` 与 `dnsmasq` TCP/UDP 53 劫持规则，异常标红并给一键修复建议；
  * **网络与 DNS 防泄漏实测**：一键验证国内域名直连真实 IP、海外域名 Fake-IP 隔离、以及当前出海公网 IP 与延迟。
* **Tab 2 — 网卡多核与内核调优**：
  * **自适应多核卸载**：自动从 `/proc/interrupts` 识别网卡实际 IRQ 号并绑定独立 CPU 核（无需写死 IRQ，斐讯 N1 / NanoPi R3S / 任意 ARM 软路由通用），一键开启 `ethtool` 队列扩容 + `RPS / XPS / RFS`；
  * **TCP 内核调优**：开关式持久化生成 `/etc/sysctl.d/99-bypass-tune.conf`（`BBR + fq`、收发缓冲区调大、关闭 `send_redirects`、开启 `tcp_be_liberal` 与 `MTU Probing`）。

### 2. `luci-app-proxyguard`（双核互锁秒切 & 轻量自愈看门狗）
* **设计原则**：Cron 定时驱动（默认 5 分钟一次，0 常驻内存），带 POSIX 原子互斥锁防并发踩踏，所有动作均带健康回滚保护。
* **Tab 1 — 一键安全互锁切核**：
  * 自动识别本机已安装的 **OpenClash (Mihomo)** 与 **HomeProxy (sing-box)** 运行态；
  * 网页一键「切至 HomeProxy」或「切回 OpenClash」：严格执行 **停旧核 → 等待释放 nftables/端口 → 启新核 → 实测 Google 204 & 出站 IP**，若新核启动失败或外网不通则自动回滚原核心。
* **Tab 2 — 分级自愈看门狗与通知**：
  * **一级软自愈（优先无感切节点）**：连续检测失败时，先通过 Mihomo API 自动从主力直连协议无缝降级切换到备用加速组（如 `VPS-CF加速` → `CF-Workers`），不重启核心、不断开局域网连接；
  * **二级硬自愈（核心僵死恢复）**：检测到核心进程崩溃、内存超阈值或重启后仍不可达时，自动重启主力核心或按策略拉起冷备内核；
  * **轻量告警推送**：支持自定义 Webhook / Bark / 邮件通知，仅在发生切换或故障恢复时推送，避免刷屏。

</details>

---

> 安全优先 · 理性控本 · 实测说话 · 持续自学
