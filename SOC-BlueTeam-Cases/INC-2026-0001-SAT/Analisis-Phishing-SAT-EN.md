# 🚨 Incident Analysis: SAT Phishing Campaign (IPN)

**Case Origin:** Real phishing email sent to an institutional email account of the Instituto Politécnico Nacional (IPN), 2025.

A phishing campaign targeting students that spoofed the SAT (Mexico's Tax Administration Service) was detected. The objective was to trick the victim into downloading supposed "updated security plug-ins" for their browser.

---

## 📋 General Incident Information

| Field | Detail |
|---|---|
| **Case ID** | INC-2026-0001 |
| **Detection Date** | May 15, 2026 |
| **Severity** | 🔴 High |
| **Category** | Phishing / Malware Delivery |
| **MITRE ATT&CK Technique** | [T1566.002 - Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) |
| **Additional Technique** | [T1204.001 - User Execution: Malicious Link](https://attack.mitre.org/techniques/T1204/001/) |
| **Classification** | ✅ True Positive |

---

## 📧 Sender Information

| Field | Detail |
|---|---|
| **FROM (Display Name)** | SAT / Servicio de Administración Tributaria |
| **FROM (Real)** | `noreplay[@]machiningandsolutions.com` |
| **Return-Path** | `machiningandsolutions.com` |
| **Originating IP** | `209.172.40.232` |
| **Email Authentication** | SPF ✅ / DKIM ✅ / DMARC ✅ / CompAuth ✅ |
| **Note on Authentication** | Passing SPF/DKIM/DMARC **does not guarantee legitimacy** — the attacker properly configured their own malicious domain. |
| **Phishing URL (Defanged)** | `hxxps://link.mailingneubox[.]com/c/443/54b94438ba270d459d4180f56d6f9fa6d06168d621fb0fcaaed75821f15fd0329f0c9baed33abfd6` |
| **Investigated Domain** | `hxxps://link.mailingneubox[.]com` |
| **Domain Registration Date** | April 20, 2022 (verified via Who.is) |

---

## 🎯 MITRE ATT&CK Classification

| Phase | Tactic | Technique | Description |
|---|---|---|---|
| 1 | TA0001 - Initial Access | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) Spearphishing Link | Email containing a malicious link directed at IPN students |
| 2 | TA0002 - Execution | [T1204.001](https://attack.mitre.org/techniques/T1204/001/) User Execution: Malicious Link | Downloading the "plug-in" requires action from the user |

---

## 🔍 Indicators of Compromise (IoCs)

| Type | Value | Role |
|---|---|---|
| IPv4 | `209.172.40.232` | Originating sender mail server IP |
| Domain | `machiningandsolutions.com` | Spoofed sender domain |
| Domain | `link.mailingneubox[.]com` | Phishing redirection domain |
| Typosquatting | `noreplay` instead of `noreply` | Evasion technique for automated filters |

---

## ⚠️ Evasion Analysis

The attacker employed the following techniques to bypass security controls:

- **Typosquatting in the Sender:** `noreplay` instead of `noreply` — a minor spelling variation designed to bypass text-based automated filters.
- **Properly Configured SPF/DKIM/DMARC:** The malicious domain had valid authentication records, allowing the email to bypass automatic filters on email gateways. This highlights that email authentication is **not sufficient** as a single control.
- **Government Entity Spoofing (SAT):** Increases the perceived urgency and the click-through rate in the target demographic (students).

---

## ✅ Recommendations and Actions

- [ ] Block originating IP `209.172.40.232` at the email gateway
- [ ] Block domain `machiningandsolutions.com` at the email gateway and proxy
- [ ] Block domain `mailingneubox[.]com` on proxy/DNS/firewall level
- [ ] Alert the IPN student community: the SAT **never requests browser updates** via email
- [ ] Report campaign to CERT-MX / IPN Security Team
- [ ] Scan mail gateway logs to verify if other students received the same email (correlation)

---

## 📝 Analyst Notes

> **Affected Account:** Institutional account `@ipn.mx` — the attack targeted the IPN student community.
>
> **Key Phishing Indicator:** Despite SPF, DKIM, and DMARC reporting `PASS`, the sender's real domain (`machiningandsolutions.com`) has no relation to the SAT. Verifying the actual sender domain is the most effective control in this scenario.
>
> **Operational Lesson:** In 2025-2026, it is common for attackers to correctly configure authentication for their malicious domains to bypass filters. Reviewing full email headers and domain reputation are mandatory steps in phishing triage.

---

*Analyst: Cristian Alejandro Romero Azucena | SOC Analyst L1*
*Report Date: May 2026*
