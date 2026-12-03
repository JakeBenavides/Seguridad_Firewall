# Política de Seguridad y Matriz de Flujos — Grupo 6

**Proyecto:** Firewall perimetral con DMZ en `nftables` (Semana 10 · 5.1 Seguridad de redes · 5.2 Firewall)  
**Grupo 6:** Santiago Guaman (A), Jake Benavides (B), Leonardo Lugmaña (C)

---

## 1. Principios de la Política de Seguridad

1. **Denegación por defecto (*Default Deny*):** Las cadenas `input` y `forward` de la tabla `inet filtro` operan con `policy drop`. Todo tráfico que no coincida con una regla explícita de permiso es descartado y registrado.
2. **Mínimo privilegio:** Solo se habilitan los puertos, protocolos y direcciones IP estrictamente necesarios para publicar el portal HTTPS y operar la red interna.
3. **Filtrado con estado (*Stateful*):** Se acepta tráfico `established,related` para permitir respuestas legítimas sin abrir puertos arbitrarios de retorno, y se descartan y registran paquetes `invalid` (`FW-INVALID`).
4. **Protección anti-spoofing:** Se bloquea y registra cualquier paquete que ingrese por `LAN` (`ens37`) sin origen en `192.168.16.0/24` (`FW-SPOOF-LAN`) o por `DMZ` (`ens38`) sin origen en `172.16.6.0/24` (`FW-SPOOF-DMZ`).
5. **Administración restringida:** El acceso SSH (`22/tcp`) al firewall y al servidor web de la DMZ está permitido únicamente desde el equipo administrativo autorizado en la LAN (`192.168.16.10`).
6. **Aislamiento explícito DMZ → LAN:** **Todo tráfico iniciado desde la DMZ (`172.16.6.0/24`) hacia la LAN (`192.168.16.0/24`) queda explícitamente PROHIBIDO (`drop`) y registrado con el prefijo `FW-DMZ-LAN`** (flujo `F14`). La DMZ solo puede enviar paquetes de respuesta (`established,related`) a conexiones iniciadas previamente desde la LAN hacia el servidor web. De este modo, si el portal web de la DMZ resulta comprometido, el atacante no puede realizar movimiento lateral hacia los equipos administrativos de la LAN.

---

## 2. Direccionamiento e Interfaces (Grupo 6)

| Zona | Subred | Interfaz en Firewall (`fw-g6`) | IP del Firewall | Equipos en la zona |
| :--- | :--- | :--- | :--- | :--- |
| **WAN** | `192.168.153.0/24` (NAT VMware `VMnet8`) | `ens33` | `192.168.153.129/24` | Equipo externo (PC Windows): `192.168.153.1` |
| **LAN** | `192.168.16.0/24` (`RED_LAN_G6`) | `ens37` | `192.168.16.1/24` | Cliente interno / Admin (`cliente-lan-g6`): `192.168.16.10/24` |
| **DMZ** | `172.16.6.0/24` (`RED_DMZ_G6`) | `ens38` | `172.16.6.1/24` | Servidor Web (`web-dmz-g6`): `172.16.6.10/24` |

---

## 3. Matriz de Flujos (F01 – F20)

