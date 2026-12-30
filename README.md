# sixgod-Code

### 10 年 SRE / 运维 · 自建 AI 基础设施 · 云成本与安全实战 · 轻量级自研 App

这里是个人技术实战与自学沉淀仓库，涵盖**纯净跨境网络底座与路由优选插件**、**自研安卓/iOS/桌面 AI 与电视应用**、**本地与云端私有大模型实战**、**低功耗 HomeLab 刷机手册**以及**云安全与控本工具**。所有公开项目均配有详细的中文小白安装与使用指南。

---

## ⭐ 精选 TOP 5（强烈推荐优先查看）

| 顺位 | 仓库 | 干什么用的 | 快速入口 |
| :---: | :--- | :--- | :--- |
| **#1** | [`vps-pure-proxy-deploy`](https://github.com/sixgod-Code/vps-pure-proxy-deploy) | **纯净 VPS 直连多协议部署方案（基础底座版）** — 一键关闭 30+ 垃圾公共优选源，仅留纯净核心协议（Reality / AnyTLS / Hy2 / CF-WS），含清晰中文协议命名、SSH 纯公钥防爆破与 GCP 195 GiB 流量熔断守护 | [查看项目](https://github.com/sixgod-Code/vps-pure-proxy-deploy) |
| **#2** | [`luci-app-cfedge`](https://github.com/sixgod-Code/luci-app-cfedge) | **OpenWrt / ImmortalWrt 极简原生 LuCI2 边缘优选插件（增强优选版）** — ~16 KB 全架构通用，物理直连绕过代理实测，1 次测速自动驱动「VPS-CF加速」与「CF-Workers 多国兜底」，0 秒热重载 OpenClash + 零三方私有订阅 Worker + 一键离线二维码生成 | [查看项目](https://github.com/sixgod-Code/luci-app-cfedge) |
| **#3** | [`sixgod-tv`](https://github.com/sixgod-Code/sixgod-tv) | **零广告原生安卓 IPTV 电视直播播放器（Media3 ExoPlayer）** — 并发聚合 M3U/TXT 源、6.5 秒卡顿自动换源、全屏手势与画中画，电视/手机通吃 | [下载 v1.1.0](https://github.com/sixgod-Code/sixgod-tv/releases/tag/v1.1.0) · [查看项目](https://github.com/sixgod-Code/sixgod-tv) |
| **#4** | [`sixgod-chat`](https://github.com/sixgod-Code/sixgod-chat) | **SixGod AI：轻量安卓私有大模型聊天 App** — 手机直连本地/自建 OpenAI 兼容模型，支持 SSE 流式输出、深度思考折叠、tok/s 实时测速与多模型 PK 竞技场 | [查看项目](https://github.com/sixgod-Code/sixgod-chat) |
| **#5** | [`self-ai-chat`](https://github.com/sixgod-Code/self-ai-chat) | **自建 AI 对话：100% 零第三方私密文字 + 实时语音对话 Android 客户端** — 配套离线 `sherpa-onnx`（SenseVoice STT + Kokoro TTS）语音网关，全链路不经任何云语音平台 | [下载 v1.0.0](https://github.com/sixgod-Code/self-ai-chat/releases/tag/v1.0.0) · [查看项目](https://github.com/sixgod-Code/self-ai-chat) |

---

