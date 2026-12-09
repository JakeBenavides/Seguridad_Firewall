# Guía Paso a Paso — Parte A (Santiago Guaman) · Grupo 6

**Rol:** Arquitecto de red y ejecutor de pruebas  
**Grupo:** 6 — Santiago Guaman (A), Jake Benavides (B), Leonardo Lugmaña (C)  
**Entorno:** VMware (VMs guardadas en disco `E:`), Ubuntu 26.04 Desktop (usuario `sant`), PC Windows como Equipo Externo (WAN).

---

## Esquema de Red — Grupo 6

> **Nota sobre la WAN:** Usamos el modo **NAT de VMware (`VMnet8`)** para la interfaz WAN del Firewall. Así tu PC Windows siempre podrá comunicarse con la WAN del Firewall como "Equipo externo", el Firewall tendrá salida a Internet aunque cambies entre Wi-Fi, datos del celular o red de la universidad, y no habrá bloqueos de red local.

| Máquina | Zona | Adaptador en VMware | Dirección IP | Puerta de enlace (Gateway) | Función |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC Windows** | WAN (Internet) | `VMware Network Adapter VMnet8` (automático) | Ej. `192.168.X.1` *(ver con `ipconfig`)* | — | Simula usuario externo en Internet |
| **G6-Firewall** | WAN / LAN / DMZ | 1: **NAT**<br>2: LAN Segment `RED_LAN_G6`<br>3: LAN Segment `RED_DMZ_G6` | WAN: DHCP de VMware (ej. `192.168.X.128`)<br>LAN: **`192.168.16.1/24`**<br>DMZ: **`172.16.6.1/24`** | WAN: automático (VMware) | Enruta, filtra (`nftables`) y hace NAT/DNAT |
| **G6-Web-DMZ** | DMZ | 1: LAN Segment `RED_DMZ_G6` | **`172.16.6.10/24`** | `172.16.6.1` | Servidor web `nginx` (HTTPS puerto 443) |
| **G6-Cliente-LAN** | LAN | 1: LAN Segment `RED_LAN_G6` | **`192.168.16.10/24`** | `192.168.16.1` | Equipo administrativo (único autorizado por SSH al Firewall) |

---

## FASE 1: Clonar tu VM base en el disco `E:` y crear las redes
**Dónde:** En tu **PC Windows** y **VMware**.

### Paso 1.1 — Apagar tu VM base
1. En tu VM Ubuntu actual (donde instalaste los paquetes con usuario `sant`), apágala limpiamente:
   ```bash
   sudo poweroff
   ```
2. En tu **PC Windows**, crea la carpeta `E:\VMs_Grupo6`.

