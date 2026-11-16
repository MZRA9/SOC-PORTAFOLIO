# SOC & Blue Team Case Studies
### Cristian Alejandro Romero Azucena | SOC Analyst L1

Repositorio de análisis técnicos de incidentes reales de seguridad, documentados siguiendo metodologías profesionales de respuesta a incidentes. Todos los casos son verdaderos positivos detectados en entornos reales — no laboratorios simulados.

---

## Analyst Profile

- Fortinet Certified Fundamentals (FCF) — Cybersecurity
- BTL1 — Security Blue Team Level 1 (in progress)
- Specialization: Phishing triage, IOC extraction, MITRE ATT&CK mapping
- GitHub: github.com/MZRA9 | Email: cr1st14n1807@gmail.com

---

## 1. Phishing & Spearphishing Incident Analysis / Análisis de Incidentes de Phishing

Structured incident reports covering real-world credential harvesting and malware delivery campaigns, including full email header analysis, IOC extraction, MITRE ATT&CK TTP mapping, and SOC-ready escalation documentation.

---

### INC-2026-0001 — SAT Phishing Campaign targeting IPN institutional accounts
**Severity:** High | **Classification:** True Positive | **Technique:** T1566.002, T1204.001

**Key findings:**
- Attacker configured SPF/DKIM/DMARC correctly on malicious domain to bypass email gateway filters — authentication pass status used as evasion technique
- Typosquatting on sender address: `noreplay` instead of `noreply` to evade exact-match filtering rules
- Full IOC extraction: origin IP, sender domain, phishing redirect domain
- Complete MITRE ATT&CK mapping: Initial Access (T1566.002) and Execution (T1204.001)

[Ver reporte completo](./SOC-BlueTeam-Cases/INC-2026-0001-SAT/Analisis-Phishing-SAT-ES.md) | [English Version (EN)](./SOC-BlueTeam-Cases/INC-2026-0001-SAT/Analisis-Phishing-SAT-EN.md)

---

### INC-2026-0002 — Coppel Brand Impersonation — Credential Harvesting Campaign
**Severity:** High | **Classification:** True Positive | **Technique:** T1566.002, T1204.001

**Key findings:**
- Dual social engineering: urgency-based subject line combined with reward-based body content — designed to capture two distinct victim profiles with a single message
- 3-hop redirect chain with active domain rotation between two final destinations — single-domain blocking is insufficient
- Cloudflare used as reverse proxy to conceal real server infrastructure; real origin IP obtained via OSINT tooling
- Dynamic DNS (dyna-ns.net) on redirect infrastructure — enables rapid IP rotation to evade IP-based blocking
- 8 IOCs extracted and documented: 3 IPs, 5 domains

[Ver reporte completo](./SOC-BlueTeam-Cases/INC-2026-0002-Coppel/Analisis-Phishing-Coppel-ES.md) | [English Version (EN)](./SOC-BlueTeam-Cases/INC-2026-0002-Coppel/Analisis-Phishing-Coppel-EN.md)

---

## 2. SOC Detection & Engineering Lab / Laboratorio de Detección e Implementación SIEM

Documentación técnica del despliegue, arquitectura y ejercicios prácticos de detección utilizando **Wazuh SIEM & XDR** en entornos híbridos (Docker + Windows 11 Endpoint).

### LAB-0001 — Wazuh SIEM & XDR: Endpoint Telemetry, FIM & CIS Hardening
**Domain:** Security Monitoring, Threat Hunting & Compliance | **Stack:** Wazuh 4.14, OpenSearch, Docker, Windows EventChannel

**Key capabilities:**
- **Real-Time FIM (Syscheck):** Monitoreo activo de persistencia en la carpeta Startup de Windows (`T1547.001`), capturando adición, modificación y hashes criptográficos (MD5/SHA256).
- **Authentication Triage (Event ID 4625):** Detección y análisis de intentos de fuerza bruta (`T1110`) correlacionando origen, usuario y activo atacado.
- **CIS Benchmark Hardening (SCA):** Auditoría automatizada de directivas de seguridad para reducción de superficie de ataque.
- **Resource Automation:** Scripts automatizados para inicio, apagado y gestión de memoria RAM para laboratorios locales.

[Ver documentación técnica del laboratorio](./SOC-BlueTeam-Cases/LAB-0001-Wazuh-SIEM-XDR/README.md)

---

## Methodology / Metodología

Each report follows a structured SOC incident analysis format:

1. Incident classification and severity rating
2. Sender and email header analysis
3. MITRE ATT&CK TTP mapping
4. IOC extraction and documentation
5. OSINT investigation of attacker infrastructure
6. Containment and remediation recommendations

---

## Tools Used

- Email header analysis: manual inspection + MXToolbox
- Domain intelligence: WHOIS, osintdomain.com
- Threat reputation: VirusTotal
- Framework: MITRE ATT&CK
- URL defanging applied to all malicious indicators per industry standard
