# Incident Analysis: Coppel Phishing Campaign

**Case Origin:** Real phishing email received by a family member in a personal Gmail account (2026).

A phishing campaign spoofing the identity of Coppel was detected. The email subject line generated urgency ("Crítico: Verifica Tus Datos Ahora" / "Critical: Verify Your Details Now"), but the actual email body offered a fake iPhone prize, redirecting the user through multiple domains to harvest personal details.

---

## General Incident Information

| Field | Detail |
|---|---|
| **Case ID** | INC-2026-0002 |
| **Detection Date/Time (UTC)** | April 30, 2026 — 8:22 p.m. |
| **Severity** | High |
| **Category** | Phishing / Credential Harvesting |
| **Classification** | True Positive |

---

## Sender Information

| Field | Detail |
|---|---|
| **Display Name** | Enviado por Coppel (Sent by Coppel) |
| **FROM (Real)** | `sqzjpqf[@]xswrhvb.handala.com[.]ng` |
| **Return-Path** | `sqzjpqf[@]xswrhvb.handala.com[.]ng` |
| **Recipient** | `Maupig06[@]gmail.com` |
| **Subject** | Crítico: Verifica Tus Datos Ahora (Critical: Verify Your Details Now) |
| **Delivery Vector** | Email (Gmail / Google) |

> **Note:** The Display Name shows "Coppel" but the actual sender domain (`handala.com.ng`) has no relationship with the company. This is a spoofing technique used to build initial trust.

---

## MITRE ATT&CK Classification

