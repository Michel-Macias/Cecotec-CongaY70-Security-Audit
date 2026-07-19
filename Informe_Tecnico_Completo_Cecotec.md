# 🛡️ Informe Técnico de Seguridad IoT: Cecotec Conga Y70

**Documento:** NEX-SEC-2024-001-FULL
**Fecha:** Mayo 2024
**Clasificación:** PÚBLICO (divulgación completada)
**Auditor:** Michel Macias — Administrador de Sistemas / Ciberseguridad

---

## 1. Resumen Ejecutivo

Se realizó una auditoría de seguridad ofensiva sobre el robot aspirador **Cecotec Conga Y70** (activo `192.168.1.107`) en una red LAN doméstica. El dispositivo, basado en una distribución Linux ARM con conectividad gestionada por la plataforma **Tuya IoT**, presentaba el puerto **5555/TCP (ADB)** abierto y sin autenticación.

**Resultado:** compromiso total del dispositivo con privilegios `root` en menos de 30 segundos, exfiltración de credenciales WiFi en texto plano, y extracción de mapas de navegación (SLAM) que revelan la distribución completa de la vivienda.

### 📊 Distribución de Severidad

| Severidad | Cantidad | Hallazgos |
|:---|:---:|:---|
| 🔴 Crítico (9.0–10.0) | 1 | ADB sin autenticación — Root remoto |
| 🟠 Alto (7.0–8.9) | 2 | Credenciales WiFi en texto plano + Exfiltración SLAM |
| 🟡 Medio (4.0–6.9) | 0 | — |
| 🔵 Bajo (0.1–3.9) | 0 | — |

### Security Posture Score: **2.5 / 10**

El dispositivo falla en principios básicos de «Security by Design»: servicio de depuración activo en producción, credenciales sin cifrar, y datos de privacidad del hogar accesibles sin restricción.

---

## 2. Alcance y Metodología

### 2.1 Activo auditado

- **Dispositivo:** Cecotec Conga Y70 (robot aspirador)
- **Hostname:** `AROBOT`
- **IP:** `192.168.1.107`
- **Arquitectura:** ARM — Qualcomm APQ8064
- **Sistema operativo:** Linux embebido con stack Tuya IoT SDK
- **Entorno de ataque:** Contenedor Docker Kali Linux (`kali-lab`)

### 2.2 Metodología

La auditoría siguió las fases del estándar **PTES (Penetration Testing Execution Standard)**:

1. **Reconocimiento:** Escaneo de red con `nmap` sobre el segmento `192.168.1.0/24`
2. **Enumeración:** Identificación de servicios y fingerprinting del dispositivo
3. **Explotación:** Conexión ADB sin autenticación → shell root
4. **Post-explotación:** Exfiltración de credenciales, mapas SLAM y análisis del sistema de archivos
5. **Reporte:** Documentación de hallazgos, CVSS, MITRE ATT&CK y plan de remediación

### 2.3 Herramientas

| Herramienta | Uso |
|:---|:---|
| **Nmap** | Descubrimiento y escaneo de puertos |
| **ADB (Android Debug Bridge)** | Conexión, shell remota y exfiltración de archivos (`adb pull`) |
| **Kali Linux (Docker)** | Entorno de ataque aislado |

---

## 3. Hallazgos Detallados

### 🆔 NEX-IOT-001 — Acceso Administrativo No Autenticado (ADB)

