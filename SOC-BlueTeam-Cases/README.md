# SOC Blue Team Cases

Este folder contiene reportes de análisis de incidentes realizados como SOC Analyst L1. Los casos documentan campañas reales de phishing, analizando cabeceras de correo, métodos de autenticación (SPF, DKIM, DMARC), cadenas de redirección, resultados OSINT y guías de remediación.

## Case Directory

### [INC-2026-0001] SAT Phishing Campaign (IPN)
* **Descripción:** Campaña de spearphishing que suplanta al SAT, dirigida a estudiantes del IPN para entregar plugins falsos.
* **Reportes:**
  * [Versión en Español](INC-2026-0001-SAT/Analisis-Phishing-SAT-ES.md)
  * [Versión en Inglés](INC-2026-0001-SAT/Analisis-Phishing-SAT-EN.md)

### [INC-2026-0002] Coppel Phishing Campaign
* **Descripción:** Campaña de robo de credenciales que suplanta a Coppel, usando señuelos de verificación de cuenta y sorteos falsos de iPhone con rotación dinámica de páginas.
* **Reportes:**
  * [Versión en Español](INC-2026-0002-Coppel/Analisis-Phishing-Coppel-ES.md)
  * [Versión en Inglés](INC-2026-0002-Coppel/Analisis-Phishing-Coppel-EN.md)

### [LAB-0001] Wazuh SIEM & XDR Implementation Lab
* **Descripción:** Implementación de laboratorio SOC con Wazuh 4.14 (Docker single-node + Windows 11 Endpoint). Monitoreo de integridad en tiempo real (FIM Syscheck), detección de ataques de fuerza bruta (Event ID 4625), auditoría de configuración de seguridad (CIS Benchmark SCA) y mapeo MITRE ATT&CK.
* **Documentación:**
  * [Ver Documentación Completa del Laboratorio](LAB-0001-Wazuh-SIEM-XDR/README.md)
