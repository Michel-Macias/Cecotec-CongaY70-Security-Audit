# 🔴 Hackeé mi propio robot aspirador. Esto es lo que encontré.

Hace unos meses hice una auditoría de seguridad en mi red LAN de casa. Nada sofisticado: un escaneo de puertos, un par de comprobaciones. Y entonces apareció.

Un dispositivo con el puerto **5555/TCP** abierto. ADB. Android Debug Bridge. Sin autenticación.

```bash
adb connect 192.168.1.107
adb shell id
# uid=0(root) gid=0(root)
```

Era mi robot aspirador. Una Cecotec Conga Y70.

En menos de 30 segundos tenía una shell como root. Sin RSA, sin contraseña, sin nada. El servicio de depuración venía activado de fábrica y escuchando en todas las interfaces.

---

## Los 3 hallazgos (con evidencias)

### 1️⃣ ADB sin autenticación — CVSS 9.8 (Crítico)

- Vector: `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`
- MITRE ATT&CK: T1021.004 — Remote Services
- Cualquier dispositivo en la misma red podía obtener control total del robot. Instalar malware, usarlo como pivote, o —si el hardware lo permite— interceptar audio/vídeo.

**Y sí, el hardware lo permite.** En una prueba posterior conseguí que el altavoz del robot emitiera un mensaje que yo mismo había grabado. Mi familia escuchó una voz saliendo del aspirador a las 23:00. No sabían si reír o llamar a un exorcista. 😄

Solo necesitaba acceso root y un comando. Así de fácil.

### 2️⃣ Credenciales WiFi en texto plano — CVSS 8.5 (Alto)

- MITRE ATT&CK: T1552.001 — Credentials in Files
- El archivo `wpa_supplicant.conf` en `/tmp/config/` guardaba la contraseña de mi red principal sin cifrar. Un atacante que comprometa el robot salta de la red IoT a la red doméstica. Movimiento lateral directo.

### 3️⃣ Exfiltración de mapas SLAM — CVSS 7.5 (Alto)

- MITRE ATT&CK: T1602 — Data from Information Repositories
- El directorio `/data/log/dynamic_debug/` contenía los planos completos de mi casa generados por el sensor LiDAR. Dimensiones exactas, distribución de muebles, todo.

👇 Adjunto las capturas reales de los mapas extraídos.

---

[CAPTURA 1: mapa_LIVE.jpg]
[CAPTURA 2: mapa_casa_slam.jpg]

---

## Lo que aprendí (y lo que puedes aplicar hoy)

El problema no es solo este modelo. Es una categoría entera de dispositivos IoT que salen al mercado sin un mínimo de **security by design**.

**3 cosas que hice inmediatamente:**

1. **VLAN separada para IoT** — Mis dispositivos inteligentes ya no comparten red con mis equipos de trabajo. Regla de firewall: la VLAN IoT no puede iniciar conexiones hacia la VLAN principal.

2. **AP Isolation** — Los dispositivos IoT no pueden verse entre sí. Si uno se compromete, no arrastra al resto.

3. **Zero Trust en casa** — Suena a entorno enterprise, pero aplica igual. No confiar en ningún dispositivo solo porque está dentro de tu red.

---

## Divulgación responsable

Contacté con Cecotec y con Tuya (el proveedor del firmware base). Tras el proceso de divulgación coordinada, **la vulnerabilidad ya ha sido corregida**. Hicieron lo correcto y actuaron con seriedad. Eso también hay que contarlo.

---

Si trabajas en ciberseguridad, IoT o sistemas embebidos y quieres ver el informe técnico completo (CVSS, MITRE ATT&CK, vectores de ataque, plan de remediación), déjame un comentario o escríbeme por privado. Lo comparto sin problema.

#Ciberseguridad #IoT #EthicalHacking #ZeroTrust #SeguridadInformática #ADB #CVSS