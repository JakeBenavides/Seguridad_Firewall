# Plan y Matriz de Pruebas — Grupo 6

**Proyecto:** Firewall perimetral con DMZ en `nftables`  
**Diseño del plan:** Leonardo Lugmaña (Parte C — Analista de políticas)  
**Ejecución y evidencias:** Santiago Guaman (Parte A — Arquitecto de red y ejecutor de pruebas)  
**Reglas evaluadas:** [firewall.nft](firewall.nft) (Jake Benavides, Parte B)

---

## 1. Metodología

Las pruebas fueron diseñadas directamente a partir de la [matriz de flujos](matriz-flujos.md) (y no a partir de las reglas de `nftables`) para validar de forma independiente el cumplimiento de la política de seguridad desde las tres zonas de la topología:
- **Zona WAN:** Equipo externo (PC Windows, adaptador `VMnet8`, IP `192.168.153.1`) apuntando a la IP WAN del firewall (`192.168.153.129`).
- **Zona LAN:** Cliente administrativo (`cliente-lan-g6`, IP `192.168.16.10`).
- **Zona DMZ:** Servidor web (`web-dmz-g6`, IP `172.16.6.10`), incluyendo el escenario obligatorio de **servidor de la DMZ comprometido intentando acceder a la LAN**.

Adicionalmente se comprobó la **persistencia de las reglas tras reiniciar (`sudo reboot`)** en `fw-g6` mediante `/etc/nftables.conf` y `systemctl enable nftables`, y el **registro con prefijos y contadores** en `journalctl -k` y `sudo nft list ruleset`.

---

## 2. Matriz de Pruebas y Resultados (15 pruebas ejecutadas)