| Phase | Tactic | Technique | Description |
|---|---|---|---|
| 1 | TA0001 - Initial Access | [T1566.002 - Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) | Email with a malicious link initiating a redirection chain |
| 2 | TA0002 - Execution | [T1204.001 - User Execution: Malicious Link](https://attack.mitre.org/techniques/T1204/001/) | Credential harvesting requires user interaction with the link |

---

## Attack Vector Analysis

**Lure Type:** Credential Harvesting — the attacker combines false urgency in the subject line with a fake prize in the email body to maximize the click-through rate.

**Contradiction in Subject vs Body (Social Engineering):**
- **Subject:** "Critical: Verify Your Details Now" — instills fear and urgency.
- **Body:** Fake iPhone sweepstakes with survey — changes the hook once the email is opened.

This technique aims to capture two types of victims: those who react to urgency, and those who react to prizes.

### Email Authentication

| Control | Result | Observation |
|---|---|---|
| SPF | PASS | Valid for IP `54.38.79.213` — the attacker properly configured SPF on their malicious domain |
| DKIM | PASS | Signed with domain `xswrhvb.handala.com.ng` |
| DMARC | PASS | Passes because SPF and DKIM are aligned with the sender domain |

> **Operational Lesson:** An SPF/DKIM/DMARC PASS does not guarantee legitimacy. The attacker successfully configured authentication for their domain. The domain analysis remains the key indicator.

### Redirection Chain (Defanged URLs)

| Step | URL | Function |
|---|---|---|
| 1 | `sqzjpqf[@]xswrhvb.handala.com[.]ng` | Sender Domain |
| 2 | `hxxp://handalal.co[.]uk` | First Redirection |
| 3 | `hxxps://ictussequela[.]shop` | Fake Survey Landing Page |
| 4a | `hxxps://quantumcommercemarketing[.]world` | Final Destination (Rotation A) — credential harvesting |
| 4b | `hxxps://hypnosisflash[.]shop` | Final Destination (Rotation B) — active backup domain |

> **Finding:** Double clicking the link revealed active domain rotation at the destination level. This indicates infrastructure designed to maintain operational resilience if one of the domains is blocked.

---

## Impact Analysis

| Field | Detail |
|---|---|
| **Did the user interact?** | No |
| **Post-compromise activity** | Not applicable |
| **Data at risk** | Credentials and personal details (if user had interacted) |

---

## OSINT Analysis

### Domain: `handalal.co[.]uk`

**Tool: WHOIS**

| Field | Detail |
|---|---|
| **IP** | `151.115.80.11` |
| **Extension** | `.co.uk` |
| **Registrant** | Private WHOIS active |
| **Creation Date** | 2023-08-26 |
| **Expiration Date** | 2026-08-26 |
| **Last Updated** | 2025-08-30 |
| **DNS Servers** | `ns1.dyna-ns.net` / `ns2.dyna-ns.net` |

> **Observation:** Using dynamic DNS (`dyna-ns.net`) is a common tactic in malicious infrastructure. It allows rapid IP changes to evade IP-based blocking.

**Tool: VirusTotal**

- **Consensus:** Multiple engines (BitDefender, Fortinet, Sophos, Webroot) classify the URL as phishing/malicious.
- **Discrepancies:** Some engines report it as `malware`, others as `suspicious`. This may be due to different signatures or heuristic interpretations of the landing page.
- **Implication:** Evidence confirms an active campaign with credential harvesting intent.

---

### Domain: `quantumcommercemarketing[.]world`

**Tool: WHOIS + osintdomain.com**

| Field | Detail |
|---|---|
| **Primary IP** | `172.67.223.152` — belongs to Cloudflare (CDN/proxy) |
| **Real IP Detected** | `104.21.51.65` (identified via osintdomain.com) |

> **Observation:** Using Cloudflare hides the real backend IP address, complicating takedown efforts. The real IP `104.21.51.65` detected via OSINT tools is the closest indicator to the origin host.

---

## Indicators of Compromise (IoCs)

| Type | Value | Role |
|---|---|---|
| IPv4 | `54.38.79.213` | Originating email server IP |
| IPv4 | `151.115.80.11` | IP associated with `handalal.co.uk` |
| IPv4 | `104.21.51.65` | Real IP behind Cloudflare (`quantumcommercemarketing.world`) |
| Domain | `handala.com[.]ng` | Spoofed sender domain |
| Domain | `handalal.co[.]uk` | First redirection hop |
| Domain | `ictussequela[.]shop` | Fake survey landing page |
| Domain | `quantumcommercemarketing[.]world` | Final landing page (Rotation A) |
| Domain | `hypnosisflash[.]shop` | Final landing page (Rotation B) |

---

## Containment & Remediation Actions

- [x] Block originating IP `54.38.79.213` at the email gateway
- [x] Block domain `handala.com.ng` at the email gateway and web proxy
- [x] Block domain `handalal.co.uk` at the email gateway and web proxy
- [ ] Block domain `ictussequela.shop` in DNS and web firewalls
- [ ] Block domain `quantumcommercemarketing.world` in DNS and web firewalls
- [ ] Block domain `hypnosisflash.shop` in DNS and web firewalls
- [ ] Report campaign to CERT-MX
- [ ] Alert users regarding the active campaign

---

## Analyst Notes

The email subject line instills urgency ("Critical: Verify Your Details Now"), but the email body presents a fake iPhone sweepstakes. This intentional mismatch seeks to attract different victim profiles (those motivated by fear and those motivated by reward) with a single message.

The display name indicates "Coppel", but the actual sender address (`xswrhvb.handala.com.ng`) is unrelated to the firm. This is an identity spoofing technique that relies on users not checking the sender's full address.

The three-hop redirection chain (handalal → ictussequela → destination) and Cloudflare proxy obfuscation at the final hop indicate a deliberate design to hinder blocking and takedown tracking.

The final landing page rotates between `quantumcommercemarketing[.]world` and `hypnosisflash[.]shop`. This shows dynamic destination rotation, a technique used to maintain campaign uptime even if one of the landing domains is blocked. Triage blocking must include both domains.

---

*Analyst: Cristian Alejandro Romero Azucena | SOC Analyst L1*
*Report Date: April — May 2026*
