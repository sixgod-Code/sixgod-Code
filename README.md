# sixgod-Code

### 10 年运维 / SRE 实战沉淀 · 网络架构 · 私有 AI · HomeLab · 安全与控本工具

这里收录我在日常运维与居家折腾中沉淀下来的开源工具和实操手册，涵盖**跨境网络部署与加速、智能电视改造、多端私有 AI 应用、ARM 软路由与迷你主机虚拟化（PVE）以及云服务器安全控本**。所有公开项目均配有完整的中文部署与使用说明。

---

## 🌐 跨境网络部署与加速

> 云端负责部署干净稳定的多协议节点，路由端负责按本地真实宽带测速动态优选加速并补充备用通道。

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **纯净 VPS 多协议代理部署**<br>`vps-pure-proxy-deploy` | 在海外 VPS 上快速部署干净的多协议代理服务（Reality / AnyTLS / Hysteria2 / CF-WS），去除未经实测的公共节点，内置 SSH 纯密钥登录加固与月度流量超额自动停机保护（适配 GCP 永久免费机及常规 VPS） | [项目主页](https://github.com/sixgod-Code/vps-pure-proxy-deploy) |
| **OpenWrt 边缘优选与订阅插件**<br>`luci-app-cfedge` | 仅 ~16 KB 的 OpenWrt / ImmortalWrt 原生可视化插件（零常驻内存）：通过本地宽带直连实测筛选最优 Cloudflare 节点，自动为自建 VPS 加速并生成零 VPS 的 Cloudflare Workers 多国备用节点，支持 0 秒热重载 OpenClash、私有动态订阅与离线扫码文档生成 | [项目主页](https://github.com/sixgod-Code/luci-app-cfedge) · [实测报告](https://github.com/sixgod-Code/luci-app-cfedge/blob/main/docs/CFNEW_BENCHMARK_REPORT.md) |

---

## 📺 安卓智能电视改造与直播

> 先清理系统预装广告与臃肿桌面，再用路由端 Rust 聚合测活代理 + 极简纯遥控器端（或公网直连端），让老旧客厅电视也能低占用秒开流畅看直播。

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **智能电视免 Root 去广告与换桌面**<br>`android-tv-debloat-aerial-guide` | 无需 Root，通过 ADB 安全移除小米 / TCL 电视内置的广告、埋点与推广应用，替换为极简无广告桌面，支持开机直达机顶盒并保留完整一键还原方案 | [项目主页](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) |
| **OpenWrt / ImmortalWrt 轻量 IPTV 聚合代理**<br>`luci-app-iptv-hub` | 纯 Rust 静态编译（~2.7 MB / 常驻仅 ~12 MB 内存）的路由端后台直播聚合网关 + 原生 LuCI2 面板：后台定时抓源并实测筛选活线，自动重写 HLS `.m3u8` 切片零拷贝明文转发，根治老电视 Android 6.0 证书过期与卡顿问题 | [下载 v1.0.1](https://github.com/sixgod-Code/luci-app-iptv-hub/releases/tag/v1.0.1) · [项目主页](https://github.com/sixgod-Code/luci-app-iptv-hub) |
| **Local TV（极简局域网电视端）**<br>`sixgod-tv-lite` | 仅 ~2.3 MB 的纯遥控器安卓电视直播客户端（兼容 Android 6.0+ / 1 GB 内存老电视），配套 `luci-app-iptv-hub` 使用，无本地抓源与解析负担，启动直进全屏秒播、上下键换台、大字双栏台表 | [下载 v1.0.2](https://github.com/sixgod-Code/sixgod-tv-lite/releases/tag/v1.0.2) · [项目主页](https://github.com/sixgod-Code/sixgod-tv-lite) |
| **Net TV（公网直连无广告直播播放器）**<br>`sixgod-tv` | 原 SixGod TV，无广告安卓公网 IPTV 直播播放器，支持多公开直播源并发聚合、6.5 秒卡顿自动切换备用线路、全屏亮度音量手势与画中画，同时适配安卓手机与电视 | [下载 v1.1.1](https://github.com/sixgod-Code/sixgod-tv/releases/tag/v1.1.1) · [项目主页](https://github.com/sixgod-Code/sixgod-tv) |
| **SixGod 电视装机助手**<br>`sixgod-tv-installer` | 仅 81 KB 的合规电视本地 APK 装机与局域网网页快传工具（退出零后台驻留），基于官方 `FileProvider` 一键唤起原厂安装确认框，解决 TCL 等国产电视拦截静默 ADB 安装的痛点 | [下载 v1.0.0](https://github.com/sixgod-Code/sixgod-tv-installer/releases/tag/v1.0.0) · [项目主页](https://github.com/sixgod-Code/sixgod-tv-installer) |

---

## 📱 移动端私有 AI 应用与旧机改造

> 自研多端私有大模型客户端，以及将闲置安卓手机改造为桌面 AI 终端或随身路由器的完整方案。

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **SixGod AI（安卓聊天客户端）**<br>`sixgod-chat` | 轻量安卓 AI 对话应用，支持直连任意 OpenAI 兼容接口（本地或自建云端模型），提供流式输出、思考过程折叠、生成速度统计与双模型同屏对比 | [项目主页](https://github.com/sixgod-Code/sixgod-chat) |
| **自建私密 AI 语音对话（Android）**<br>`self-ai-chat` | 全链路私有化的文字与实时语音对话安卓客户端，配套本地离线语音识别与合成网关，语音数据完全不经过任何第三方云平台 | [下载 v1.0.0](https://github.com/sixgod-Code/self-ai-chat/releases/tag/v1.0.0) · [项目主页](https://github.com/sixgod-Code/self-ai-chat) |
| **自建私密 AI 语音对话（iOS）**<br>`self-ai-chat-ios` | 原生 SwiftUI 打造的 iPhone 客户端，完整支持私密文字对话、拍照识图与 100% 离线实时语音交互 | [项目主页](https://github.com/sixgod-Code/self-ai-chat-ios) |
| **赛博桌面 AI 语音伴侣**<br>`cyber-desk-ai` | 将闲置安卓手机改造为 24 小时常亮的桌面 AI 语音交互终端，配套电池旁路供电配置，避免长期插电导致电池鼓包 | [下载 v1.2.0](https://github.com/sixgod-Code/cyber-desk-ai/releases/tag/v1.2.0) · [项目主页](https://github.com/sixgod-Code/cyber-desk-ai) |
| **安卓随身透明代理路由器**<br>`android-travel-proxy-router` | 将 Root 安卓手机改造为随身透明代理路由器，通过 Wi-Fi 热点、无线中继或 USB 共享网络，接入的手机与电脑无需单独安装代理客户端 | [项目主页](https://github.com/sixgod-Code/android-travel-proxy-router) |

---

## 📡 斐讯 N1 旁路由部署与内核对比

> 低功耗 ARM64 旁路由完整实践（配套路由加速插件见上方 **「OpenWrt 边缘优选与订阅插件」**，后续计划开发的 N1 插件见页底规划）。

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **斐讯 N1 刷 ImmortalWrt 旁路由手册**<br>`phicomm-n1-immortalwrt-homeproxy` | 斐讯 N1 刷入 ImmortalWrt 至内置 eMMC 的完整教程，包含单臂旁路由防降速调优、双代理内核共存配置与双机 1:1 冷备克隆方案 | [项目主页](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) |
| **HomeProxy 与 OpenClash 深度对比**<br>`homeproxy-vs-openclash-playbook` | 实测对比 OpenWrt 旁路由两大主流内核（HomeProxy / OpenClash）的内存占用、转发性能与分流表现，附带零冲突一键热切换脚本 | [项目主页](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) |

---

## 🖥️ AMD 迷你主机（PVE）与本地私有 AI

> 按实际落地顺序组织：先完成 PVE 底层安装与节能调优，再部署本地大模型全栈服务，最后搭配桌面客户端日常使用。

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **AMD 迷你主机 PVE 安装与节能调优**<br>`pve-mini-pc-homelab-guide` | 从零在 AMD 迷你主机部署 PVE 虚拟化平台，涵盖 4.6W 低功耗静音调优、网页端硬件温度功耗监控与纯净 Ubuntu 虚拟机模板制作 | [项目主页](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) |
| **PVE 核显本地私有 AI 全栈方案**<br>`pve-amd-igpu-ai-hub` | 在 PVE 中解锁 AMD 核显 52 GB 共享显存，本地部署大语言模型、多模态识图、离线语音对话与匿名联网搜索服务，附 6 步自动化部署与压测脚本 | [项目主页](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub) · [部署教程](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub/blob/main/README.md#%E4%BB%8E%E9%9B%B6%E5%88%B0%E4%B8%80%E5%AE%8C%E6%95%B4%E9%83%A8%E7%BD%B2%E6%95%99%E7%A8%8B%E4%BF%9D%E5%A7%86%E7%BA%A7) |
| **LumenChat 本地大模型桌面客户端**<br>`lumen-chat` | 面向自建本地模型（llama.cpp / llama-swap / Ollama / vLLM）的 Windows 桌面与 Web 客户端，支持多模型同屏盲测对比与实时输出速率统计 | [下载 Releases](https://github.com/sixgod-Code/lumen-chat/releases) · [使用指南](https://github.com/sixgod-Code/lumen-chat/blob/main/docs/GUIDE.md) |

---

## 📦 全志 H618 低功耗 ARM 服务器

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **H618 盒子刷 Armbian 进内置存储**<br>`h618-armbian-guide` | 全志 H618 机顶盒（4G+128G 千兆）刷入 Armbian Linux 至内置 eMMC 的完整指南，包含硬件避坑、内存日志护盘优化、多机批量刷机与存储寿命检测脚本 | [项目主页](https://github.com/sixgod-Code/h618-armbian-guide) |

---

## ☁️ 云端服务、安全审计与成本控制工具

> 面向自建云端服务的实用工具集：AI 接口治理、预算与流量熔断、安全基线扫描以及网络长周期实测。

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **Prism AI Gateway（API 中转网关）**<br>`prism-ai-gateway` | 轻量级自建 OpenAI 兼容中转网关，支持多上游故障自动切换、美元消费硬限额保护、安全防护与中文管理后台 | [项目主页](https://github.com/sixgod-Code/prism-ai-gateway) |
| **云端 AI 工作栈安全加固与控本复盘**<br>`selfhosted-ai-stack-hardening` | 自建云端私有 AI 服务的生产安全加固手册，涵盖 Docker 网络隔离、反向代理、最小权限防火墙策略与实际成本控制复盘 | [项目主页](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) |
| **服务器流量与 AI 账单熔断器**<br>`ai-bill-breaker` | 零依赖预算与流量保护工具，实时监控服务器月度出站流量及主流 AI 平台账单，接近免费额度或预算阈值时自动告警并断网或关机 | [项目主页](https://github.com/sixgod-Code/ai-bill-breaker) |
| **VPS 只读安全体检脚本**<br>`vibe-vps-audit` | 一键式只读 Linux 服务器安全扫描脚本，自动排查 SSH 配置、开放端口、防火墙与系统基线等 20+ 项隐患并生成可视化 HTML 报告 | [在线演示](https://sixgod-code.github.io/vibe-vps-audit/) · [项目主页](https://github.com/sixgod-Code/vibe-vps-audit) |
| **Docker 配置静态安全扫描工具**<br>`docker-compose-sec-lint` | 零依赖静态检查工具，上线前扫描 `docker-compose.yml` 与 `Dockerfile` 中的明文密钥、过高权限与危险挂载等 40 项安全规则并输出评级 | [项目主页](https://github.com/sixgod-Code/docker-compose-sec-lint) |
| **无服务器全球网站监控与状态页**<br>`uptime-edge-lite` | 基于 Cloudflare Workers 与 D1 免费额度构建的全球定时拨测系统与暗黑状态页，无需独立服务器 | [项目主页](https://github.com/sixgod-Code/uptime-edge-lite) |
| **跨境代理协议 72 小时自动化压测**<br>`cross-border-ai-bench` | 连续 72 小时实测对比 Reality / AnyTLS / Hysteria2 / CF-WS 在不同时段的延迟、吞吐与稳定性，附在线交互图表看板 | [在线看板](https://sixgod-code.github.io/cross-border-ai-bench/) · [项目主页](https://github.com/sixgod-Code/cross-border-ai-bench) |
| **AdsPower 多端口独立代理实战**<br>`adspower-proxy-playbook` | Linux 下指纹浏览器与 Mihomo 一对一独立代理方案，支持断线自动阻断防止真实 IP 泄露及浏览器损坏内核无损修复 | [项目主页](https://github.com/sixgod-Code/adspower-proxy-playbook) |

---

## 🗺️ 待办规划（Roadmap）

> 延续轻量、零常驻内存、可视化操作、刷机可复现的设计标准，计划后续为 OpenWrt / ImmortalWrt 旁路由补齐以下 2 个原生插件：

| 状态 | 计划项目 | 规划说明 |
| :---: | :--- | :--- |
| 📝 规划中 | **旁路由单臂调优与硬件体检插件**<br>`luci-app-bypass-tune` | 将网卡多核绑核、TCP 参数调优与单臂防火墙校验做成可视化开关并持久化，同时提供芯片温度、内置存储寿命与 DNS 防泄漏一键体检 |
| 📝 规划中 | **旁路由双核切换与自愈守护插件**<br>`luci-app-proxyguard` | 为同时安装 OpenClash 与 HomeProxy 的旁路由提供一键互锁切核、定时外网探测、故障自动降级切节点与异常告警通知 |

<details>
<summary><b>📋 展开查看详细设计蓝图</b></summary>

### 1. 旁路由单臂调优与硬件体检插件（`luci-app-bypass-tune`）
* **设计标准**：纯 POSIX Shell + 原生 LuCI2 界面，无 Python 依赖、零常驻进程，配置自动写入 `/etc/sysupgrade.conf`。
* **体检面板**：读取芯片温度、可用内存、`/tmp` 占用及 eMMC 存储磨损度；自动核查单臂旁路由常见错配（DHCP 冲突、NAT 回流降速、DNS 53 端口劫持）；一键检测国内直连、海外防污染与实际出站 IP。
* **调优面板**：自动识别网卡实际中断号并绑定独立 CPU 核（兼容 N1 / R3S 等常见 ARM 软路由），可视化管理多核卸载（RPS/XPS/RFS）、队列扩容与 `BBR` / 缓冲区等内核参数。

### 2. 旁路由双核切换与自愈守护插件（`luci-app-proxyguard`）
* **设计标准**：基于定时任务按需巡检（平时 0 内存占用），采用原子互斥锁防止并发冲突，切换失败自动回滚。
* **双核互锁切换**：自动识别本机 OpenClash 与 HomeProxy 状态，按「停旧核 → 清理规则与端口 → 启新核 → 连通性验收」顺序安全切换，验收不通过自动恢复原核心。
* **分级防断网自愈**：连续探测异常时，先通过接口将主力流量无感切换至备用节点组；核心进程崩溃或彻底不可达时自动重启或拉起冷备内核，并支持 Webhook / 邮件状态通知。

</details>

---

> 安全优先 · 理性控本 · 实测说话 · 持续打磨
