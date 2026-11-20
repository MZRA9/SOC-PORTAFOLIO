# Mi Laboratorio SOC con Wazuh

**Por:** Cristian Romero | Estudiante de Técnico en Informática (IPN) aprendiendo análisis SOC L1  
**Entorno:** Wazuh en Docker sobre Windows 11

---

## Qué hice

Monté este laboratorio en mi propia compu para practicar lo básico de un analista SOC L1: recolectar logs de Windows, ver alertas en tiempo real, entender eventos de accesos fallidos y revisar qué tan segura o vulnerable está mi máquina según las guías CIS.

En lugar de quedarme solo con teoría de la escuela, quise ensuciarme las manos instalando Wazuh, conectando mi máquina como agente y analizando eventos reales.

---

## Cómo lo monté

Uso **Wazuh 4.14** corriendo en contenedores con **Docker** (WSL2 en Windows 11):

- **Wazuh Manager:** Recibe y procesa los eventos.
- **Wazuh Indexer:** Guarda todos los logs y alertas.
- **Wazuh Dashboard:** La interfaz web donde busco y reviso las alertas.
- **Wazuh Agent:** Instalado en mi Windows 11 físico (`Win11-Endpoint`, ID: `001`), mandando logs del visor de eventos (`Security.evtx`).

Hice dos scripts en PowerShell para no tener que prender y apagar todo a mano:
- `lab-up.ps1`: Configura la memoria en WSL2, levanta los contenedores en Docker y arranca el servicio del agente.
- `lab-down.ps1`: Detiene los contenedores y el agente sin perder datos.

---

## Problemas que tuve y cómo los arreglé

Montar esto no me salió a la primera. Me topé con varias broncas que tuve que investigar y solucionar:

1. **El Indexer no levantaba por vm.max_map_count:** Se caía al arrancar porque OpenSearch necesita más memoria virtual en el kernel de Linux. Lo solucioné subiendo `vm.max_map_count` a `262144` en WSL2 antes de iniciar Docker.
2. **El agente salía en Disconnected:** No conectaba con el Manager porque en el archivo `ossec.conf` venía configurada otra dirección. Lo arreglé con un script que lo enlaza directo al host local.
3. **Docker me comía toda la RAM:** El proceso `vmmem` de WSL2 se quedaba con casi toda la memoria de mi PC aun deteniendo los contenedores. Por eso en `lab-down.ps1` metí un `wsl --shutdown` al final para liberar la RAM de golpe cuando termino de practicar.

---

## Qué detecté

### 1. Intentos de acceso fallidos
Hice pruebas metiendo contraseñas y usuarios incorrectos a propósito en mi máquina:
- **Evento de Windows:** `Event ID 4625` en `Security.evtx`.
- **Regla disparada en Wazuh:** `Rule 60122` (Nivel 5 - *Logon Failure*).
- **Lo que analicé:** El usuario afectado, la hora exacta y el origen para distinguir entre una persona que se equivocó de contraseña y un ataque repetitivo.

![Triage de Eventos](img/02_threat_hunting_events.png)

### 2. Auditoría de seguridad (CIS Benchmark)
Le pasé el módulo SCA a mi Windows 11 usando la guía de CIS Benchmark:
- **Total de pruebas:** 395 verificaciones.
- **Aprobadas:** 132.
- **Reprobadas:** 255.
Me sirvió para ver que Windows por defecto trae muchas políticas débiles, por ejemplo en la longitud mínima y el historial de contraseñas.

![Evaluación CIS Benchmark](img/03_cis_hardening_sca.jpg)

### 3. Mapeo con MITRE ATT&CK
Wazuh fue clasificando eventos de mi equipo con tácticas y técnicas de MITRE:
- `T1484` (Modificación de directivas o privilegios especiales).
- `T1098` (Manipulación de cuentas de usuario).
- `T1531` (Fallas de acceso e impacto en cuentas).

![Eventos en MITRE](img/04_mitre_attack_events.jpg)

---

## Qué aprendí

- A moverme en la consola de Wazuh Dashboard buscando logs y filtrando alertas reales.
- Cómo se ve reflejado un `Event ID 4625` de Windows en las reglas de un SIEM.
- A resolver broncas reales de sistema (WSL2, consumo de RAM, configuración de red local) para que un lab funcione de verdad.
