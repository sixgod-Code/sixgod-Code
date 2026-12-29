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

> 安全优先 · 理性控本 · 实测说话 · 持续自学
