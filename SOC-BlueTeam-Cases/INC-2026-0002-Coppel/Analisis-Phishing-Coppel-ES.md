# Análisis de Incidente: Campaña de Phishing Coppel

**Origen del caso:** Correo phishing real recibido por familiar en cuenta Gmail personal, 2026.

Se detectó una campaña de phishing que suplanta la identidad de Coppel. El asunto del correo generaba urgencia ("Crítico: Verifica Tus Datos Ahora") pero el contenido real ofrecía un supuesto iPhone como premio, redirigiendo al usuario a través de múltiples dominios para capturar sus datos personales.

---

## Información General del Incidente

| Campo | Detalle |
|---|---|
| **ID del Caso** | INC-2026-0002 |
| **Fecha/Hora de Detección (UTC)** | 30 de Abril, 2026 — 8:22 p.m. |
| **Severidad** | Alta |
| **Categoría** | Phishing / Credential Harvesting |
| **Clasificación** | Verdadero Positivo |

---

## Información del Remitente

| Campo | Detalle |
|---|---|
| **Display Name** | Enviado por Coppel |
| **FROM (Real)** | `sqzjpqf[@]xswrhvb.handala.com[.]ng` |
| **Return-Path** | `sqzjpqf[@]xswrhvb.handala.com[.]ng` |
| **Destinatario** | `destinatario[@]gmail.com` (redactado) |
| **Asunto** | Crítico: Verifica Tus Datos Ahora |
| **Vector de Entrega** | Email (Gmail / Google) |

> **Nota:** El Display Name muestra "Coppel" pero el dominio real del remitente (`handala.com.ng`) no tiene ninguna relación con la empresa — técnica de suplantación de Display Name para usuarios que no revisan el remitente completo.

---

## Clasificación MITRE ATT&CK

