# Noctuai

[English](https://github.com/Noctuai/.github/blob/main/profile/README.md) · **Polski**

**Przemysłowa Analityka Wideo AI 100% On-Premise dla Istniejących Kamer CCTV** — wczesna detekcja ognia i dymu w halach, monitoring tuneli drogowych i kolejowych, bezpieczeństwo BHP (PPE, upadki, strefy), reguły z promptu tekstowego oraz inspekcja zdjęć OCR/QR działające lokalnie na serwerach Linux / Docker z kartami NVIDIA GPU (**bez chmury i bez dostępu do internetu**).

Strona WWW: **[noctuai.com/pl](https://noctuai.com/pl/)** · Dokumentacja: **[noctuai.com/pl/docs](https://noctuai.com/pl/docs/)** · Poradnik Skilli AI: **[noctuai.com/pl/docs/agent-skills-and-toolkits](https://noctuai.com/pl/docs/agent-skills-and-toolkits/)** · Darmowy Trial 30 Dni: **[noctuai.com/pl/pricing](https://noctuai.com/pl/pricing/)** · LinkedIn: **[linkedin.com/company/noctuaicom](https://www.linkedin.com/company/noctuaicom/)**

---

## Oficjalne repozytoria

| Repozytorium | Przeznaczenie | Licencja |
| :--- | :--- | :---: |
| **[noctuai-skills](https://github.com/Noctuai/noctuai-skills)** | Oficjalny pakiet **Skilli Agentowych AI oraz integracji MCP** do zarządzania serwerem Noctuai, synchronizacji kamer RTSP z YAML, konfiguracji mostków Milestone / Bosch BVMS / Modbus TCP i weryfikacji wdrożeń air-gap (Claude Code, Google Antigravity, Cursor, Codex, Windsurf) | `Apache-2.0` |
| **[noctuai-deploy](https://github.com/Noctuai/noctuai-deploy)** | Publiczne, audytowalne przed Trialem **pliki Docker Compose**, skrypty startowe Dual-NIC OT, macierz sygnałów VMS/PLC (`bridges-mapping.yaml`), profil `docker-compose.shadow.yml`, wykaz CycloneDX 1.5 SBOM oraz klucz publiczny Ed25519 (`k2026-prod-01`) | `Apache-2.0` |

---

## Najważniejsze cechy platformy

- **100% On-Premise i Air-Gap (RODO / NIS2):** Utwardzone kontenery Docker bez uprawnień `root` (`read_only: true`, brak `docker.sock`, HTTPS `:8443`, szyfrowany broker MQTT TLS/mTLS `:8883`) na hostach Ubuntu LTS / RHEL 9 z NVIDIA GPU.
- **Potwierdzona niezawodność przemysłowa i tunelowa:** `> 250 000` kamerogodzin pracy 24/7 po odbiorze stanowym SAT na 40 kamerach w dwunawowym tunelu autostradowym w USA (`0` fałszywych zamknięć nawy) oraz `5,6 s` mediany czasu alarmu w 40 próbach w hali poligonowej CNBOP-PIB.
- **Praca z VMS lub samodzielnie:** Natywne integracje i mostki dla **Milestone XProtect** (`:9090` XML + zakładki MIP REST), **Bosch BVMS** (`OPC UA :4840` / Virtual Inputs), **Genetec**, **SCADA MQTT v2**, cewek **PLC Modbus TCP (`:1502`)**, poczty **SMTP offline** oraz opcjonalnych komunikatorów.
- **Automatyzacja REST API (OpenAPI 3.1) i serwer MCP:** Lokalna konsola OpenAPI 3.1 działająca bez internetu, deklaratywna konfiguracja floty kamer z YAML oraz wbudowany serwer **Model Context Protocol (MCP, domyślnie wyłączony opt-in)** udostępniający 10 narzędzi RBAC (`6 read_only` + `4 admin`) dla lokalnych asystentów AI i `n8n`.

---

## Weryfikacja kryptograficzna wydań (`Ed25519`)

Wszystkie paczki instalacyjne oraz manifesty wdrożeniowe Noctuai są podpisane kluczem `Ed25519` (**`k2026-prod-01`**):

- **Odcisk klucza publicznego (Hex):** `dbac50d666eee1672425429569a3592def48ad06421708ec7221a15cddb11af2`
- **Klucz PEM i sumy SHA-256:** [`noctuai-k2026-prod-01.pub.pem`](https://noctuai.com/noctuai-k2026-prod-01.pub.pem) · [`SHA256SUMS.txt`](https://noctuai.com/SHA256SUMS.txt) · [`SHA256SUMS.txt.sig`](https://noctuai.com/SHA256SUMS.txt.sig)

> **Otwarte archiwum B+R:** Rezultaty projektu badawczego NCBR `POIR.01.01.01-00-0611/20` (zbiory danych `CC BY 4.0` i archiwalny kod badawczy) znajdują się w osobnej organizacji **[github.com/noctuai-labs](https://github.com/noctuai-labs)** oraz na stronie **[noctuai.com/pl/eu-projects](https://noctuai.com/pl/eu-projects/)**.
