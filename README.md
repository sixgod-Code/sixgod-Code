# sixgod-Code

### 10 年运维 / SRE 实战仓库 · 居家折腾与个人提效工具集

这里记录我自己在**跨境网络、电视去广告、手机自研 AI、斐讯 N1、AMD 小主机（PVE）、H618 盒子以及云服务器防超费与安全**上的真实落地方案。所有项目都带详细中文步骤，尽量让新手照着也能一次跑通。

---

## 🌐 自建跨境网络：VPS 纯净部署与路由加速

> 思路很简单：**云端只负责把服务器搭干净，路由器负责按家里真实宽带自动测速提速**。先搭底座，再装路由插件，省心抗封。

| 顺序 | 项目 | 干什么用的 | 快速入口 |
| :---: | :--- | :--- | :--- |
| **1** | **纯净 VPS 代理部署**<br>`vps-pure-proxy-deploy` | 先把服务器搭干净：一键关掉几十个没测过的垃圾公共节点，只留直连核心协议；顺带配好 SSH 密钥防爆破，以及免费服务器 195G 流量防扣费关机保护 | [查看项目](https://github.com/sixgod-Code/vps-pure-proxy-deploy) |
| **2** | **OpenWrt 路由优选加速插件**<br>`luci-app-cfedge` | 再给路由器装加速插件（仅 ~16 KB，不占内存）：每周走家里真实宽带测出最快的 CF 入口给 VPS 加速，顺带搭一套 0 元多国 Workers 备用线，支持自动同步手机小飞机并一键生成扫码二维码 | [查看项目](https://github.com/sixgod-Code/luci-app-cfedge) · [实测报告](https://github.com/sixgod-Code/luci-app-cfedge/blob/main/docs/CFNEW_BENCHMARK_REPORT.md) |

---

## 📺 安卓智能电视：先清广告，再装直播

> 把开机全是广告、卡顿难用的客厅电视，改造成“打开就能看、老人也能轻松用”的干净大屏。

| 顺序 | 项目 | 干什么用的 | 快速入口 |
| :---: | :--- | :--- | :--- |
| **1** | **电视免 Root 删广告与换桌面**<br>`android-tv-debloat-aerial-guide` | 先给电视瘦身：不用 Root，安全卸载小米 / TCL 电视二十多个开机广告和推广软件，换成极简桌面，开机直达机顶盒，随时可以无损还原 | [查看项目](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) |
| **2** | **SixGod TV 零广告直播 App**<br>`sixgod-tv` | 再装好用的直播软件：自己写的安卓电视直播客户端，全程无广告，频道卡住几秒自动换线路，支持手势和画中画，电视和手机都能装 | [下载 v1.1.0](https://github.com/sixgod-Code/sixgod-tv/releases/tag/v1.1.0) · [查看项目](https://github.com/sixgod-Code/sixgod-tv) |

---

## 📱 手机实战：自研私密 AI 与旧机变神器

> 自己写的一套多端私有 AI 客户端，加上闲置旧手机的两种超实用玩法：桌面 AI 桌宠和随身路由器。

| 项目 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| **SixGod AI 安卓聊天客户端**<br>`sixgod-chat` | 手机直连自己搭的大模型，支持流式打字、展开思考过程、实时显示生成速度，还能让两个模型同屏对比回答 | [查看项目](https://github.com/sixgod-Code/sixgod-chat) |
| **自建私密 AI 语音对话（安卓版）**<br>`self-ai-chat` | 支持文字和实时语音聊天，语音识别和语音播报全部跑在自己机器上，不经过任何第三方云平台，完全私密 | [下载 v1.0.0](https://github.com/sixgod-Code/self-ai-chat/releases/tag/v1.0.0) · [查看项目](https://github.com/sixgod-Code/self-ai-chat) |
| **自建私密 AI 语音对话（苹果版）**<br>`self-ai-chat-ios` | iPhone 原生客户端，和安卓版一样支持私密文字、拍照识图以及 100% 离线实时语音对话 | [查看项目](https://github.com/sixgod-Code/self-ai-chat-ios) |
| **旧安卓机变赛博 AI 桌宠**<br>`cyber-desk-ai` | 把闲置旧手机立在桌边，变成 24 小时待命的发光大眼睛 AI 语音桌宠（附旁路供电方案，长期插电不鼓包） | [下载 v1.2.0](https://github.com/sixgod-Code/cyber-desk-ai/releases/tag/v1.2.0) · [查看项目](https://github.com/sixgod-Code/cyber-desk-ai) |
| **旧安卓机变随身透明路由器**<br>`android-travel-proxy-router` | 出差旅行神器：用 Root 旧安卓机开热点或接电脑 USB，连上它的手机电脑直接能看外网，不用每台设备单独装软件 | [查看项目](https://github.com/sixgod-Code/android-travel-proxy-router) |

---

## 📡 斐讯 N1 旁路由：刷机、选内核与自研插件

> 功耗仅 2W 的百元旁路由神机全套教程。配套优选加速插件见上方 **「OpenWrt 路由优选加速插件」**，更多规划中的 N1 插件见页底待办。

| 顺序 | 项目 | 干什么用的 | 快速入口 |
| :---: | :--- | :--- | :--- |
| **1** | **斐讯 N1 刷机与旁路由部署**<br>`phicomm-n1-immortalwrt-homeproxy` | 第一步刷机打底：把 ImmortalWrt 刷进 N1 内置存储，配好旁路由单臂防降速优化，以及两台 N1 的 1:1 冷备克隆方法 | [查看项目](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) |
| **2** | **HomeProxy 与 OpenClash 实测对比**<br>`homeproxy-vs-openclash-playbook` | 第二步选内核与切换：深度对比两个主流旁路由内核的内存占用、网速和稳定性，附带一套互不冲突的一键切换脚本 | [查看项目](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) |

---

## 🖥️ AMD 迷你主机（PVE）：先装系统，再跑本地 AI

> 4.6W 静音待机的客厅小主机，按顺序三步搞定：**先装 PVE 调好功耗 → 再跑满血本地大模型 → 最后用电脑客户端连上去聊天**。

| 顺序 | 项目 | 干什么用的 | 快速入口 |
| :---: | :--- | :--- | :--- |
| **1** | **AMD 小主机装 PVE 与节能调优**<br>`pve-mini-pc-homelab-guide` | 第一步打地基：从零安装 PVE，调到 4.6W 超低静音待机，加上温度功耗面板，顺手做好干净的 Ubuntu 虚拟机模板 | [查看项目](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) |
| **2** | **PVE 核显跑满血本地 AI 全栈**<br>`pve-amd-igpu-ai-hub` | 第二步搭本地 AI：在 PVE 里解锁 AMD 核显 52G 共享显存，在家直接跑满血大模型、看图识图、离线语音和匿名搜网，6 步脚本一键装完 | [查看项目](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub) · [保姆级教程](https://github.com/sixgod-Code/pve-amd-igpu-ai-hub/blob/main/README.md#%E4%BB%8E%E9%9B%B6%E5%88%B0%E4%B8%80%E5%AE%8C%E6%95%B4%E9%83%A8%E7%BD%B2%E6%95%99%E7%A8%8B%E4%BF%9D%E5%A7%86%E7%BA%A7) |
| **3** | **LumenChat 本地 AI 电脑客户端**<br>`lumen-chat` | 第三步日常使用：Windows 桌面版 + 网页版客户端，专门连家里自己搭的大模型，支持把多个模型放一起同屏盲测效果 | [下载 Releases](https://github.com/sixgod-Code/lumen-chat/releases) · [使用指南](https://github.com/sixgod-Code/lumen-chat/blob/main/docs/GUIDE.md) |

---

## 📦 全志 H618 盒子：百元低功耗 Linux 小主机

| 项目 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| **H618 刷 Armbian 进内置存储**<br>`h618-armbian-guide` | 把几十块钱的 4G+128G 千兆矿渣盒刷成 Debian Linux 小服务器，包含避坑指南、内存日志防写坏硬盘优化、多台批量刷机和存储寿命检测 | [查看项目](https://github.com/sixgod-Code/h618-armbian-guide) |

---

## ☁️ 云端服务、安全体检与防超费工具

> 平时运维云服务器和 AI 接口时攒下的实用工具：自建中转、防刷爆信用卡、上线前查漏洞、以及网络实测数据。

| 项目 | 干什么用的 | 快速入口 |
| :--- | :--- | :--- |
| **自建 AI 接口中转网关**<br>`prism-ai-gateway` | 把多家 AI 接口统一收口管理，一家报错自动切备用通道，还能设美元花销硬上限防止超支，带中文管理后台 | [查看项目](https://github.com/sixgod-Code/prism-ai-gateway) |
| **云端 AI 服务安全加固复盘**<br>`selfhosted-ai-stack-hardening` | 在云服务器上自己搭 AI 服务时，怎么把 Docker 和防火墙锁严实、不裸奔端口，同时把每个月的云账单压到最低 | [查看项目](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) |
| **服务器流量与 AI 账单熔断器**<br>`ai-bill-breaker` | 盯紧服务器月流量和各大 AI 平台账单，快超免费额度或预算时自动发告警并断网/关机，防止睡一觉被扣爆信用卡 | [查看项目](https://github.com/sixgod-Code/ai-bill-breaker) |
| **VPS 一键安全体检工具**<br>`vibe-vps-audit` | 给新手用的只读体检脚本：连上服务器跑一遍，就能查出密码登录、防火墙裸奔等 20 多项隐患，并生成直观的网页体检报告 | [在线演示](https://sixgod-code.github.io/vibe-vps-audit/) · [查看项目](https://github.com/sixgod-Code/vibe-vps-audit) |
| **Docker 配置安全查错工具**<br>`docker-compose-sec-lint` | 上线前扫一遍 `docker-compose.yml` 和 `Dockerfile`，直接揪出明文密码、权限过大、高危挂载等常见安全坑并给出评分 | [查看项目](https://github.com/sixgod-Code/docker-compose-sec-lint) |
| **0 元全球网站在线监控**<br>`uptime-edge-lite` | 用 Cloudflare 免费额度搭的网站监控和暗黑状态页，每几分钟自动巡检一次，网站挂了第一时间能发现 | [查看项目](https://github.com/sixgod-Code/uptime-edge-lite) |
| **跨境代理协议 72 小时实测看板**<br>`cross-border-ai-bench` | 连续 72 小时自动化实测对比 Reality / AnyTLS / Hy2 / CF-WS 晚高峰速度和稳定性，带在线可视化图表 | [在线看板](https://sixgod-code.github.io/cross-border-ai-bench/) · [查看项目](https://github.com/sixgod-Code/cross-border-ai-bench) |
| **指纹浏览器多端口防串号代理**<br>`adspower-proxy-playbook` | Linux 下给 AdsPower 每个环境配独立出口代理，断线自动阻断防止泄露真实 IP，顺带解决浏览器内核损坏无法启动的问题 | [查看项目](https://github.com/sixgod-Code/adspower-proxy-playbook) |

---

## 🗺️ 接下来打算做的项目（待办规划）

> 继续延续「极简、不占内存、网页点点就能用、换设备不丢配置」的思路，后面计划再给 N1 / OpenWrt 旁路由补齐这 2 个实用插件：

| 状态 | 拟定项目 | 打算解决什么问题 |
| :---: | :--- | :--- |
| 📝 规划中 | **旁路由一键调优与硬件体检插件**<br>`luci-app-bypass-tune` | 换盒子或重刷固件后，不用再翻笔记手敲一堆网卡绑核、TCP 加速和防火墙排坑命令；打开网页一键勾选保存，还能实时看芯片温度、存储磨损度和 DNS 防泄漏体检结果 |
| 📝 规划中 | **旁路由双核一键切换与防断网守护**<br>`luci-app-proxyguard` | 解决 OpenClash 和 HomeProxy 来回手动切换麻烦的问题；网页点一下自动安全切核，半夜主力节点抽风时先自动切备用节点，彻底挂死再自愈并发通知，防止家里断网 |

<details>
<summary><b>📋 点击展开查看两项待办的详细落地方案</b></summary>

### 1. 旁路由一键调优与硬件体检插件（`luci-app-bypass-tune`）
* **实现原则**：纯 Shell + 原生 LuCI2 网页，不需要 Python、不常驻后台，配置自动加入刷机保留清单。
* **页面一 · 一键体检打分**：
  * **硬件状态**：一眼看清芯片温度、可用内存、`/tmp` 占用，以及 N1 等盒子最关心的**内置存储磨损寿命**；
  * **单臂防坑自检**：自动检查是否关了 DHCP、关了单臂 NAT 降速项、开了 DNS 防污染劫持，哪里不对直接标红提醒；
  * **网络与 DNS 实测**：点一下就能验出国内网站有没有直连、海外网站有没有防污染、以及当前实际出口 IP。
* **页面二 · 一键调优保存**：
  * **网卡多核自动绑核**：自动识别网卡中断号（不写死设备型号，N1 / R3S / 其他软路由通用），一键开启多核分担与队列扩容；
  * **网络参数加速**：开关式管理 `BBR`、大缓冲区和单臂防丢包参数，重启和刷机都不丢。

### 2. 旁路由双核一键切换与防断网守护（`luci-app-proxyguard`）
* **实现原则**：定时任务驱动（默认 5 分钟查一次，平时 0 内存占用），带并发防重入锁，切换失败自动回滚。
* **页面一 · 双核一键安全互切**：
  * 自动识别机内已装的 **OpenClash** 和 **HomeProxy**；
  * 点一下就能安全切换：**先停旧内核 → 清干净残留规则 → 启新内核 → 实测外网通不通**，不通直接自动退回原内核。
* **页面二 · 分级防断网自愈**：
  * **轻度故障先切节点**：发现当前主力节点不通时，先通过接口自动切到备用加速或兜底节点，不断网、不重启；
  * **重度故障再拉起核心**：遇到核心崩溃或内存异常时，自动重启主力核心或拉起备用内核，并可选发通知提醒。

</details>

---

> 安全优先 · 理性控本 · 实测说话 · 持续折腾
