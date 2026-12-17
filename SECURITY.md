# Security & Coordinated Vulnerability Disclosure Policy

Noctuai Sp. z o.o. designs on-premise computer vision infrastructure for industrial facilities, highway tunnels, and NIS2-regulated OT environments.

## Reporting a Vulnerability

Please report suspected security issues privately to **`security@noctuai.com`** (do not open public GitHub issues for unpatched vulnerabilities).

- **Initial acknowledgment:** within **1 business day**
- **Triage & severity assessment:** within **3 business days**

## Release Artifact Verification (`Ed25519` `k2026-prod-01`)

Always verify detached Ed25519 signatures before unpacking any Noctuai installer archive:

```bash
curl -fsSLO https://noctuai.com/noctuai-k2026-prod-01.pub.pem \
     -fsSLO https://noctuai.com/SHA256SUMS.txt \
     -fsSLO https://noctuai.com/SHA256SUMS.txt.sig

openssl pkeyutl -verify -pubin -inkey noctuai-k2026-prod-01.pub.pem \
  -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig
```
