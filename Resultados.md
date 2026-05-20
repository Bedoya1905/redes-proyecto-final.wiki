# Resultados y Análisis

## 1. Diseño Estructurado del Esquema de Direccionamiento IP

A partir del bloque base `172.20.0.0/16` (RFC 1918) se aplicó VLSM dimensionando cada zona según los hosts requeridos más el crecimiento proyectado del 30 %.

### Tabla maestra de subneteo

| Zona | Subred | Prefijo | Máscara | Rango utilizable | Hosts |
|---|---|---|---|---|---|
| LAN | 172.20.0.0/18 | /18 | 255.255.192.0 | 172.20.0.1 – 172.20.63.254 | 16 382 |
| Servidores Internos | 172.20.64.0/27 | /27 | 255.255.255.224 | 172.20.64.1 – 172.20.64.30 | 30 |
| DMZ | 172.20.64.32/28 | /28 | 255.255.255.240 | 172.20.64.33 – 172.20.64.46 | 14 |
| Enlace WAN | 172.20.64.48/30 | /30 | 255.255.255.252 | 172.20.64.49 – 172.20.64.50 | 2 |

### Direccionamiento asignado

| Host | IP | Zona |
|---|---|---|
| FW-NAS01 (LAN) | 172.20.0.1 | Gateway LAN |
| FW-NAS01 (SRV) | 172.20.64.1 | Gateway SRV |
| FW-NAS01 (DMZ) | 172.20.64.33 | Gateway DMZ |
| DC01 | 172.20.64.2 | Servidores |
| FS01 | 172.20.64.3 | Servidores |
| WEB01 | 172.20.64.34 | DMZ |
| CLI-W01, CLI-W02 | 172.20.32.0/24 (DHCP) | LAN |

---

## 2. Arquitectura de Red Propuesta

La topología segmenta la red corporativa en tres zonas (LAN, Servidores Internos y DMZ) gestionadas centralmente por pfSense, que cumple simultáneamente las funciones de firewall, router, proxy y servidor DHCP.

### Justificación por requerimiento

- **R1:** pfSense con cuatro interfaces (WAN, LAN, SRV y DMZ) interconecta y aísla las zonas.
- **R2:** Reglas de firewall que solo permiten SSH/RDP hacia servidores y bloquean explícitamente herramientas de acceso remoto no autorizadas.
- **R3:** Squid + SquidGuard con blacklist de Toulouse para filtrado por categorías.
- **R5:** Active Directory sobre DC01 (Windows Server 2022) con OUs, grupos y GPOs.
- **R6:** Recurso SMB en FS01 con permisos NTFS restringidos al grupo Soporte_TI.
- **R7:** Nginx sobre Ubuntu Server 24.04 en WEB01, accesible desde LAN vía DNS interno.

<p align="center">
  <img src="https://github.com/user-attachments/assets/beb3550d-18e1-437d-a971-d3bdcaf0cfd6" width="700">
</p>

---

## 3. Montaje y Configuración del Entorno Virtualizado

La infraestructura se desplegó sobre tres PCs físicos (Zenbook, PC Andrés y Mac Santiago) interconectados mediante una red WiFi privada generada por Mobile Hotspot en el Zenbook (`NAS-LAB`). Las máquinas virtuales utilizan Bridge Adapter hacia el WiFi del host, permitiendo que todas permanezcan dentro del mismo dominio de broadcast.

<p align="center">
  <img src="https://github.com/user-attachments/assets/728ebfbe-91bf-497d-8854-2367d4f9ea73" width="450">
  <img src="https://github.com/user-attachments/assets/41415029-2c98-495d-b1b5-a70d850c49f3" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/bfadae87-acd6-4aab-89d4-78a6459e324e" width="450">
  <img src="https://github.com/user-attachments/assets/6df781c7-e8ae-451d-8629-085d4ff6c8cf" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1871c80-754d-4eae-b088-5bbfc29744b8" width="450">
  <img src="https://github.com/user-attachments/assets/bbcfbfc5-3c6e-49e1-bc5a-a15df5a92813" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/071c79ec-3e73-41a3-833b-3af64a066ccb" width="450">
  <img src="https://github.com/user-attachments/assets/f95254ed-054b-491c-b3cb-7078cb316f78" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/29d315a8-fefa-4da0-be0d-8adca4140441" width="450">
  <img src="https://github.com/user-attachments/assets/ac0c115b-2880-47f1-8913-ac8a3671750c" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4c01ebd1-bb40-4eab-9d4b-71bdfaf3660b" width="450">
</p>

---

## 4. Validación de las Políticas de Acceso por Rol (R5)

Las políticas configuradas mediante GPO fueron validadas iniciando sesión con perfiles de usuario pertenecientes a distintos grupos organizacionales y comprobando el comportamiento esperado.

### Resultados de validación

| Política | juan.perez (Usuario Normal) | maria.soporte (Soporte TI) |
|---|---|---|
| Acceso a CMD | Bloqueado | Permitido |
| Acceso a Panel de Control | Bloqueado | Permitido |
| Instalación de software | Bloqueado | Permitido |
| Longitud mínima de password | 10 caracteres | 10 caracteres |
| Lockout tras 3 intentos fallidos | Aplica | Aplica |
| Desbloqueo de cuenta | No autorizado | Autorizado por delegación |

<p align="center">
  <img src="https://github.com/user-attachments/assets/2e88d791-ccc9-4ae6-927c-f83cf7283da4" width="450">
  <img src="https://github.com/user-attachments/assets/5a720d20-59f7-41d2-b9ba-478ea0965f42" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ab6471f1-0447-40f9-bc46-f2eb61cca852" width="450">
  <img src="https://github.com/user-attachments/assets/db331095-d194-48b5-856f-384764e9472f" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fdb02a7b-8f2f-40f9-8442-56629b51739c" width="450">
  <img src="https://github.com/user-attachments/assets/f048c292-f3f6-4a97-ac5d-225ed2cc4449" width="450">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/388c53f3-800d-4465-831e-f2db67cc6fc7" width="450">
  <img src="https://github.com/user-attachments/assets/edeca635-303c-485c-bcde-05dca3f63437" width="450">
</p>

---

## 5. Validación del Acceso al Servidor Web

El acceso al portal corporativo `http://www.nas.net` desde el cliente CLI-W01 perteneciente a la LAN se realiza correctamente utilizando resolución DNS interna. Desde redes externas el acceso permanece restringido mediante las políticas WAN definidas en pfSense.

<p align="center">
  <img src="https://github.com/user-attachments/assets/057e305e-1fe7-4504-ac8c-af2dc3e65582" width="450">
  <img src="https://github.com/user-attachments/assets/ae0c0da5-0b61-4a1b-a10b-64bdf00898fa" width="450">
</p>

### Resultados de conectividad

| Origen | Destino | Puerto | Resultado |
|---|---|---|---|
| CLI-W01 (LAN) | WEB01 (DMZ) | 80 | Permitido |
| WEB01 (DMZ) | DC01 (SRV) | cualquiera | Bloqueado |
| WEB01 (DMZ) | CLI-W01 (LAN) | cualquiera | Bloqueado |



