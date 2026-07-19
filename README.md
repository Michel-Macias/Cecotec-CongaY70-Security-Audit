# 🛡️ Cecotec Conga Y70 — Security Audit

**IoT security assessment of the Cecotec Conga Y70 robot vacuum. Full root compromise via unauthenticated ADB, WiFi credential leakage, and SLAM map exfiltration.**

![Security Score](https://img.shields.io/badge/Security%20Score-2.5%2F10-critical)
![CVSS](https://img.shields.io/badge/CVSS-9.8-red)
![Disclosure](https://img.shields.io/badge/Disclosure-Responsible-brightgreen)
![Status](https://img.shields.io/badge/Status-Fixed%20by%20vendor-success)

---

## 📋 Overview

During a routine LAN security audit at home, I discovered that my **Cecotec Conga Y70** robot vacuum had port **5555/TCP (ADB)** wide open — no authentication, no RSA keys, nothing. Root shell in under 30 seconds.

Three critical findings emerged:

| # | Finding | CVSS | Severity |
|---|---------|------|----------|
| 1 | Unauthenticated ADB root access | **9.8** | 🔴 Critical |
| 2 | WiFi credentials in cleartext | **8.5** | 🟠 High |
| 3 | SLAM floor plan exfiltration | **7.5** | 🟠 High |

> *The robot knows your home layout better than you do — and it was sharing that with anyone on the network.*

---

## 📂 Repository Contents

```
.
├── README.md                                ← You are here
├── Informe_Tecnico_Completo_Cecotec.md       ← Full technical report (ES)
├── LinkedIn_Post_Cecotec.md                  ← LinkedIn-ready summary post
├── LICENSE                                   ← MIT
└── evidence/
    ├── mapa_LIVE.jpg                         ← SLAM map extracted from device
    ├── mapa_casa_slam.jpg                    ← Second SLAM floor plan
    ├── wpa_supplicant.conf                   ← Cleartext WiFi credentials
    └── wpa_supplicant_LIVE.conf              ← Live dump from running device
```

## 🔍 Key Details

- **Device:** Cecotec Conga Y70
- **Chipset:** Qualcomm APQ8064 (ARM)
- **OS:** Embedded Linux with Tuya IoT SDK
- **Exploit:** `adb connect <ip>:5555` → instant `uid=0`
- **CWE:** CWE-306 (Missing Authentication)
- **MITRE ATT&CK:** T1021.004 (Remote Services: ADB/SSH)

## 🛡️ Responsible Disclosure

| Date | Event |
|------|-------|
| May 2024 | Discovered during home LAN audit |
| May 2024 | Reported to Cecotec (`datos@cecotec.es`) and Tuya (`sec@tuya.com`) |
| May–Jul 2024 | Coordinated disclosure, technical report exchange |
| Jul 2024 | Vendor confirmed firmware patch deployed |

✅ **Fixed.** Cecotec released a firmware update that disables ADB in production and hardens credential storage.

## 📖 Full Report

The complete technical report is available in [`Informe_Tecnico_Completo_Cecotec.md`](./Informe_Tecnico_Completo_Cecotec.md):
- CVSS v3.1 vectors for all findings
- MITRE ATT&CK mappings
- PTES methodology breakdown
- Evidence commands and screenshots
- Two-level remediation plan (vendor + end-user)
- Verification steps

## 📢 LinkedIn Post

A shorter, story-driven version of this audit is available in [`LinkedIn_Post_Cecotec.md`](./LinkedIn_Post_Cecotec.md) — ready to copy-paste for social media.

## 👤 Author

**Michel Macias** — Systems Administrator / Cybersecurity
- 🌐 [eltecnicotidelpueblo.es](https://eltecnicotidelpueblo.es)
- 📧 contacto@eltecnicotidelpueblo.es
- 💼 [LinkedIn](https://linkedin.com/in/michel-macias)

## 📄 License

MIT — See [`LICENSE`](./LICENSE) for details.