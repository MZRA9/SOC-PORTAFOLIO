# 🚨 Análisis de Incidente: Campaña de Phishing SAT (IPN)

**Origen del caso:** Correo phishing real dirigido a cuenta institucional del Instituto Politécnico Nacional (IPN), 2025.

Se detectó una campaña de phishing dirigida a estudiantes que suplantaba la identidad del SAT. El objetivo era engañar a la víctima para descargar supuestos "complementos de seguridad actualizados" para el navegador.

---

## 📋 Información General del Incidente

| Campo | Detalle |
|---|---|
| **ID del Caso** | INC-2026-0001 |
| **Fecha de Detección** | 15 de Mayo, 2026 |
| **Severidad** | 🔴 Alta |
| **Categoría** | Phishing / Malware Delivery |
| **Técnica MITRE ATT&CK** | [T1566.002 - Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) |
| **Técnica adicional** | [T1204.001 - User Execution: Malicious Link](https://attack.mitre.org/techniques/T1204/001/) |
| **Clasificación** | ✅ Verdadero Positivo |

---

## 📧 Información del Remitente

| Campo | Detalle |
|---|---|
| **FROM (Display Name)** | SAT / Servicio de Administración Tributaria |
| **FROM (Real)** | `noreplay[@]machiningandsolutions.com` |
| **Ruta de Retorno** | `machiningandsolutions.com` |
| **IP de Origen** | `209.172.40.232` |
| **Autenticación de Correo** | SPF ✅ / DKIM ✅ / DMARC ✅ / CompAuth ✅ |
| **Nota sobre autenticación** | Pasar SPF/DKIM/DMARC **no garantiza legitimidad** — el atacante configuró correctamente su propio dominio falso |
| **URL Phishing (defangeada)** | `hxxps://link.mailingneubox[.]com/c/443/54b94438ba270d459d4180f56d6f9fa6d06168d621fb0fcaaed75821f15fd0329f0c9baed33abfd6` |
| **Dominio Investigado** | `hxxps://link.mailingneubox[.]com` |
| **Fecha de Registro del Dominio** | 20 de Abril, 2022 (verificado vía Who.is) |

---

## 🎯 Clasificación MITRE ATT&CK

| Fase | Táctica | Técnica | Descripción |
|---|---|---|---|
| 1 | TA0001 - Initial Access | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) Spearphishing Link | Correo con enlace malicioso dirigido a estudiantes del IPN |
| 2 | TA0002 - Execution | [T1204.001](https://attack.mitre.org/techniques/T1204/001/) User Execution: Malicious Link | La descarga del "complemento" requiere acción del usuario |

---

## 🔍 Indicadores de Compromiso (IoCs)

| Tipo | Valor | Rol |
|---|---|---|
| IPv4 | `209.172.40.232` | IP de origen del servidor de envío |
| Dominio | `machiningandsolutions.com` | Dominio del remitente falso |
| Dominio | `link.mailingneubox[.]com` | Dominio de redirección phishing |
| Typosquatting | `noreplay` en lugar de `noreply` | Técnica de evasión de filtros automáticos |

---

## ⚠️ Análisis de Evasión

El atacante empleó las siguientes técnicas para evadir controles:

- **Typosquatting en el remitente:** `noreplay` en lugar de `noreply` — variación mínima diseñada para evadir reglas de filtrado basadas en texto exacto.
- **SPF/DKIM/DMARC configurados correctamente:** El dominio atacante tenía autenticación válida, lo que hace que el correo pase filtros automáticos de email gateways. Esto demuestra que la autenticación de correo **no es suficiente** como único control.
- **Suplantación de entidad gubernamental (SAT):** Aumenta la urgencia percibida y la tasa de clics en la población objetivo (estudiantes).

---

## ✅ Recomendaciones y Acciones

- [ ] Bloquear IP de origen `209.172.40.232` en el gateway de correo
- [ ] Bloquear dominio `machiningandsolutions.com` en email gateway y proxy
- [ ] Bloquear dominio `mailingneubox[.]com` en proxy/DNS/firewall
- [ ] Alertar a la comunidad estudiantil del IPN: el SAT **no solicita actualizaciones de navegador** por correo
- [ ] Reportar campaña al CERT-MX / área de seguridad del IPN
- [ ] Revisar si otros estudiantes recibieron el mismo correo (correlación en mail gateway)

---

## 📝 Notas del Analista

> **Cuenta afectada:** Cuenta institucional `@ipn.mx` — el ataque fue dirigido específicamente a la comunidad estudiantil del IPN.
>
> **Señal clave de phishing:** A pesar de que SPF, DKIM y DMARC reportan `PASS`, el dominio del remitente (`machiningandsolutions.com`) no tiene ninguna relación con el SAT. La verificación del dominio real del remitente es el control más efectivo en este caso.
>
> **Lección operativa:** En 2025-2026 es común que atacantes configuren correctamente la autenticación de sus dominios falsos para evadir filtros. El análisis del header completo y la reputación del dominio son pasos obligatorios en el triage de phishing.

---

*Analista: Cristian Alejandro Romero Azucena | SOC Analyst L1*
*Fecha del reporte: Mayo 2026*