| Fase | Táctica | Técnica | Descripción |
|---|---|---|---|
| 1 | TA0001 - Initial Access | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) Spearphishing Link | Correo con enlace malicioso que inicia cadena de redirección |
| 2 | TA0002 - Execution | [T1204.001](https://attack.mitre.org/techniques/T1204/001/) User Execution: Malicious Link | El credential harvesting requiere que el usuario interactúe con el enlace |

---

## Análisis del Vector de Ataque

**Tipo de señuelo:** Credential Harvesting — el atacante combina urgencia falsa en el asunto con premio falso en el contenido para maximizar la tasa de clics.

**Contradicción asunto vs contenido (ingeniería social):**
- **Asunto:** "Crítico: Verifica Tus Datos Ahora" — genera urgencia y miedo
- **Contenido real:** Sorteo de iPhone falso con encuesta — cambia el gancho una vez abierto el correo

Esta técnica busca capturar dos perfiles de víctima: quienes responden a urgencia y quienes responden a premios.

### Autenticación de Correo

| Control | Resultado | Observación |
|---|---|---|
| SPF | PASS | Válido para IP `54.38.79.213` — el atacante configuró SPF en su propio dominio falso |
| DKIM | PASS | Firmado con dominio `xswrhvb.handala.com.ng` |
| DMARC | PASS | Pasa porque SPF y DKIM son consistentes con el dominio atacante |

> **Lección operativa:** SPF/DKIM/DMARC en PASS no garantiza legitimidad. El atacante configuró correctamente la autenticación para su dominio malicioso. El análisis del dominio real del remitente es el control determinante.

### Cadena de Redirección (URLs Defangeadas)

| Paso | URL | Función |
|---|---|---|
| 1 | `sqzjpqf[@]xswrhvb.handala.com[.]ng` | Dominio del remitente |
| 2 | `hxxp://handalal.co[.]uk` | Primera redirección |
| 3 | `hxxps://ictussequela[.]shop` | Página de encuesta falsa |
| 4a | `hxxps://quantumcommercemarketing[.]world` | Destino final (rotación A) — captura de datos personales |
| 4b | `hxxps://hypnosisflash[.]shop` | Destino final (rotación B) — dominio alternativo activo |

> **Hallazgo:** Al acceder dos veces al mismo enlace se observó rotación de dominio en el destino final. Indica infraestructura diseñada para mantener la campaña operativa si uno de los dominios es bloqueado. El bloqueo de un solo dominio de destino no es suficiente.

---

## Análisis de Impacto

| Campo | Detalle |
|---|---|
| **¿El usuario interactuó?** | No |
| **Actividad post-compromiso** | No aplica |
| **Datos en riesgo** | Credenciales y datos personales (en caso de haber interactuado) |

---

## Análisis OSINT

### Dominio: `handalal.co[.]uk`

| Campo | Detalle |
|---|---|
| **IP** | `151.115.80.11` |
| **Propietario** | No visible públicamente (privacidad WHOIS activa) |
| **Fecha de Creación** | 2023-08-26 |
| **Fecha de Expiración** | 2026-08-26 |
| **Servidores DNS** | `ns1.dyna-ns.net` / `ns2.dyna-ns.net` |

> **Observación:** El uso de DNS dinámico (`dyna-ns.net`) es una táctica común en infraestructura maliciosa — permite cambiar la IP destino rápidamente para evadir bloqueos por IP.

**VirusTotal:** Múltiples motores (BitDefender, Fortinet, Sophos, Webroot) lo marcan como phishing/malicious. Las divergencias entre motores (malware vs suspicious) pueden indicar variantes del payload interpretadas de forma diferente.

### Dominio: `quantumcommercemarketing[.]world`

| Campo | Detalle |
|---|---|
| **IP principal** | `172.67.223.152` — pertenece a Cloudflare (CDN/proxy) |
| **IP real detectada** | `104.21.51.65` (detectada vía osintdomain.com) |

> **Observación:** El uso de Cloudflare como proxy oculta la IP real del servidor de origen, dificultando la atribución. La IP `104.21.51.65` es el indicador más cercano al servidor real. Este patrón es frecuente en campañas de phishing que buscan mayor resiliencia operativa.

---

## Indicadores de Compromiso (IoCs)

| Tipo | Valor | Rol |
|---|---|---|
| IPv4 | `54.38.79.213` | IP de origen del servidor de envío |
| IPv4 | `151.115.80.11` | IP de `handalal.co.uk` |
| IPv4 | `104.21.51.65` | IP real detrás de Cloudflare (`quantumcommercemarketing.world`) |
| Dominio | `handala.com[.]ng` | Dominio del remitente falso |
| Dominio | `handalal.co[.]uk` | Primera redirección |
| Dominio | `ictussequela[.]shop` | Página de encuesta falsa |
| Dominio | `quantumcommercemarketing[.]world` | Destino final rotación A — captura de datos |
| Dominio | `hypnosisflash[.]shop` | Destino final rotación B — dominio alternativo activo |

---

## Acciones de Contención y Remediación

- [x] Bloquear IP de origen `54.38.79.213` en el gateway de correo
- [x] Bloquear dominio `handala.com.ng` en email gateway y proxy
- [x] Bloquear dominio `handalal.co.uk` en email gateway y proxy
- [ ] Bloquear dominio `ictussequela.shop` en proxy/DNS/firewall
- [ ] Bloquear dominio `quantumcommercemarketing.world` en proxy/DNS/firewall
- [ ] Bloquear dominio `hypnosisflash.shop` en proxy/DNS/firewall
- [ ] Reportar campaña al CERT-MX
- [ ] Alertar a otros usuarios que pudieran haber recibido el mismo correo

---

## Notas del Analista

La contradicción asunto/contenido (urgencia vs premio) es una técnica intencional de doble gancho diseñada para capturar distintos perfiles de víctima con un solo mensaje.

El encabezado muestra "Enviado por Coppel" pero el dominio real (`xswrhvb.handala.com.ng`) no tiene ninguna relación con la empresa — técnica de suplantación de Display Name para usuarios que no revisan el remitente completo.

La cadena de redirección de tres saltos y el uso de Cloudflare como proxy en el destino final indican infraestructura deliberadamente diseñada para dificultar el bloqueo y la atribución.

Al acceder dos veces al enlace se observó rotación entre `quantumcommercemarketing[.]world` y `hypnosisflash[.]shop`. El bloqueo de un solo dominio de destino no es operacionalmente suficiente — ambos deben agregarse a la blocklist de forma simultánea.

---

*Analista: Cristian Alejandro Romero Azucena | SOC Analyst L1*
*Fecha del reporte: Abril — Mayo 2026*