| ID | Zona Origen | Destino | Flujo | Comando ejecutado | Resultado esperado | Resultado obtenido | Estado |
| :---: | :---: | :--- | :---: | :--- | :--- | :--- | :---: |
| **P01** | WAN (`192.168.153.1`) | DMZ Web vía WAN (`192.168.153.129:443`) | F01 | `curl.exe -k -i https://192.168.153.129` | **PERMITIDO** (DNAT a `172.16.6.10:443`, responde portal HTTPS) | `HTTP/1.1 200 OK` + HTML *Portal Institucional HTTPS - Grupo 6* | **CUMPLE** |
| **P02** | WAN (`192.168.153.1`) | Firewall WAN (`192.168.153.129:80`) | F02 | `curl.exe --max-time 4 http://192.168.153.129` | **BLOQUEADO** (timeout, log `FW-IN-DROP`) | `curl: (28) Connection timed out after 4013 ms` | **CUMPLE** |
| **P03** | WAN (`192.168.153.1`) | Firewall WAN (`192.168.153.129:22`) | F03 | `ssh -o ConnectTimeout=4 sant@192.168.153.129` | **BLOQUEADO** (timeout, log `FW-IN-DROP`) | `ssh: connect to host 192.168.153.129 port 22: Connection timed out` | **CUMPLE** |
| **P04** | WAN (`192.168.153.1`) | Firewall WAN (`192.168.153.129`) | F15 | `ping -n 2 192.168.153.129` | **BLOQUEADO** (100% pérdida, log `FW-IN-DROP`) | `Paquetes: enviados = 2, recibidos = 0, perdidos = 2 (100%)` | **CUMPLE** |
| **P05** | LAN Admin (`192.168.16.10`) | Firewall LAN (`192.168.16.1:22`) | F06 | `nc -zv -w 3 192.168.16.1 22` | **PERMITIDO** (SSH desde admin autorizado) | `Connection to 192.168.16.1 22 port [tcp/ssh] succeeded!` | **CUMPLE** |
| **P06** | LAN (`192.168.16.10`) | Firewall LAN (`192.168.16.1`) | F16 | `ping -c 2 192.168.16.1` | **PERMITIDO** (ICMP permitido desde LAN con límite 5/s) | `2 transmitted, 2 received, 0% packet loss` | **CUMPLE** |
| **P07** | LAN (`192.168.16.10`) | DMZ Web (`172.16.6.10:443`) | F08 | `curl -k -I https://172.16.6.10` | **PERMITIDO** (acceso web interno a la DMZ) | `HTTP/1.1 200 OK` (`nginx/1.28.3`) | **CUMPLE** |
| **P08** | LAN Admin (`192.168.16.10`) | DMZ Web (`172.16.6.10:22`) | F09 | `nc -zv -w 3 172.16.6.10 22` | **PERMITIDO** (SSH administrativo hacia DMZ) | `Connection to 172.16.6.10 22 port [tcp/ssh] succeeded!` | **CUMPLE** |
| **P09** | LAN (`192.168.16.10`) | Internet (`example.com:443`) | F11 | `curl -I --max-time 5 https://example.com` | **PERMITIDO** (DNS + HTTPS saliente vía NAT masquerade) | `HTTP/2 200` (Cloudflare) | **CUMPLE** |
| **P10** | LAN (`192.168.16.10`) | DMZ Web (`172.16.6.10`) | F08/F09/F10 | `nmap -Pn -p 22,80,443,3306 172.16.6.10` | `22, 80, 443 open`; `3306 filtered` (log `FW-FWD-DROP`) | `22/tcp open`, `80/tcp open`, `443/tcp open`, `3306/tcp filtered` | **CUMPLE** |
| **P11a** *(Oblig.)* | **DMZ comprometida** (`172.16.6.10`) | **LAN** (`192.168.16.10`) | **F14** | `ping -c 2 -W 2 192.168.16.10` | **BLOQUEADO** (100% pérdida, log **`FW-DMZ-LAN`**) | `2 transmitted, 0 received, 100% packet loss` + log `FW-DMZ-LAN` | **CUMPLE** |
| **P11b** *(Oblig.)* | **DMZ comprometida** (`172.16.6.10`) | **LAN** (`192.168.16.10:22`) | **F14** | `nc -zv -w 3 192.168.16.10 22` | **BLOQUEADO** (timeout, log **`FW-DMZ-LAN`**) | `nc: connect to 192.168.16.10 port 22 (tcp) timed out` | **CUMPLE** |
| **P11c** *(Oblig.)* | **DMZ comprometida** (`172.16.6.10`) | **LAN** (`192.168.16.10`) | **F14** | `nmap -Pn -p 22,80,443 192.168.16.10` | **BLOQUEADO** (todos `filtered`, log **`FW-DMZ-LAN`**) | `22/tcp filtered`, `80/tcp filtered`, `443/tcp filtered` | **CUMPLE** |
| **P12** | DMZ (`172.16.6.10`) | Firewall DMZ (`172.16.6.1:22`) | F07 | `nc -zv -w 3 172.16.6.1 22` | **BLOQUEADO** (timeout, log `FW-IN-DROP`) | `timed out` + log `FW-IN-DROP SRC=172.16.6.10 DST=172.16.6.1 DPT=22` | **CUMPLE** |
| **P13** | DMZ (`172.16.6.10`) | Internet (`example.com:443`) | F13 | `curl -I --max-time 10 https://example.com` | **PERMITIDO** (salida NAT para actualizaciones) | `HTTP/2 200` (Cloudflare) | **CUMPLE** |

---

## 3. Verificación de Registro y Contadores

Tras ejecutar las pruebas, `sudo nft list ruleset` (ver [ruleset.txt](ruleset.txt)) y `sudo journalctl -k | grep "FW-"` (ver [pruebas.txt](pruebas.txt)) confirmaron:
- **`FW-DMZ-LAN`** (`iifname "ens38" oifname "ens37" counter ... log prefix "FW-DMZ-LAN " drop`): **`2 packets, 168 bytes`**, registrando `SRC=172.16.6.10 DST=192.168.16.10 PROTO=ICMP TYPE=8`.
- **`FW-IN-DROP`** (regla final de `chain input`): **`156 packets, 19982 bytes`**, registrando entre otros `SRC=172.16.6.10 DST=172.16.6.1 PROTO=TCP DPT=22 SYN`.
- **`FW-FWD-DROP`** (regla final de `chain forward`): **`48 packets, 2880 bytes`**.
- **Capturas de evidencia:** almacenadas en `informe/capturas/`.
