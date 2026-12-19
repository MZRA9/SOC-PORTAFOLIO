# Incident Analysis: Coppel Phishing Campaign — Credential Harvesting

**Case origin:** Real phishing email received by a family member on a personal Gmail account, 2026.

A credential harvesting campaign was detected impersonating Coppel, a major Mexican retail chain. The subject line generated urgency while the body content offered a fake iPhone giveaway, redirecting victims through multiple domains to capture personal data.

---

## General Incident Information

| Field | Detail |
|---|---|
| **Case ID** | INC-2026-0002 |
| **Detection Date/Time (UTC)** | April 30, 2026 — 8:22 PM |
| **Severity** | High |
| **Category** | Phishing / Credential Harvesting |
| **Classification** | True Positive |

---

## Sender Analysis

| Field | Detail |
|---|---|
| **Display Name** | Enviado por Coppel |
| **Real FROM** | `sqzjpqf[@]xswrhvb.handala.com[.]ng` |
| **Return-Path** | `sqzjpqf[@]xswrhvb.handala.com[.]ng` |
| **Recipient** | `recipient[@]gmail.com` (redacted) |
| **Subject** | Crítico: Verifica Tus Datos Ahora |
| **Delivery Vector** | Email (Gmail / Google) |

> **Note:** Display Name shows "Coppel" but the real sender domain (`handala.com.ng`) has no relationship with the company — display name spoofing technique to increase credibility with users who do not inspect the full sender address.

---

## MITRE ATT&CK Mapping

| Phase | Tactic | Technique | Description |
|---|---|---|---|
| 1 | TA0001 - Initial Access | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) Spearphishing Link | Email with malicious link initiating a multi-hop redirect chain |
| 2 | TA0002 - Execution | [T1204.001](https://attack.mitre.org/techniques/T1204/001/) User Execution: Malicious Link | Credential harvesting requires the user to interact with the survey link |

---

## Attack Vector Analysis

**Lure type:** Credential Harvesting — the attacker combines a false urgency subject line with a fake prize body content to maximize click-through rates across different victim profiles.

**Subject vs body contradiction (social engineering):**
- **Subject:** "Crítico: Verifica Tus Datos Ahora" — urgency and fear trigger
- **Real body content:** Fake iPhone giveaway survey — hook switches after the email is opened

This technique targets two distinct victim profiles simultaneously: those who respond to urgency and those who respond to rewards.

### Email Authentication

| Control | Result | Observation |
|---|---|---|
| SPF | PASS | Valid for IP `54.38.79.213` — attacker configured SPF on their own malicious domain |
| DKIM | PASS | Signed with `xswrhvb.handala.com.ng` |
| DMARC | PASS | Passes because SPF and DKIM are consistent with the attacker domain |

> **Operative lesson:** SPF/DKIM/DMARC PASS does not guarantee legitimacy. The attacker correctly configured authentication for their malicious domain. Real sender domain analysis is the determining control.

### Redirect Chain (Defanged URLs)

| Step | URL | Function |
|---|---|---|
| 1 | `sqzjpqf[@]xswrhvb.handala.com[.]ng` | Sender domain |
| 2 | `hxxp://handalal.co[.]uk` | First redirect hop |
| 3 | `hxxps://ictussequela[.]shop` | Fake survey page |
| 4a | `hxxps://quantumcommercemarketing[.]world` | Final destination A — personal data capture |
| 4b | `hxxps://hypnosisflash[.]shop` | Final destination B — active rotation domain |

> **Key finding:** Accessing the same phishing link twice yielded two different final destinations, confirming active domain rotation. Single-domain blocking is operationally insufficient — all rotation domains must be added to blocklists simultaneously.

---

## Impact Analysis

| Field | Detail |
|---|---|
| **User interaction** | None |
| **Post-compromise activity** | N/A |
| **Data at risk** | Credentials and personal data (had the user interacted) |

---

## OSINT Analysis

### Domain: `handalal.co[.]uk`

| Field | Detail |
|---|---|
| **IP** | `151.115.80.11` |
| **Owner** | Not publicly visible — WHOIS privacy active |
| **Created** | 2023-08-26 |
| **Expires** | 2026-08-26 |
| **DNS Servers** | `ns1.dyna-ns.net` / `ns2.dyna-ns.net` |

> **Observation:** Dynamic DNS (`dyna-ns.net`) is a common tactic in malicious infrastructure — it allows rapid IP destination changes to evade IP-based blocking.

**VirusTotal consensus:** Multiple engines (BitDefender, Fortinet, Sophos, Webroot) flag as phishing/malicious. Divergent results (malware vs suspicious) may indicate payload variants interpreted differently across engines.

### Domain: `quantumcommercemarketing[.]world`

| Field | Detail |
|---|---|
| **Primary IP** | `172.67.223.152` — belongs to Cloudflare (CDN/proxy) |
| **Real IP detected** | `104.21.51.65` (obtained via osintdomain.com) |

> **Observation:** Cloudflare reverse proxy conceals the real origin server, complicating attribution. The IP `104.21.51.65` is the closest indicator to the real server. This pattern is common in phishing campaigns seeking greater operational resilience.

---

## Indicators of Compromise (IOCs)

| Type | Value | Role |
|---|---|---|
| IPv4 | `54.38.79.213` | Origin IP of sending server |
| IPv4 | `151.115.80.11` | IP of `handalal.co.uk` |
| IPv4 | `104.21.51.65` | Real IP behind Cloudflare (`quantumcommercemarketing.world`) |
| Domain | `handala.com[.]ng` | Fake sender domain |
| Domain | `handalal.co[.]uk` | First redirect hop |
| Domain | `ictussequela[.]shop` | Fake survey page |
| Domain | `quantumcommercemarketing[.]world` | Final destination A — data capture |
| Domain | `hypnosisflash[.]shop` | Final destination B — active rotation |

---

## Containment & Remediation Actions

- [x] Block origin IP `54.38.79.213` at email gateway
- [x] Block domain `handala.com.ng` at email gateway and proxy
- [x] Block domain `handalal.co.uk` at email gateway and proxy
- [ ] Block domain `ictussequela.shop` at proxy/DNS/firewall
- [ ] Block domain `quantumcommercemarketing.world` at proxy/DNS/firewall
- [ ] Block domain `hypnosisflash.shop` at proxy/DNS/firewall
- [ ] Report campaign to CERT-MX
- [ ] Alert other users who may have received the same campaign

---

## Analyst Notes

The subject/body contradiction (urgency vs reward) is an intentional dual-hook technique designed to capture two distinct victim profiles with a single message.

The display name shows "Coppel" but the real sender domain (`xswrhvb.handala.com.ng`) has no relationship with the company — display name spoofing targets users who do not inspect the full sender address.

The 3-hop redirect chain combined with Cloudflare as a reverse proxy on the final destination indicates infrastructure deliberately engineered to resist blocking and attribution.

Active domain rotation between `quantumcommercemarketing[.]world` and `hypnosisflash[.]shop` was confirmed by accessing the same link twice. Blocking a single destination domain is operationally insufficient — both must be added to blocklists simultaneously.

---

*Analyst: Cristian Alejandro Romero Azucena | SOC Analyst L1*
*Report date: April — May 2026*