## 🔧 刷固件与低功耗 HomeLab 手册

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`phicomm-n1-immortalwrt-homeproxy`](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) | 斐讯 N1 刷 ImmortalWrt（k6.12）+ HomeProxy 双引擎旁路由与 1:1 冷备克隆手册 | [查看项目](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) |
| [`homeproxy-vs-openclash-playbook`](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) | 旁路由 HomeProxy（sing-box）vs OpenClash（Mihomo）深度对比与双引擎一键热切换脚本 | [查看项目](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) |
| [`h618-armbian-guide`](https://github.com/sixgod-Code/h618-armbian-guide) | 全志 H618 矿渣盒刷 Armbian 进内置 128G eMMC、避坑指南与护盘/寿命体检脚本 | [查看项目](https://github.com/sixgod-Code/h618-armbian-guide) |
| [`pve-mini-pc-homelab-guide`](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) | AMD 迷你主机部署 Proxmox VE 9、压到 4.6W 深度节能与纯净 Ubuntu 集群模板手册 | [查看项目](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) |
| [`android-tv-debloat-aerial-guide`](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) | TCL / 小米智能电视免 Root 无损删广告包、换极简桌面与长辈开机直达机顶盒指南 | [查看项目](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) |

---

## 🤖 本地部署 AI & 云端 AI 基础设施

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`pve-amd-igpu-ai-hub`](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub) | **本地部署 AI** — PVE 9 + AMD 核显 52 GB Vulkan 统一显存全栈私有大模型实战（满血无审查三强 + 双多模态视觉 + 100% 离线语音 + 匿名联网 + 6 步一键部署与 SSE 压测套件） | [查看项目](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub) · [保姆级部署教程](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub/blob/main/README.md#%E4%BB%8E%E9%9B%B6%E5%88%B0%E4%B8%80%E5%AE%8C%E6%95%B4%E9%83%A8%E7%BD%B2%E6%95%99%E7%A8%8B%E4%BF%9D%E5%A7%86%E7%BA%A7) |
| [`lumen-chat`](https://github.com/sixgod-Code/lumen-chat) | 极简私有大模型桌面客户端（Windows `.exe` + 本地 Web），专为自建 `llama.cpp` / `llama-swap` / `Ollama` / `vLLM` 打造，支持多模型并排盲测对比 | [下载 Releases](https://github.com/sixgod-Code/lumen-chat/releases) · [保姆级指南](https://github.com/sixgod-Code/lumen-chat/blob/main/docs/GUIDE.md) |
| [`cyber-desk-ai`](https://github.com/sixgod-Code/cyber-desk-ai) | 把闲置旧安卓手机变成 7×24 赛博发光大眼睛 AI 语音桌宠（`Gemini Desk` + `Muse Desk` 双 App） | [下载 v1.2.0](https://github.com/sixgod-Code/cyber-desk-ai/releases/tag/v1.2.0) · [查看项目](https://github.com/sixgod-Code/cyber-desk-ai) |
| [`self-ai-chat-ios`](https://github.com/sixgod-Code/self-ai-chat-ios) | 100% 零第三方私密自建 AI 原生 SwiftUI iOS 客户端（文字 + 视觉 + 离线实时语音） | [查看项目](https://github.com/sixgod-Code/self-ai-chat-ios) |
| [`prism-ai-gateway`](https://github.com/sixgod-Code/prism-ai-gateway) | **云端部署 AI 网关 v2.1** — 轻量自建 OpenAI 兼容 AI 中转网关（429/502 自动切流、美元硬限额、SSRF 防护、暗黑/浅色中文控制台与在线测试台） | [查看项目](https://github.com/sixgod-Code/prism-ai-gateway) |
| [`ai-bill-breaker`](https://github.com/sixgod-Code/ai-bill-breaker) | **v2.0** 零依赖 Linux 流量与多平台 AI API 预算熔断器（`vnstat` + 月底预测 + OpenAI/OpenRouter/Anthropic/Prism 账单 + 安全断网/关机） | [查看项目](https://github.com/sixgod-Code/ai-bill-breaker) |
| [`selfhosted-ai-stack-hardening`](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) | 云端私有 AI 工作栈（Docker + Caddy + UFW + Streamable HTTP MCP）生产安全加固与 SRE 控本复盘 | [查看项目](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) |

---

## 🌐 其余网络实测、安全体检与实用工具

| 仓库 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| [`cfnew-workers-proxy-guide`](https://github.com/sixgod-Code/cfnew-workers-proxy-guide) | Cloudflare Workers 免费代理（CFnew `core-only`）纯中文小白 0→1 部署手册、北京联通全协议/优选 IP/ProxyIP 深度实测报告与零依赖边缘测速脚本 | [查看项目](https://github.com/sixgod-Code/cfnew-workers-proxy-guide) · [完整实测报告](https://github.com/sixgod-Code/cfnew-workers-proxy-guide/blob/main/docs/BENCHMARK_REPORT.md) |
| [`android-travel-proxy-router`](https://github.com/sixgod-Code/android-travel-proxy-router) | 把 Root 安卓手机变成随身透明代理路由器（FlClash + VPN Hotspot 无线中继 / 热点 / USB 共享），含内核级流量原理图解、零泄露验收与小白保姆级部署手册 | [查看项目](https://github.com/sixgod-Code/android-travel-proxy-router) |
| [`adspower-proxy-playbook`](https://github.com/sixgod-Code/adspower-proxy-playbook) | Linux AdsPower 指纹浏览器 + `mihomo` 本地多端口一对一代理与 Fail-Closed 防漏流实战手册（含并发探测批量导出与 SunBrowser 损坏内核无损修复脚本） | [查看项目](https://github.com/sixgod-Code/adspower-proxy-playbook) |
| [`cross-border-ai-bench`](https://github.com/sixgod-Code/cross-border-ai-bench) | 72 小时跨境 AI 与多协议代理压测套件（Reality / AnyTLS / Hysteria2 / CF-WS）与交互式图表看板 | [在线看板](https://sixgod-code.github.io/cross-border-ai-bench/) · [查看项目](https://github.com/sixgod-Code/cross-border-ai-bench) |
| [`vibe-vps-audit`](https://github.com/sixgod-Code/vibe-vps-audit) | 给 AI 编程新手的一键只读 VPS 安全体检脚本（24+ 项扫描，生成可视化 HTML 报告） | [在线演示](https://sixgod-code.github.io/vibe-vps-audit/) · [查看项目](https://github.com/sixgod-Code/vibe-vps-audit) |
| [`docker-compose-sec-lint`](https://github.com/sixgod-Code/docker-compose-sec-lint) | 零依赖 `docker-compose.yml` 与 `Dockerfile` 静态安全查错工具（A–F 评分 + SARIF 2.1.0） | [查看项目](https://github.com/sixgod-Code/docker-compose-sec-lint) |
| [`uptime-edge-lite`](https://github.com/sixgod-Code/uptime-edge-lite) | 基于 Cloudflare Workers + D1 免费额度的全球网站监控与暗黑状态页 | [查看项目](https://github.com/sixgod-Code/uptime-edge-lite) |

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