| Campo | Valor |
|:---|:---|
| **Severidad** | 🔴 Crítico |
| **CVSS v3.1** | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| **Puntuación** | **9.8** |
| **CWE** | CWE-306: Missing Authentication for Critical Function |
| **MITRE ATT&CK** | [T1021.004](https://attack.mitre.org/techniques/T1021/004/) — Remote Services: SSH/ADB |

**Descripción:** El servicio `adbd` se ejecuta por defecto al inicio del sistema y escucha en el puerto 5555/TCP en todas las interfaces de red. No requiere autenticación mediante claves RSA ni ningún otro mecanismo, otorgando acceso inmediato con privilegios `root` (`uid=0`).

**Evidencia:**

```bash
# Reconocimiento inicial
nmap -p 5555 192.168.1.107

PORT     STATE SERVICE
5555/tcp open  freeciv

# Conexión sin autenticación
adb connect 192.168.1.107
# connected to 192.168.1.107:5555

adb shell id
# uid=0(root) gid=0(root) groups=0(root)
```

**Impacto:**

- Control total del sistema de archivos, procesos y hardware
- Capacidad de instalar malware persistente
- Uso del robot como pivote hacia la red doméstica
- Acceso a altavoz integrado: posible emitir audio arbitrario
- Si el hardware incluye micrófono: posible interceptar conversaciones en el hogar

**Validación adicional:** En una prueba controlada, se utilizó el acceso root para emitir un mensaje de voz pregrabado a través del altavoz del robot, confirmando el control total sobre los periféricos de audio del dispositivo.

---

### 🆔 NEX-IOT-002 — Almacenamiento de Credenciales WiFi en Texto Plano

| Campo | Valor |
|:---|:---|
| **Severidad** | 🟠 Alto |
| **CVSS v3.1** | `AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:N/A:N` |
| **Puntuación** | **8.5** |
| **CWE** | CWE-312: Cleartext Storage of Sensitive Information |
| **MITRE ATT&CK** | [T1552.001](https://attack.mitre.org/techniques/T1552/001/) — Unsecured Credentials: Credentials in Files |

**Descripción:** El archivo de configuración del suplicante WiFi se almacena en texto plano en la ruta `/tmp/config/wpa_supplicant.conf`, accesible sin restricciones desde una shell root.

**Evidencia:**

```bash
cat /tmp/config/wpa_supplicant.conf

network={
    ssid="MI_RED_DOMESTICA"
    psk="PasswordSegura123!"
    key_mgmt=WPA-PSK
}
```

**Impacto:**

- **Movimiento lateral (Pivoting):** Un atacante que comprometa el robot —típicamente ubicado en la VLAN IoT o red de invitados— obtiene las credenciales de la red principal del hogar, evadiendo la segmentación de red.
- Permite conectarse a la red doméstica y atacar otros activos: PCs, NAS, cámaras IP, sistemas de alarma.
- Las credenciales persisten aunque el usuario cambie la contraseña desde otro dispositivo.

---

### 🆔 NEX-IOT-003 — Exfiltración de Mapas de Privacidad (SLAM)

| Campo | Valor |
|:---|:---|
| **Severidad** | 🟠 Alto |
| **CVSS v3.1** | `AV:L/AC:L/PR:H/UI:N/S:U/C:H/I:N/A:N` |
| **Puntuación** | **7.5** |
| **CWE** | CWE-200: Exposure of Sensitive Information |
| **MITRE ATT&CK** | [T1602](https://attack.mitre.org/techniques/T1602/) — Data from Information Repositories |

**Descripción:** El robot utiliza tecnología **vSLAM (Visual Simultaneous Localization and Mapping)** para navegar por la vivienda. Los mapas generados se almacenan como imágenes legibles en el directorio `/data/log/dynamic_debug/`, sin cifrado ni restricciones de acceso.

**Evidencia:**

```bash
ls /data/log/dynamic_debug/
# saved_map_0.jpg  saved_map_1.jpg  ...

adb pull /data/log/dynamic_debug/saved_map_0.jpg ./evidence/
# /data/log/dynamic_debug/saved_map_0.jpg: 1 file pulled, 0 skipped
```

**Evidencia visual:**

![Mapa SLAM extraído](evidence/mapa_LIVE.jpg)
*Reconstrucción del plano de la vivienda extraído del directorio de logs del robot.*

![Mapa SLAM alternativo](evidence/mapa_casa_slam.jpg)
*Segundo mapa que revela distribución de muebles y dimensiones exactas de las habitaciones.*

**Impacto:**

- Violación grave de la privacidad física del hogar
- Los mapas revelan: dimensiones exactas de la vivienda, distribución de muebles, ubicación de obstáculos y patrones de circulación
- Información valiosa para ingeniería social, planificación de intrusiones físicas o perfilado de hábitos
- Datos que el usuario nunca autorizó explícitamente a almacenar de forma accesible

---

## 4. Plan de Remediación

### 4.1 Medidas a nivel de dispositivo (Fabricante)

| Acción | Prioridad | Detalle |
|:---|:---:|:---|
| Deshabilitar ADB en producción | 🔴 Crítica | El firmware de fábrica **no debe incluir `adbd` activo**. El servicio solo debe activarse en modo recuperación/diagnóstico con autenticación RSA obligatoria |
| Cifrar credenciales WiFi | 🟠 Alta | Utilizar almacenamiento seguro (keystore) o cifrado de la partición `/tmp/config/` con claves derivadas del hardware (TEE si disponible) |
| Cifrar mapas SLAM | 🟠 Alta | Los mapas de navegación deben almacenarse cifrados en reposo y eliminarse localmente tras la sincronización con la nube |
| Implementar WPA3-SAE | 🟡 Media | Migrar el stack WiFi a WPA3 con Simultaneous Authentication of Equals |

**Nota:** Durante la auditoría se descubrió un mecanismo nativo de hardening en el script `/robot/sys/adbd.sh`:

```bash
if [ -f "/config/disable_adbd" ];then
    log "/config/disable_adbd exist, exit"
    exit 0
fi
```

El firmware permite desactivar ADB de forma limpia creando el archivo indicador `/config/disable_adbd`. El fabricante incluyó el mecanismo pero **no lo activó por defecto**.

### 4.2 Medidas a nivel de red (Usuario / Empresa)

| Medida | Descripción |
|:---|:---|
| **VLAN separada para IoT** | Crear una VLAN específica (ID 20 recomendado) para dispositivos domóticos. Configurar reglas de firewall: la VLAN IoT **no puede iniciar conexiones** hacia la VLAN principal ni de gestión |
| **AP Isolation** | Activar «Client Isolation» en el SSID de IoT para impedir tráfico este-oeste entre dispositivos conectados al mismo punto de acceso |
| **Zero Trust doméstico** | Ningún dispositivo confía en otro solo por compartir red. Cada activo se trata como potencialmente comprometido |
| **Monitorización de tráfico** | Restringir el acceso a internet del robot únicamente a los endpoints oficiales de Tuya/Cecotec. Bloquear el resto |

### 4.3 Verificación post-remediación

```bash
# Verificar que ADB ya no responde
nmap -p 5555 192.168.1.107
# Esperado: filtered o closed

# Verificar conectividad desde VLAN IoT a VLAN principal
ping -c 1 192.168.1.1
# Esperado: Destination Host Unreachable (si el firewall bloquea correctamente)
```

---

## 5. Divulgación Responsable

### Cronología

| Fecha | Evento |
|:---|:---|
| Mayo 2024 | Descubrimiento de la vulnerabilidad durante auditoría LAN doméstica |
| Mayo 2024 | Primer contacto con Cecotec (`datos@cecotec.es`) y Tuya (`sec@tuya.com`) |
| Mayo – Julio 2024 | Proceso de divulgación coordinada. Intercambio de informe técnico detallado |
| Julio 2024 | Confirmación del parche por parte del fabricante |

### Canales de contacto utilizados

- **Cecotec:** `datos@cecotec.es` (DPO) / `soporte@cecotec.es` (escalado técnico)
- **Tuya Smart:** `sec@tuya.com` / [https://src.tuya.com](https://src.tuya.com)

### Estado final

✅ **Vulnerabilidad corregida.** Cecotec desplegó una actualización de firmware que deshabilita ADB en producción y refuerza el almacenamiento de credenciales.

---

## 6. Referencias

### Estándares y Frameworks

- **CVSS v3.1:** [https://www.first.org/cvss/v3-1/](https://www.first.org/cvss/v3-1/)
- **MITRE ATT&CK:** [https://attack.mitre.org/](https://attack.mitre.org/)
- **PTES:** [http://www.pentest-standard.org/](http://www.pentest-standard.org/)
- **CWE:** [https://cwe.mitre.org/](https://cwe.mitre.org/)

### Guías de Hardening IoT

- OWASP IoT Top 10: [https://owasp.org/www-project-internet-of-things/](https://owasp.org/www-project-internet-of-things/)
- NIST SP 800-213 (IoT Cybersecurity): [https://csrc.nist.gov/](https://csrc.nist.gov/)

---

**Fin del informe.**

*Documento generado por Michel Macias — Administrador de Sistemas / Ciberseguridad*
*Contacto: contacto@eltecnicotidelpueblo.es*