| ID | Origen | Destino | Protocolo / Puerto | Acción | Log / Prefijo | Justificación |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **F01** | WAN (`ens33`, cualquiera) | DMZ Web (`172.16.6.10`) vía DNAT en WAN | `TCP/443` (HTTPS, `new`) | **ALLOW** | — | Publicación segura del portal HTTPS de la facultad en Internet mediante DNAT. |
| **F02** | WAN (`ens33`, cualquiera) | Firewall WAN (`192.168.153.129`) | `TCP/80` (HTTP) | **DROP** | `FW-IN-DROP` | Mínimo privilegio: el portal se expone solo por HTTPS (443), no por HTTP en texto plano. |
| **F03** | WAN (`ens33`, cualquiera) | Firewall WAN (`192.168.153.129`) | `TCP/22` (SSH) | **DROP** | `FW-IN-DROP` | Evitar intentos de acceso administrativo o fuerza bruta SSH desde Internet. |
| **F04** | WAN (`ens33`, cualquiera) | LAN (`192.168.16.0/24`) | Cualquiera | **DROP** | `FW-FWD-DROP` | La red administrativa interna no debe ser alcanzable directamente desde Internet. |
| **F05** | WAN (`ens33`, cualquiera) | DMZ (`172.16.6.0/24`) | Cualquier puerto ≠ `443/tcp` | **DROP** | `FW-FWD-DROP` | Impedir acceso externo a servicios internos de la DMZ (como SSH `22/tcp`). |
| **F06** | LAN Admin (`192.168.16.10`) | Firewall LAN (`192.168.16.1`) | `TCP/22` (SSH) | **ALLOW** | — | Administración segura del firewall únicamente desde el equipo autorizado. |
| **F07** | DMZ (`172.16.6.0/24`) | Firewall DMZ (`172.16.6.1`) | `TCP/22` (SSH) | **DROP** | `FW-IN-DROP` | Un servidor web comprometido en la DMZ nunca debe poder administrar el firewall. |
| **F08** | LAN (`192.168.16.0/24`) | DMZ Web (`172.16.6.10`) | `TCP/80`, `TCP/443` | **ALLOW** | — | Permitir a los equipos administrativos consultar el portal institucional (HTTP redirige a HTTPS). |
| **F09** | LAN Admin (`192.168.16.10`) | DMZ Web (`172.16.6.10`) | `TCP/22` (SSH) | **ALLOW** | — | Permitir al administrador mantener el servidor `nginx` y sus certificados desde la LAN. |
| **F10** | LAN (`192.168.16.0/24`) | DMZ (`172.16.6.0/24`) | Otros puertos (ej. `TCP/3306`) | **DROP** | `FW-FWD-DROP` | Mínimo privilegio: bloquear acceso a puertos no autorizados en la DMZ. |
| **F11** | LAN (`192.168.16.0/24`) | WAN / Internet (`ens33`) vía SNAT | `UDP/53`, `TCP/53`, `TCP/80`, `TCP/443` | **ALLOW** | — | Navegación web y resolución DNS de salida para la red interna con masquerade. |
| **F12** | LAN (`192.168.16.0/24`) | WAN / Internet (`ens33`) | Otros puertos no autorizados | **DROP** | `FW-FWD-DROP` | Restringir tráfico saliente no autorizado desde la LAN. |
| **F13** | DMZ (`172.16.6.0/24`) | WAN / Internet (`ens33`) vía SNAT | `UDP/53`, `TCP/53`, `TCP/80`, `TCP/443` | **ALLOW** | — | Permitir al servidor web descargar actualizaciones de seguridad (`apt`) y resolver DNS. |
| **F14** | **DMZ (`172.16.6.0/24`)** | **LAN (`192.168.16.0/24`)** | **Cualquiera (conexiones nuevas)** | **DROP** | **`FW-DMZ-LAN`** | **Aislamiento crítico:** impide que un servidor web comprometido en DMZ ataque la red interna. |
| **F15** | WAN (`ens33`, cualquiera) | Firewall WAN (`192.168.153.129`) | `ICMP` echo-request | **DROP** | `FW-IN-DROP` | Reducir superficie de reconocimiento externo hacia el firewall. |
| **F16** | LAN (`192.168.16.0/24`) | Firewall LAN (`192.168.16.1`) | `ICMP` echo-request (máx. 5/s) | **ALLOW** | — | Permitir diagnóstico interno con control de tasa contra inundación ICMP. |
| **F17** | Cualquier zona | Cualquier zona | `ct state established,related` | **ALLOW** | — | Filtrado con estado: autoriza respuestas de conexiones previamente permitidas. |
| **F18** | Cualquier zona | Cualquier zona | `ct state invalid` | **DROP** | `FW-INVALID` | Descartar paquetes malformados o fuera de estado TCP/UDP. |
| **F19** | LAN / DMZ | Cualquiera | IP origen fuera de subred asignada | **DROP** | `FW-SPOOF-LAN` / `FW-SPOOF-DMZ` | Prevención de suplantación de direcciones IP (*anti-spoofing*). |
| **F20** | Cualquiera | Firewall / Tránsito | Todo tráfico no listado | **DROP** | `FW-IN-DROP` / `FW-FWD-DROP` | Regla final de denegación por defecto con registro y contadores. |
