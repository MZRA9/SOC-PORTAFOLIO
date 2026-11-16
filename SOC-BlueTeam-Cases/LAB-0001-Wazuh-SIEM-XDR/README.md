# SOC Home Lab: Wazuh SIEM & XDR Implementation
### End-to-End Log Pipeline, Endpoint Telemetry, Triage & CIS Hardening Assessment
**Analyst:** Cristian Alejandro Romero Azucena | Junior SOC Analyst  
**Architecture:** Single-Node Distributed Stack (Docker Engine + Windows 11 Enterprise Agent)

---

## 📌 Executive Summary / Resumen Ejecutivo

Este proyecto documenta el diseño, despliegue, configuración y casos de uso prácticos de un laboratorio de operaciones defensivas (**SOC Lab**) basado en **Wazuh 4.14 (SIEM/XDR)**.

El objetivo principal es simular la postura de monitoreo y detección de un entorno corporativo moderno:
1. **Recolección Centralizada de Telemetría:** Eventos de auditoría de Windows (`Security.evtx`, `System`, `Application`) y logs de integridad.
2. **Detección y Triage en Tiempo Real:** Detección de intentos de acceso fallidos y ataques de fuerza bruta (**Windows Event ID 4625** / **Rule ID 60122**).
3. **Mapeo MITRE ATT&CK:** Clasificación automática de eventos bajo las matrices de tácticas y técnicas adversarias.
4. **Evaluación de Cumplimiento y Hardening (SCA):** Auditoría continua del sistema contra los estándares **CIS Microsoft Windows Benchmark**.

---

## 🏛️ Arquitectura del Laboratorio / Lab Architecture

El laboratorio implementa el stack completo desacoplado mediante contenedores optimizados en Linux (WSL2 / Docker Desktop) comunicándose con agentes en hosts físicos y virtuales.

```mermaid
flowchart TD
    subgraph Monitored_Endpoints ["Monitored Endpoints"]
        A["Windows 11 Endpoint\n(Agent ID: 001)\nWazuhSvc Service"]
    end

    subgraph Wazuh_XDR_Stack ["Wazuh Docker Stack (Single-Node)"]
        B["Wazuh Manager\n(Analysis Engine & Ruleset)\nPorts: 1514 (TCP), 1515 (Auth)"]
        C["Wazuh Indexer\n(OpenSearch Engine)\nPort: 9200 (TLS)"]
        D["Wazuh Dashboard\n(SOC Triage UI)\nPort: 443 (HTTPS)"]
    end

    A -- "Encrypted Telemetry (Port 1514/TCP)" --> B
    B -- "Filebeat (JSON Alerts)" --> C
    D -- "Query / Visualizations" --> C
```

### Componentes y Especificaciones Técnicas:
* **Wazuh Manager:** Motor de decodificación y análisis de reglas correlacionadas en tiempo real.
* **Wazuh Indexer:** Motor de almacenamiento y búsqueda NoSQL basado en OpenSearch, con políticas de retención e indexación `wazuh-alerts-*`.
* **Wazuh Dashboard:** Consola de monitoreo, consulta DQL (*Dashboard Query Language*), threat hunting y visualización de eventos.
* **Wazuh Agent (`Win11-Endpoint`):** Servicio nativo `WazuhSvc` con recolección de `eventchannel`, auditoría de procesos y sockets.

---

## 📸 Evidencias de Despliegue y Operación en Vivo

### 1. Despliegue y Estado del Agente Endpoint (`Win11-Endpoint`)
Monitoreo activo del agente físico en Windows 11 enlazado al clúster Wazuh:
![Estado Activo del Agente](img/01_agent_active.jpg)
* **ID:** `001` | **Estado:** `Active` | **IP:** `127.0.0.1` | **Cluster Node:** `node01`
* **Inventario de Sistema:** Recolección de hardware, núcleos, memoria y sistema operativo (`Microsoft Windows 11 Pro for Workstations`).

---

### 2. Triage de Eventos de Seguridad: Detección de Accesos Fallidos (`Event ID 4625`)
Análisis de eventos de autenticación sospechosos simulados en el endpoint:
![Triage de Eventos en Threat Hunting](img/02_threat_hunting_events.png)
* **Regla disparada:** `Rule ID 60122` (Nivel 5) — *Logon Failure - Unknown user or bad password*.
* **Mapeo Windows EventChannel:** Correlación directa con el **Event ID 4625** de la bitácora `Security.evtx`.
* **Flujo de Triage SOC N1:** Identificación del activo (`Win11-Endpoint`), timestamp exacto, usuario objetivo y origen de la solicitud para descarte de error humano frente a patrones automatizados de fuerza bruta.

---

### 3. Evaluación de Hardening y Cumplimiento CIS Benchmark (SCA)
Auditoría continua de configuración de seguridad para reducción de superficie de ataque:
![Evaluación CIS Benchmark en SCA](img/03_cis_hardening_sca.jpg)
* **Benchmark:** *CIS Microsoft Windows 11 Enterprise Benchmark v1.0.0*.
* **Score de Seguridad:** Evaluación de 395 verificaciones técnicas (132 aprobadas, 255 reprobadas).
* **Controles Clave Auditados:** Directivas de historial de contraseñas (`26000`), longitud mínima de contraseña (`26003`) y complejidad de políticas locales de cuentas.

---

### 4. Mapeo Automático de Telemetría a MITRE ATT&CK
Correlación de eventos del sistema con tácticas y técnicas adversarias:
![Mapeo de Eventos en MITRE ATT&CK](img/04_mitre_attack_events.jpg)
* **Tácticas Identificadas:** *Defense Evasion*, *Privilege Escalation*, *Persistence*, *Impact*.
* **Técnicas Mapeadas:**
  * `T1484` (*Domain Policy Modification / Special Privileges assigned*).
  * `T1098` (*Account Manipulation / User account changed*).
  * `T1531` (*Account Access Removal / Logon failure impact*).

---

## 🚀 Flujo de Automatización del Laboratorio (CI/CD y Scripts)

Para evitar consumo innecesario de recursos del sistema cuando no se realizan ejercicios de detección, el laboratorio cuenta con scripts de automatización en PowerShell:

* `lab-up.ps1`: 
  1. Validación de condiciones de memoria del sistema.
  2. Inicialización de Docker Desktop y configuración del parámetro de kernel `vm.max_map_count=262144` en WSL2.
  3. Despliegue orquestado con `docker compose up -d`.
  4. Auto-reparación del archivo `ossec.conf` del agente hacia `127.0.0.1` e inicio automático del servicio `WazuhSvc`.
* `lab-down.ps1`:
  1. Detención limpia de contenedores (`docker compose stop`, preservando los volúmenes de OpenSearch y alertas históricas).
  2. Apagado ordenado del servicio `WazuhSvc`.
  3. `wsl --shutdown` para liberar instantáneamente toda la memoria RAM (`vmmem`).

---

## 📈 Habilidades Prácticas Desarrolladas (SOC N1 Competencies)

* **Triage de Alertas:** Filtrado y análisis de falsos positivos frente a verdaderos positivos mediante correlación temporal y análisis de procesos.
* **Sintaxis de Búsqueda:** Consultas estructuradas mediante DQL y OpenSearch Dashboards para hunting reactivo de eventos.
* **Evaluación Preventiva:** Auditoría basada en CIS Benchmarks para emisión de recomendaciones de remediación a los equipos de infraestructura.
* **Documentación Técnica:** Registro de incidentes siguiendo el estándar de las 5 W (*Who, What, When, Where, Why*) listo para escalamiento a nivel 2.
