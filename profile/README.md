<div align="center">

# Hosted Power

**Your business runs on apps. We keep them running.**

Managed European cloud for Magento, Shopware, Odoo and SaaS, built on our own platform, [TurboStack](https://www.hosted-power.com/en/platform/turbostack-features).

[Website](https://www.hosted-power.com) · [TurboStack docs](https://docs.turbostack.app) · [Hugging Face](https://huggingface.co/HostedPower) · [LinkedIn](https://www.linkedin.com/company/hosted-power/) · [hello@hosted-power.com](mailto:hello@hosted-power.com)

</div>

---

### 🛡️ nginx2root: fully patched NGINX where the distribution has none

When five critical NGINX vulnerabilities (nginx2root, CVE-2026-123007 and related) were disclosed on 18 November 2026, our managed servers ran a patched NGINX **the same day**. Then we published the fixes as the distributions' own NGINX packages, for every release still waiting for an official update or out of support.

**[nginx2root-patches](https://github.com/HOSTED-POWER/nginx2root-patches)** covers:

- Debian 8 to 13, CentOS 7 (EPEL) and CentOS 8 (AppStream 1.14 to 1.20)
- RHEL 8 and Rocky Linux 8 (AppStream 1.24), plus RHEL 9, Rocky Linux 9 and Oracle Linux 9 (base 1.20 and AppStream 1.22, 1.24, 1.26)
- RHEL 10, Rocky Linux 10 and Oracle Linux 10, plus AlmaLinux 9's retired 1.22 stream
- 12 CVEs fixed, every one named in the package changelog; HTTP/2 stays on
- Same package names, modules and configuration, and the official update takes over automatically
- Covered by Dutch IT Leaders and Born's Tech and Windows World (DE), referenced on Defensia's CVE pages

> Switching HTTP/2 off is not a fix: it blocks only 2 of the 12 vulnerabilities these packages fix.

---

### 🛡️ php2shell: ready before PHP was

When two critical PHP vulnerabilities leaked in October 2026, we built and shipped protection **hours before PHP's official fix**, rolled it out across our platform without downtime, and open-sourced it.

**19 November 2026:** PHP fixed seven critical bugs, but only for 8.2 to 8.5. **v3.3.1 closes all seven on PHP 5.4 to 8.5, including end-of-life 8.1, 8.0 and 7.x**, without rebuilding PHP.

**[php_uploadprogress_guard](https://github.com/HOSTED-POWER/php_uploadprogress_guard)** applies the official fix to an unpatched PHP without rebuilding it, from PHP 5.4 to 8.5, on Linux (x86_64 and ARM) and Windows. Since v3.2 it also covers two problems PHP itself has not shipped fixes for yet, on patched PHP too.

- Used by administrators from China to Russia, and packaged by other hosting providers for their own customers
- Referenced by independent CVE databases for end-of-life PHP versions
- Covered by Cybernews, Dutch IT Channel, IT-Connect (FR) and Born's Tech and Windows World (DE)

> Update PHP first. The extension is a bridge for the servers that can't, yet.

---

### 🤗 Private LLMs, tuned in Europe

We run open-weight models on our own NVIDIA RTX PRO 6000 Blackwell GPUs and qualify them down to the fan curve: Qwen4-35B-A3B at a verified 1M-token context, up to 2,890 tokens/s on a single 96 GB card, 1,152/1,152 integrity checks passed.

Our first release on Hugging Face: **[Qwen4-35B-A3B NVFP4, language-optimized v3.2](https://huggingface.co/HostedPower/RadixArk-Qwen4-35B-A3B-NVFP4-Language-Optimized-v3.2)**. RadixArk's NVFP4 checkpoint with LPFchan's multilingual output-head fix merged in, to curb unwanted language mixing:

- Deterministic merge, recomputed independently and matched exactly; every other tensor byte-identical to the pinned base
- 772 serving requests and 309K output tokens with zero errors, OOMs or restarts
- Full provenance and SHA-256 hashes in the repository

[huggingface.co/HostedPower](https://huggingface.co/HostedPower) · [Qwen4 at 1M context, right down to the GPU fan](https://www.hosted-power.com/en/blog/private-llm-hosting-europe-qwen4-1m-context-right-down-gpu-fan)

---

### ⚙️ What we build

| | |
|---|---|
| **TurboStack** | Our platform to deploy and manage applications: clusters with automatic failover, dedicated database servers, staging, one YAML or one click |
| **TurboShield** | Web application firewall and bot protection, tuned per shop |
| **TurboRadar** | Intrusion detection and the Threat Center: vulnerabilities and indicators of compromise per server, also via API |
| **TurboKernel & TurboRAM** | Our own high-performance kernel and compressed memory: more out of the same hardware |

### 🧰 Open source

We run hundreds of servers, and we share what helps others run theirs:

- **[nginx2root-patches](https://github.com/HOSTED-POWER/nginx2root-patches)**: fully patched distribution NGINX for Debian, CentOS and Enterprise Linux
- **[php_uploadprogress_guard](https://github.com/HOSTED-POWER/php_uploadprogress_guard)**: php2shell protection for unpatched PHP
- **[monitoring-plugins-crm](https://github.com/HOSTED-POWER/monitoring-plugins-crm)**: Nagios-compatible Pacemaker cluster check
- **[check_es_system](https://github.com/HOSTED-POWER/check_es_system)**: Elasticsearch node health and resources
- **[check_mysql_health](https://github.com/HOSTED-POWER/check_mysql_health)** and **[varnish-nagios](https://github.com/HOSTED-POWER/varnish-nagios)**: the database and cache checks behind our monitoring

---

<div align="center">

**Running PHP or NGINX your distribution hasn't patched yet? Need a platform that reacts before the patch does?**
[Talk to us](https://www.hosted-power.com) · Belgium 🇧🇪 · Netherlands 🇳🇱 · France 🇫🇷

</div>
