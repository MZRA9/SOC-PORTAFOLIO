# Incident Analysis: SAT Phishing Campaign (IPN)

**Case origin:** Real phishing email targeting an institutional account at the Instituto Politécnico Nacional (IPN), 2026.

A phishing campaign was detected impersonating Mexico's Tax Authority (SAT), targeting students and attempting to trick victims into downloading fake "updated browser security plugins."

---

## General Incident Information

| Field | Detail |
|---|---|
| **Case ID** | INC-2026-0001 |
| **Detection Date** | May 15, 2026 |
| **Severity** | High |
| **Category** | Phishing / Malware Delivery |
| **MITRE ATT&CK Technique** | [T1566.002 - Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) |
| **Additional Technique** | [T1204.001 - User Execution: Malicious Link](https://attack.mitre.org/techniques/T1204/001/) |
| **Classification** | True Positive |

---

## Sender Analysis

| Field | Detail |
|---|---|
| **Display Name** | SAT / Servicio de Administración Tributaria |
| **Real FROM** | `noreplay[@]machiningandsolutions.com` |
| **Return Path** | `machiningandsolutions.com` |
| **Origin IP** | `209.172.40.232` |
| **Email Authentication** | SPF PASS / DKIM PASS / DMARC PASS / CompAuth PASS |
| **Auth Note** | Authentication PASS does **not** guarantee legitimacy — the attacker correctly configured their own malicious domain to pass all controls |
| **Phishing URL (defanged)** | `hxxps://link.mailingneubox[.]com/c/443/54b94438ba270d459d4180f56d6f9fa6d06168d621fb0fcaaed75821f15fd0329f0c9baed33abfd6` |
| **Investigated Domain** | `hxxps://link.mailingneubox[.]com` |
| **Domain Registration** | April 20, 2022 (verified via Who.is) |

---

## MITRE ATT&CK Mapping

| Phase | Tactic | Technique | Description |
|---|---|---|---|
| 1 | TA0001 - Initial Access | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) Spearphishing Link | Email with malicious link targeting IPN students |
| 2 | TA0002 - Execution | [T1204.001](https://attack.mitre.org/techniques/T1204/001/) User Execution: Malicious Link | Plugin download requires user action to execute |

---

## Indicators of Compromise (IOCs)

| Type | Value | Role |
|---|---|---|
| IPv4 | `209.172.40.232` | Origin IP of sending server |
| Domain | `machiningandsolutions.com` | Fake sender domain |
| Domain | `link.mailingneubox[.]com` | Phishing redirect domain |
| Typosquatting | `noreplay` instead of `noreply` | Automated filter evasion technique |

---

## Evasion Analysis

The attacker employed the following techniques to bypass security controls:

- **Sender typosquatting:** `noreplay` instead of `noreply` — minimal variation designed to evade exact-match text filtering rules.
- **Valid SPF/DKIM/DMARC configuration:** The malicious domain had correctly configured email authentication, allowing the message to pass automated gateway filters. This demonstrates that email authentication alone is **not sufficient** as a detection control.
- **Government entity impersonation (SAT):** Increases perceived urgency and click-through rate among the target population (students).

---

## Recommended Actions

- [ ] Block origin IP `209.172.40.232` at email gateway
- [ ] Block domain `machiningandsolutions.com` at email gateway and proxy
- [ ] Block domain `mailingneubox[.]com` at proxy/DNS/firewall
- [ ] Notify IPN student community: the SAT does **not** request browser updates via email
- [ ] Report campaign to CERT-MX and IPN security team
- [ ] Correlate in mail gateway logs to identify other recipients of the same campaign

---

## Analyst Notes

> **Affected account:** Institutional `@ipn.mx` account — the attack was specifically directed at the IPN student community.
>
> **Key phishing signal:** Despite SPF, DKIM, and DMARC all reporting PASS, the sender domain (`machiningandsolutions.com`) has no relationship with the SAT. Real sender domain verification is the most effective control in this case.
>
> **Operative lesson:** In 2025–2026 it is increasingly common for attackers to correctly configure authentication on their malicious domains to bypass email filters. Full header analysis and domain reputation checks are mandatory steps in phishing triage.

---

*Analyst: Cristian Alejandro Romero Azucena | SOC Analyst L1*
*Report date: May 2026*
