# Noctuai

**English** · [Polski](https://github.com/Noctuai/.github/blob/main/profile/README.pl.md)

**100% On-Premise Industrial AI Video Analytics for Existing CCTV Cameras** — early fire & smoke detection, highway & rail tunnel monitoring, EHS/PPE & lone-worker fall safety, plain-text prompt rules, and OCR/QR asset inspection running locally on Linux, Docker, and NVIDIA GPUs with **zero cloud dependency**.

Website: **[noctuai.com](https://noctuai.com/)** · Technical Docs: **[noctuai.com/docs](https://noctuai.com/docs/)** · Agent Skills Guide: **[noctuai.com/docs/agent-skills-and-toolkits](https://noctuai.com/docs/agent-skills-and-toolkits/)** · 30-Day Free Trial: **[noctuai.com/pricing](https://noctuai.com/pricing/)** · LinkedIn: **[linkedin.com/company/noctuaicom](https://www.linkedin.com/company/noctuaicom/)**

---

## Official Repositories

| Repository | Purpose | License |
| :--- | :--- | :---: |
| **[noctuai-skills](https://github.com/Noctuai/noctuai-skills)** | Official **AI Agent Skills & MCP Toolkit** for operating Noctuai appliances, provisioning RTSP camera fleets from YAML, configuring Milestone / Bosch BVMS / Modbus TCP bridges, and verifying air-gapped deployments (compatible with Claude Code, Google Antigravity, Cursor, Codex & Windsurf) | `Apache-2.0` |
| **[noctuai-deploy](https://github.com/Noctuai/noctuai-deploy)** | Pre-trial inspectable **Docker Compose stacks**, Dual-NIC OT bootstrap scripts, declarative VMS/PLC I/O pinout (`bridges-mapping.yaml`), output-muted Shadow-Mode (`docker-compose.shadow.yml`), CycloneDX 1.5 SBOM, and Ed25519 verification keys (`k2026-prod-01`) | `Apache-2.0` |

---

## Platform Capabilities at a Glance

- **100% Local & Air-Gap Ready:** Runs inside hardened non-root Docker containers (`read_only: true`, zero `docker.sock`, HTTPS `:8443`, authenticated MQTT TLS/mTLS `:8883`) on x86_64 Ubuntu LTS / RHEL 9 hosts with NVIDIA GPUs.
- **Battle-Tested Industrial & Tunnel Reliability:** `> 250,000` post-SAT 24/7 operational camera-hours across a 40-camera dual-bore U.S. highway tunnel (`0` false bore closures) and `5.6 s` median alarm time across 40 trials in the CNBOP-PIB high-bay fire-test hall.
- **VMS-Integrated or Standalone:** Native connectors & bridges for **Milestone XProtect** (`:9090` Analytics Events + MIP REST bookmarks), **Bosch BVMS** (`OPC UA :4840` / Virtual Inputs), **Genetec Security Center**, **SCADA Dual-Tier MQTT v2**, **Modbus TCP (`:1502`)** PLC coils, offline LAN **SMTP**, and opt-in messengers.
- **Developer-First Automation (OpenAPI 3.1 & Native MCP):** Offline interactive OpenAPI 3.1 console, declarative `cameras.yaml` fleet sync, keyset SIEM cursors, and an opt-in **Model Context Protocol (MCP)** server exposing 10 RBAC-scoped tools (`6 read_only` + `4 admin`) for on-LAN AI assistants and `n8n`.

---

## Cryptographic Release Verification (`Ed25519`)

All official Noctuai platform archives and deployment manifests are signed with pinned Ed25519 release key **`k2026-prod-01`**:

- **Public Key Fingerprint (Hex):** `dbac50d666eee1672425429569a3592def48ad06421708ec7221a15cddb11af2`
- **Hosted PEM & Checksums:** [`noctuai-k2026-prod-01.pub.pem`](https://noctuai.com/noctuai-k2026-prod-01.pub.pem) · [`SHA256SUMS.txt`](https://noctuai.com/SHA256SUMS.txt) · [`SHA256SUMS.txt.sig`](https://noctuai.com/SHA256SUMS.txt.sig)

> **Open Research Archive:** Looking for archival open-source R&D code and public datasets (`CC BY 4.0`) from EU/NCBR project `POIR.01.01.01-00-0611/20`? Visit **[github.com/noctuai-labs](https://github.com/noctuai-labs)** and **[noctuai.com/eu-projects](https://noctuai.com/eu-projects/)**.