### Paso 1.2 — Crear los 3 clones en el disco `E:`
En **VMware**, repite este proceso **3 veces** sobre tu VM base apagada:
1. Clic derecho en tu VM base -> **Manage** -> **Clone...** -> **Next**.
2. Selecciona **The current state in the virtual machine** -> **Next**.
3. Selecciona **Create a linked clone** *(ocupa casi 0 espacio extra en disco; solo NO borres ni enciendas la VM base mientras dure el proyecto)* -> **Next**. *(Si prefieres clones independientes y tienes espacio en `E:`, elige Full clone).*
4. Nombra cada clon y guárdalo en `E:\VMs_Grupo6\`:
   - Clon 1: Nombre `G6-Firewall` -> Ruta `E:\VMs_Grupo6\G6-Firewall`
   - Clon 2: Nombre `G6-Web-DMZ` -> Ruta `E:\VMs_Grupo6\G6-Web-DMZ`
   - Clon 3: Nombre `G6-Cliente-LAN` -> Ruta `E:\VMs_Grupo6\G6-Cliente-LAN`

### Paso 1.3 — Crear los 2 LAN Segments y configurar adaptadores + RAM
Haz esto con las 3 VMs **apagadas**:

1. **En `G6-Firewall`** (clic derecho -> **Settings**):
   - **Memory:** `4 GB` (4096 MB).
   - **Network Adapter (Adaptador 1 — WAN):** déjalo en **NAT**.
   - **Add...** -> **Network Adapter** -> **Finish** (Adaptador 2 — LAN):
     - Selecciona **LAN segment** -> botón **LAN Segments...** -> **Add**:
       - Crea `RED_LAN_G6`
       - Crea `RED_DMZ_G6`
       - Clic en **OK**.
     - En este Adaptador 2 elige **`RED_LAN_G6`**.
   - **Add...** -> **Network Adapter** -> **Finish** (Adaptador 3 — DMZ):
     - Selecciona **LAN segment** -> elige **`RED_DMZ_G6`**.
   - **Anota los últimos 4 caracteres de la MAC** en cada adaptador (**Advanced... -> MAC Address**):
     - Adaptador 1 (NAT / WAN): `__:__`
     - Adaptador 2 (`RED_LAN_G6` / LAN): `__:__`
     - Adaptador 3 (`RED_DMZ_G6` / DMZ): `__:__`
   - Clic en **OK**.

2. **En `G6-Web-DMZ`** (clic derecho -> **Settings**):
   - **Memory:** `2 GB` (2048 MB).
   - **Network Adapter:** **LAN segment** -> **`RED_DMZ_G6`**.
   - Clic en **OK**.

3. **En `G6-Cliente-LAN`** (clic derecho -> **Settings**):
   - **Memory:** `2 GB` (2048 MB).
   - **Network Adapter:** **LAN segment** -> **`RED_LAN_G6`**.
   - Clic en **OK**.

---

## FASE 2: Configurar la VM `G6-Firewall`
**Dónde:** Enciende **solo `G6-Firewall`**, inicia sesión con `sant` y abre una terminal.

### Paso 2.1 — Cambiar el nombre del equipo y apagar `nginx`
```bash
sudo hostnamectl set-hostname fw-g6
sudo systemctl disable --now nginx
```

### Paso 2.2 — Identificar los nombres de tus 3 interfaces de red
```bash
ip -br link
```
Compara las direcciones MAC con las que anotaste en el Paso 1.3 para saber qué nombre corresponde a cada zona:
- `IF_WAN`: ________________
- `IF_LAN`: ________________
- `IF_DMZ`: ________________

### Paso 2.3 — Configurar las 3 interfaces con Netplan
```bash
sudo mkdir -p /etc/netplan/backup
sudo mv /etc/netplan/*.yaml /etc/netplan/backup/ 2>/dev/null || true
sudo nano /etc/netplan/01-firewall-g6.yaml
```
Pega esto **reemplazando `IF_WAN`, `IF_LAN` e `IF_DMZ` por los nombres reales**:
```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    IF_WAN:
      dhcp4: true
    IF_LAN:
      dhcp4: false
      addresses:
        - 192.168.16.1/24
    IF_DMZ:
      dhcp4: false
      addresses:
        - 172.16.6.1/24
```
Guarda (`Ctrl + O`, `Enter`, `Ctrl + X`) y ejecuta:
```bash
sudo chmod 600 /etc/netplan/01-firewall-g6.yaml
sudo netplan apply
ip -br -4 addr
```
Verifica que aparezcan:
- `IF_WAN` con IP tipo `192.168.X.Y/24` (anótala, es la **IP WAN del Firewall**)
- `IF_LAN` con `192.168.16.1/24`
- `IF_DMZ` con `172.16.6.1/24`

### Paso 2.4 — Activar el reenvío de paquetes (`ip_forward`) y `nftables`
```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-firewall-forward.conf
sudo sysctl --system
cat /proc/sys/net/ipv4/ip_forward
sudo systemctl enable --now nftables
```
*(El `cat` debe devolver `1`).*

---

## FASE 3: Configurar la VM `G6-Web-DMZ` (Servidor Web HTTPS)
**Dónde:** Enciende **`G6-Web-DMZ`** (sin apagar `G6-Firewall`), inicia sesión con `sant` y abre una terminal.

### Paso 3.1 — Cambiar nombre e identificar interfaz
```bash
sudo hostnamectl set-hostname web-dmz-g6
ip -br link
```
Anota el nombre de su única interfaz (ej. `ens33`).

### Paso 3.2 — Asignar IP estática en la DMZ (`172.16.6.10`)
```bash
sudo mkdir -p /etc/netplan/backup
sudo mv /etc/netplan/*.yaml /etc/netplan/backup/ 2>/dev/null || true
sudo nano /etc/netplan/01-dmz-g6.yaml
```
Pega esto **reemplazando `IF_DMZ` por el nombre real de la interfaz**:
```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    IF_DMZ:
      dhcp4: false
      addresses:
        - 172.16.6.10/24
      routes:
        - to: default
          via: 172.16.6.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```
Guarda (`Ctrl + O`, `Enter`, `Ctrl + X`) y aplica:
```bash
sudo chmod 600 /etc/netplan/01-dmz-g6.yaml
sudo netplan apply
ip -br -4 addr
```

### Paso 3.3 — Levantar el Portal HTTPS (puerto 443) en `nginx`
1. Crear certificado SSL autofirmado:
   ```bash
   sudo mkdir -p /etc/nginx/ssl
   sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout /etc/nginx/ssl/portal-g6.key \
     -out /etc/nginx/ssl/portal-g6.crt \
     -subj "/C=EC/ST=Pichincha/L=Quito/O=Facultad/OU=Grupo6/CN=portal.grupo6.local"
   ```
2. Crear la página HTML del portal:
   ```bash
   sudo tee /var/www/html/index.html > /dev/null << 'EOF'
   <!DOCTYPE html>
   <html lang="es">
   <head><meta charset="UTF-8"><title>Portal Facultad - Grupo 6</title></head>
   <body>
     <h1>Portal Institucional HTTPS - Facultad</h1>
     <p><strong>Grupo 6</strong> | Servidor Web en DMZ (172.16.6.10)</p>
     <p>Protegido por Firewall Perimetral en nftables.</p>
   </body>
   </html>
   EOF
   ```
3. Configurar `nginx` (puerto 443 HTTPS y redirección desde puerto 80):
   ```bash
   sudo tee /etc/nginx/sites-available/default > /dev/null << 'EOF'
   server {
       listen 80 default_server;
       server_name _;
       return 301 https://$host$request_uri;
   }

   server {
       listen 443 ssl default_server;
       server_name _;

       ssl_certificate /etc/nginx/ssl/portal-g6.crt;
       ssl_certificate_key /etc/nginx/ssl/portal-g6.key;

       root /var/www/html;
       index index.html;

       location / {
           try_files $uri $uri/ =404;
       }
   }
   EOF
   ```
4. Verificar sintaxis, activar y probar localmente:
   ```bash
   sudo nginx -t
   sudo systemctl enable --now nginx
   sudo systemctl restart nginx
   curl -k https://127.0.0.1
   ```

---

## FASE 4: Configurar la VM `G6-Cliente-LAN` (Equipo Administrativo)
**Dónde:** Enciende **`G6-Cliente-LAN`**, inicia sesión con `sant` y abre una terminal.

### Paso 4.1 — Cambiar nombre, apagar `nginx` e identificar interfaz
```bash
sudo hostnamectl set-hostname cliente-lan-g6
sudo systemctl disable --now nginx
ip -br link
```
Anota el nombre de su única interfaz (ej. `ens33`).

### Paso 4.2 — Asignar IP estática en la LAN (`192.168.16.10`)
```bash
sudo mkdir -p /etc/netplan/backup
sudo mv /etc/netplan/*.yaml /etc/netplan/backup/ 2>/dev/null || true
sudo nano /etc/netplan/01-lan-g6.yaml
```
Pega esto **reemplazando `IF_LAN` por el nombre real de la interfaz**:
```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    IF_LAN:
      dhcp4: false
      addresses:
        - 192.168.16.10/24
      routes:
        - to: default
          via: 192.168.16.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```
Guarda (`Ctrl + O`, `Enter`, `Ctrl + X`) y aplica:
```bash
sudo chmod 600 /etc/netplan/01-lan-g6.yaml
sudo netplan apply
ip -br -4 addr
```

---

## FASE 5: Verificar conectividad base (antes de las reglas de Jake)

1. **En `G6-Cliente-LAN`:**
   ```bash
   ping -c 2 192.168.16.1
   ping -c 2 172.16.6.10
   curl -k https://172.16.6.10
   ```
2. **En `G6-Web-DMZ`:**
   ```bash
   ping -c 2 172.16.6.1
   ping -c 2 192.168.16.10
   ```
3. **En `G6-Firewall`:**
   ```bash
   ping -c 2 8.8.8.8
   ```
4. **En tu PC Windows (PowerShell o CMD):**
   ```powershell
   ipconfig
   ```
   Anota la IPv4 de `VMware Network Adapter VMnet8` y prueba:
   ```powershell
   ping <IP_WAN_DEL_FIREWALL>
   ```

*(Nota: es normal que `ping 8.8.8.8` desde LAN o DMZ todavía NO funcione hasta que Jake agregue las reglas de NAT/masquerade en `nftables`).*

---

## Datos a compartir con tu grupo al terminar la Fase 5
Envía a **Jake (B)** y **Leonardo (C)**:
- Nombres de las 3 interfaces del Firewall (`IF_WAN`, `IF_LAN`, `IF_DMZ`)
- IP WAN del Firewall (`192.168.X.Y`)
- IP `VMnet8` de tu PC Windows (`192.168.X.1`)
