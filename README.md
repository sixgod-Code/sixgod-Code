# sixgod-Code

### Senior SRE · Cloud Security · Cost Optimization · Self-Hosted AI Infrastructure

I design, harden, and optimize production systems across cloud, VPS, homelab, and self-hosted AI environments.

With 10 years of Senior SRE experience, my work focuses on:

- Production security reviews, static auditing, and automated hardening
- Cloud, VPS, and AI API cost optimization
- Self-hosted AI infrastructure & OpenAI-compatible gateways
- Cross-border networking and connectivity benchmarking
- Encrypted off-site backups, edge uptime monitoring, and lightweight K3s GitOps
- Low-power homelab design and lifecycle management

> **Available for Fixed-Scope Production Hardening & Cloud Cost Audits**  
> Practical, outcome-focused reviews for VPS, cloud, homelab, and self-hosted AI environments.

---

## Featured Work

### Security, Auditing & Automated Hardening

| Repository | What it covers | Links |
|---|---|---|
| [`vibe-vps-audit`](https://github.com/sixgod-Code/vibe-vps-audit) | Zero-dependency VPS security auditing, production checks, and actionable hardening guidance | [Live Pages](https://sixgod-code.github.io/vibe-vps-audit/) · [Repository](https://github.com/sixgod-Code/vibe-vps-audit) |
| [`docker-compose-sec-lint`](https://github.com/sixgod-Code/docker-compose-sec-lint) | Zero-dependency Python static security linter for `docker-compose.yml` & `Dockerfile` with A–F scoring and SARIF 2.1.0 | [Repository](https://github.com/sixgod-Code/docker-compose-sec-lint) |
| [`sre-vps-hardening-ansible`](https://github.com/sixgod-Code/sre-vps-hardening-ansible) | 7 idempotent Ansible hardening roles for Debian 12 / Ubuntu 24.04 (SSH pre-validation, UFW, Fail2ban, BBR, Docker, Caddy) | [Repository](https://github.com/sixgod-Code/sre-vps-hardening-ansible) |
| [`nginx-caddy-waf-shield`](https://github.com/sixgod-Code/nginx-caddy-waf-shield) | Caddy v2, Nginx & Fail2ban production defense kit with zero-buffering SSE/WebSocket proxying for AI APIs | [Repository](https://github.com/sixgod-Code/nginx-caddy-waf-shield) |
| [`selfhosted-ai-stack-hardening`](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) | Security patterns and operational hardening for self-hosted AI stacks | [Repository](https://github.com/sixgod-Code/selfhosted-ai-stack-hardening) |

### Self-Hosted AI Infrastructure, Cost Guardrails & Reliability

| Repository | What it covers | Links |
|---|---|---|
| [`prism-ai-gateway`](https://github.com/sixgod-Code/prism-ai-gateway) | Self-hosted OpenAI-compatible AI API relay gateway with 429/502 failover, model alias routing, and USD budget caps | [Repository](https://github.com/sixgod-Code/prism-ai-gateway) |
| [`ai-bill-breaker`](https://github.com/sixgod-Code/ai-bill-breaker) | Linux egress & AI API budget circuit breaker (`vnstat` + hard spend limits + signed webhooks) | [Repository](https://github.com/sixgod-Code/ai-bill-breaker) |
| [`cf-r2-encrypted-backup`](https://github.com/sixgod-Code/cf-r2-encrypted-backup) | Zero-dependency atomic client-side encrypted backup CLI for Cloudflare R2 with automated `restore-drill` | [Repository](https://github.com/sixgod-Code/cf-r2-encrypted-backup) |
| [`uptime-edge-lite`](https://github.com/sixgod-Code/uptime-edge-lite) | Global HTTP/API uptime monitor & dark-mode status dashboard on Cloudflare Workers + D1 + Cron Triggers | [Repository](https://github.com/sixgod-Code/uptime-edge-lite) |

### Networking & Cross-Border Benchmarks

| Repository | What it covers | Links |
|---|---|---|
| [`cross-border-ai-bench`](https://github.com/sixgod-Code/cross-border-ai-bench) | Cross-border AI connectivity, latency, throughput, and reliability benchmarking (6 regions × 4 protocols) | [Live Dashboard](https://sixgod-code.github.io/cross-border-ai-bench/) · [Repository](https://github.com/sixgod-Code/cross-border-ai-bench) |
| [`vps-singbox-proxy-architecture`](https://github.com/sixgod-Code/vps-singbox-proxy-architecture) | VPS-based sing-box proxy architecture and deployment patterns | [Repository](https://github.com/sixgod-Code/vps-singbox-proxy-architecture) |
| [`homeproxy-vs-openclash-playbook`](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) | Practical comparison and deployment playbook for HomeProxy and OpenClash | [Repository](https://github.com/sixgod-Code/homeproxy-vs-openclash-playbook) |
| [`phicomm-n1-immortalwrt-homeproxy`](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) | Phicomm N1, ImmortalWrt, and HomeProxy deployment guidance | [Repository](https://github.com/sixgod-Code/phicomm-n1-immortalwrt-homeproxy) |

### Low-Power HomeLab, Edge K3s & Automation

| Repository | What it covers | Links |
|---|---|---|
| [`k3s-edge-homelab-gitops`](https://github.com/sixgod-Code/k3s-edge-homelab-gitops) | Hardened lightweight K3s starter kit for Mini-PCs & $5 VPS nodes (Cloudflare Tunnel, NetworkPolicy, VictoriaMetrics) | [Repository](https://github.com/sixgod-Code/k3s-edge-homelab-gitops) |
| [`pve-mini-pc-homelab-guide`](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) | Proxmox VE homelab design for compact, low-power mini PCs | [Repository](https://github.com/sixgod-Code/pve-mini-pc-homelab-guide) |
| [`h618-armbian-guide`](https://github.com/sixgod-Code/h618-armbian-guide) | Armbian setup, tuning, and practical deployment guidance for H618 devices | [Repository](https://github.com/sixgod-Code/h618-armbian-guide) |
| [`android-tv-debloat-aerial-guide`](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) | Android TV debloating and Aerial-based lightweight media setups | [Repository](https://github.com/sixgod-Code/android-tv-debloat-aerial-guide) |
| [`github-repo-watcher`](https://github.com/sixgod-Code/github-repo-watcher) | Lightweight repository monitoring and automation workflows | [Repository](https://github.com/sixgod-Code/github-repo-watcher) |

---

## What I Bring to Production

- **Security-first operations** — reduce attack surface without adding unnecessary complexity
- **Cost-aware architecture** — identify waste, right-size infrastructure, and improve utilization
- **Reliable automation** — make recurring operational work observable and repeatable
- **Measured networking** — benchmark real-world performance instead of relying on assumptions
- **Self-hosting pragmatism** — balance privacy, performance, maintenance, and total cost of ownership
- **Clear documentation** — turn complex infrastructure decisions into usable runbooks and playbooks

---

## Engagement Scope

Best suited for fixed-scope work such as:

- VPS and cloud security audits
- Production hardening reviews & Ansible baseline automation
- Cloud cost and AI API efficiency audits
- Self-hosted AI stack & AI gateway reviews
- Network architecture and cross-border performance benchmarking
- Homelab and lightweight K3s infrastructure planning
- Operational runbooks, remediation plans, and deployment playbooks

---

## Connect

- GitHub: [@sixgod-Code](https://github.com/sixgod-Code)
- Projects: Browse the repositories above
- Collaboration: Open an issue or start a discussion in the relevant repository

> Build securely. Spend intentionally. Operate reliably.
