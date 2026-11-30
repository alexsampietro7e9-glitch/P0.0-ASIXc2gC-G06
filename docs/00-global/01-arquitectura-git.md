# Arquitectura, direccionamiento IP, SSH y Git

**Proyecto:** P0.0-ASIXc2gC-G06 · **Equipo:** 06 · **Dominio interno:** `g06.lan`

Este documento describe cómo está construida la infraestructura completa, por qué se ha diseñado así y cómo se relacionan las máquinas entre sí. El detalle de instalación de cada máquina está en su propio documento (ver [Índice](#índice)).

> Este documento se basa en la documentación de cada máquina. Lo que no se ha podido verificar o queda como limitación está recogido en el apartado [13](#13-limitaciones-conocidas-y-mejoras).

## Índice

1. [Descripción general](#1-descripción-general)
2. [Diagrama de red](#2-diagrama-de-red)
3. [Redes y zonas](#3-redes-y-zonas)
4. [Direccionamiento IP](#4-direccionamiento-ip)
5. [Servicios y puertos](#5-servicios-y-puertos)
6. [Política de firewall y flujos permitidos](#6-política-de-firewall-y-flujos-permitidos)
7. [DNS y DHCP](#7-dns-y-dhcp)
8. [Dependencias entre máquinas](#8-dependencias-entre-máquinas)
9. [Justificación del diseño](#9-justificación-del-diseño)
10. [Usuario `bchecker` y acceso SSH](#10-usuario-bchecker-y-acceso-ssh)
11. [Git y flujo de trabajo](#11-git-y-flujo-de-trabajo)
12. [Ficheros de configuración clave](#12-ficheros-de-configuración-clave)
13. [Limitaciones conocidas y mejoras](#13-limitaciones-conocidas-y-mejoras)
14. [Reparto de responsabilidades](#14-reparto-de-responsabilidades)

---

## 1. Descripción general

La infraestructura es una arquitectura **multicapa** desplegada en NuvuletVDI (Isard). Un único router, `R-N06`, conecta tres redes y aplica NAT y firewall:

- **Capa de presentación (DMZ):** servidor web `W-N06` (Apache + PHP, con HTTPS y redirección desde el puerto 80) y servidor FTP `F-N06` (vsftpd con chroot).
- **Capa de datos (Intranet):** base de datos `B-N06` (MySQL 8.0) con el dataset de equipamientos de OpenData Barcelona.
- **Servicios de red (en el router):** DNS (Bind9), DHCP (isc-dhcp-server) y monitorización (Uptime Kuma en Docker).
- **Clientes (Intranet):** `PC-LINUX-N06` y `PC-WIN-N06`, que obtienen IP, puerta de enlace y DNS del router por DHCP y acceden a la aplicación como lo haría un usuario.

Flujo principal de la aplicación: el cliente pide la página a `W-N06`, y `W-N06` consulta a `B-N06` por TCP 3306 atravesando el router. Los clientes **nunca** hablan directamente con la base de datos.

## 2. Diagrama de red

![Diagrama](../img/diagrama.png)

## 3. Redes y zonas

| Red en Isard | Zona | Rango | Función |
|---|---|---|---|
| `Default` | NAT / salida a Internet | DHCP de Isard (`192.168.120.0/22`) | Salida a Internet del router y de los servidores (instalar paquetes, GitHub) |
| `ASIXc2-ITB6` | **DMZ** | `10.6.1.0/24` | Servicios accesibles por los clientes: web y FTP |
| `ASIXc2-ITB6a` | **Intranet** | `10.6.2.0/24` | Datos (BD) y clientes |

Los clientes (`PC-LINUX-N06` y `PC-WIN-N06`) solo están conectados a `ASIXc2-ITB6a`, **sin** la red `Default`: todo su tráfico pasa por `R-N06`, de modo que las pruebas son reales. Tras el router, el siguiente salto es la puerta de enlace de Isard (`192.168.120.1`, visible en el `tracert` del cliente Windows).

## 4. Direccionamiento IP

| Equipo | Rol | Interfaz | Red | IP | Asignación |
|---|---|---|---|---|---|
| `R-N06` | Router, DNS, DHCP, monitor | `enp1s0` | NAT (Isard) | `192.168.121.184/22` (ejemplo) | DHCP |
| | | `enp2s0` | DMZ | `10.6.1.1/24` | Estática |
| | | `enp3s0` | Intranet | `10.6.2.1/24` | Estática |
| `W-N06` | Servidor web | `enp1s0` | NAT (Isard) | DHCP | DHCP |
| | | `enp3s0` | DMZ | `10.6.1.10/24` | Estática |
| `F-N06` | Servidor FTP | `enp1s0` | NAT (Isard) | `192.168.121.92/22` (ejemplo) | DHCP |
| | | `enp2s0` | DMZ | `10.6.1.20/24` | Estática |
| `B-N06` | Base de datos | `enp1s0` | NAT (Isard) | DHCP | DHCP |
| | | `enp3s0` | Intranet | `10.6.2.10/24` | Estática |
| `PC-LINUX-N06` | Cliente Linux | `enp1s0` | Intranet | `10.6.2.100/24` (del rango `.100–.200`) | DHCP (router) |
| `PC-WIN-N06` | Cliente Windows | `Ethernet 2` | Intranet | `10.6.2.102/24` (del rango `.100–.200`) | DHCP (router) |

Notas:

- Las IPs del lado `Default` las asigna Isard por DHCP y **pueden cambiar**; no se usan en ninguna configuración del proyecto.
- Todos los servidores tienen **dos interfaces**: una hacia la red `Default` (solo para instalar paquetes, acceder a GitHub y gestión por SSH) y otra hacia su zona (DMZ o Intranet).
- El nombre de la interfaz hacia la zona depende de la VM (`enp2s0` en `F-N06`, `enp3s0` en `W-N06` y `B-N06`). Se comprueba siempre con `ip -br a` antes de editar el Netplan.
- `W-N06` solo tiene una ruta por defecto (por `enp1s0`) y una **ruta estática** `10.6.2.0/24 via 10.6.1.1` por `enp3s0` para llegar a la Intranet a través del router. Sin esta ruta, la aplicación no conecta con MySQL aunque el firewall esté bien.
- `B-N06` tiene la ruta inversa `10.6.1.0/24 via 10.6.2.1` por `enp3s0`, necesaria para responder a `W-N06` por el router y no por la red `Default`.
- Los clientes tienen una única interfaz, en la Intranet. Reciben por DHCP la IP, la máscara `255.255.255.0`, la puerta de enlace `10.6.2.1`, el DNS `10.6.2.1` y el sufijo `g06.lan`. Las IPs concretas (`.100` en Linux, `.102` en Windows) son las que se concedieron en las pruebas y pueden cambiar al renovar la concesión.

## 5. Servicios y puertos

| Máquina | Servicio | Puerto | Quién puede acceder |
|---|---|---|---|
| `R-N06` | SSH | 22/TCP | Administración |
| `R-N06` | DNS (Bind9) | 53/UDP y TCP | DMZ e Intranet |
| `R-N06` | DHCP | 67-68/UDP | Solo Intranet (`enp3s0`) |
| `R-N06` | Uptime Kuma (Docker) | 3001/TCP | Administración (verificado desde la Intranet: `http://r-n06.g06.lan:3001`) |
| `W-N06` | Apache + PHP (HTTP, redirige a HTTPS) | 80/TCP | Clientes |
| `W-N06` | Apache + PHP (HTTPS, certificado autofirmado) | 443/TCP | Clientes |
| `W-N06` | SSH | 22/TCP | Administración |
| `F-N06` | FTP (control) | 21/TCP | Clientes |
| `F-N06` | FTP (datos pasivo) | 40000-40100/TCP | Clientes |
| `F-N06` | SSH | 22/TCP | Administración |
| `B-N06` | MySQL | 3306/TCP | **Solo `W-N06` (`10.6.1.10`)** |
| `B-N06` | SSH | 22/TCP | Administración |

Cortafuegos locales: `W-N06`, `F-N06` y `B-N06` usan UFW con política `deny incoming`. Ver [6.2](#62-cortafuegos-locales-ufw).

### 5.1 Monitores de Uptime Kuma

Uptime Kuma corre en `R-N06` como contenedor Docker (imagen `louislam/uptime-kuma:1`, `--restart=always`, volumen `uptime-kuma`). Hay un monitor por servicio, con intervalo de 60 s y 0 reintentos. No hay notificaciones configuradas: el estado se consulta en el panel.

| Monitor | Tipo | Destino | Qué comprueba |
|---|---|---|---|
| Router | Ping | `10.6.2.1` | El router responde |
| Internet | Ping | `8.8.8.8` | Salida a Internet a través del NAT |
| Servidor web | HTTP(s) | `http://10.6.1.10` | Apache sirve la web |
| Servidor FTP | TCP Port | `10.6.1.20:21` | vsftpd escucha |
| Base de datos | TCP Port | `10.6.2.10:3306` | MySQL escucha |
| SSH W-N06 | TCP Port | `10.6.1.10:22` | SSH del servidor web |
| SSH F-N06 | TCP Port | `10.6.1.20:22` | SSH del servidor FTP |
| SSH B-N06 | TCP Port | `10.6.2.10:22` | SSH de la base de datos |
| DNS | DNS (registro A) | `r-n06.g06.lan` consultando a `10.6.2.1:53` | Bind9 resuelve el nombre del router |

Todos los monitores se comprueban desde el propio router. Dos de ellos (servidor web y base de datos) tienen una limitación conocida, descrita en el apartado [13](#13-limitaciones-conocidas-y-mejoras).

## 6. Política de firewall y flujos permitidos

### 6.1 Router (`iptables`, cadena `FORWARD`)

Reglas aplicadas en `R-N06`, en este orden (guardadas en `/etc/iptables/rules.v4`):

| Nº | Regla | Efecto |
|---|---|---|
| 1 | `-m state --state ESTABLISHED,RELATED -j ACCEPT` | Deja pasar las respuestas de conexiones ya abiertas |
| 2 | `-i enp3s0 -j ACCEPT` | La Intranet puede ir a cualquier sitio |
| 3 | `-i enp2s0 -o enp1s0 -j ACCEPT` | La DMZ puede salir a Internet |
| 4 | `-i enp2s0 -o enp3s0 -s 10.6.1.10 -d 10.6.2.10 -p tcp --dport 3306 -j ACCEPT` | **Única excepción**: `W-N06` puede consultar MySQL en `B-N06` |
| 5 | `-i enp2s0 -o enp3s0 -j DROP` | El resto del tráfico de la DMZ hacia la Intranet se bloquea |

NAT: `iptables -t nat -A POSTROUTING -o enp1s0 -j MASQUERADE` (las dos redes internas salen a Internet con la IP del router). El reenvío está activado con `net.ipv4.ip_forward=1`.

Comprobación con `sudo iptables -L FORWARD -n -v --line-numbers` (política `ACCEPT`): como Docker se instala después del firewall, añade al principio las cadenas `DOCKER-USER` y `DOCKER-FORWARD`, así que las cinco reglas de la tabla aparecen en las líneas 3 a 7. Tras un `ping 8.8.8.8` desde el cliente Windows, la regla de la Intranet (`-i enp3s0`) cuenta 97 paquetes y la de `ESTABLISHED,RELATED` cuenta las respuestas, mientras que las reglas de la DMZ están a 0. Esto confirma que el tráfico de los clientes pasa por el router y por el firewall.

### 6.2 Cortafuegos locales (UFW)

| Máquina | Política | Reglas permitidas |
|---|---|---|
| `W-N06` | `deny incoming` / `allow outgoing` | `22/tcp`, `80/tcp` y `443/tcp` desde cualquiera |
| `B-N06` | `deny incoming` / `allow outgoing` | `22/tcp` desde cualquiera; `3306/tcp` solo desde `10.6.1.10` |
| `F-N06` | `deny incoming` / `allow outgoing` | `22/tcp`, `21/tcp` y `40000:40100/tcp` desde cualquiera |

La base de datos tiene así **doble protección**: el router solo deja pasar a `W-N06` y el UFW de `B-N06` vuelve a filtrar el mismo origen.

### 6.3 Matriz de flujos

| Origen | Destino | Puerto | Permitido | Motivo |
|---|---|---|---|---|
| Clientes (Intranet) | `W-N06` | TCP 80 (redirige) y 443 | ✅ | Acceso a la aplicación (`https://w-n06.g06.lan`) |
| Clientes (Intranet) | `F-N06` | TCP 21 + 40000-40100 | ✅ | Acceso FTP |
| Clientes (Intranet) | `B-N06` | TCP 3306 | ❌ | Lo bloquea el UFW de `B-N06` (solo acepta `W-N06`) |
| `W-N06` | `B-N06` | TCP 3306 | ✅ | Consultas de la aplicación |
| DMZ (resto) | Intranet | cualquiera | ❌ | Regla 5 del router |
| DMZ | Internet | cualquiera | ✅ | Actualizaciones (por NAT) |
| Intranet | Internet | cualquiera | ✅ | Actualizaciones y navegación (por NAT) |
| Cualquiera | `R-N06` | UDP/TCP 53 | ✅ | DNS |
| Clientes Intranet | `R-N06` | UDP 67/68 | ✅ | DHCP |
| Administración | Todas | TCP 22 | ✅ | SSH con `bchecker` |
| `R-N06` (Uptime Kuma) | `W-N06` (22, 80), `F-N06` (21, 22), `B-N06` (22, 3306) | TCP | ✅ salvo `B-N06:3306` ⚠️ | Monitorización. El tráfico sale del propio router, no pasa por `FORWARD`; el UFW de `B-N06` puede bloquear el 3306 (ver [13](#13-limitaciones-conocidas-y-mejoras)) |

## 7. DNS y DHCP

Ambos servicios corren en `R-N06`. Los servidores tienen IP fija; solo los clientes de la Intranet usan DHCP.

### 7.1 DNS (Bind9)

- Dominio: `g06.lan` (zona maestra en `/etc/bind/db.g06.lan`).
- Reenviadores: `8.8.8.8` y `1.1.1.1`. Recursión activada, `allow-query { any; }`, `dnssec-validation no`.

| Nombre | Tipo | Valor |
|---|---|---|
| `r-n06.g06.lan` | A | `10.6.2.1` |
| `r.g06.lan` | A | `10.6.2.1` |
| `w-n06.g06.lan` | A | `10.6.1.10` |
| `f-n06.g06.lan` | A | `10.6.1.20` |
| `b-n06.g06.lan` | A | `10.6.2.10` |

Pruebas realizadas:

| Desde | Comando | Resultado |
|---|---|---|
| `R-N06` | `dig @localhost r.g06.lan` y `r-n06.g06.lan` | `10.6.2.1` (`NOERROR`, bandera `aa`) |
| `R-N06` | `dig @localhost google.com` | `NOERROR`: los reenviadores funcionan |
| `PC-LINUX-N06` | `ping r` y `ping r-n06` | Resuelven a `10.6.2.1` (el sufijo `g06.lan` se añade solo) |
| `PC-WIN-N06` | `nslookup r-n06`, `w-n06`, `b-n06` | `10.6.2.1`, `10.6.1.10`, `10.6.2.10` |
| `PC-WIN-N06` | `nslookup google.com` | Respuesta no autoritativa (reenviadores) |
| `PC-WIN-N06` | `nslookup noexisteix.g06.lan` | `Non-existent domain` (correcto) |

Nota: en el cliente Windows, `nslookup r` devolvió `Non-existent domain`, mientras que `nslookup r-n06` sí resuelve y `ping r` desde Linux resuelve a `10.6.2.1`. El registro `r` existe en la zona, así que en Windows se usa el nombre completo (`r.g06.lan`). Ver [13](#13-limitaciones-conocidas-y-mejoras).

### 7.2 DHCP (isc-dhcp-server)

Solo escucha en `enp3s0` (Intranet).

| Parámetro | Valor |
|---|---|
| Subred | `10.6.2.0/255.255.255.0` |
| Rango | `10.6.2.100` – `10.6.2.200` |
| Puerta de enlace | `10.6.2.1` |
| DNS | `10.6.2.1` |
| Dominio | `g06.lan` |
| Concesión | 600 s por defecto, 7200 s máximo |

Resultado verificado en los dos clientes:

| Cliente | IP recibida | Puerta de enlace | DNS | Salida a Internet |
|---|---|---|---|---|
| `PC-LINUX-N06` | `10.6.2.100` (`proto dhcp`) | `10.6.2.1` | `10.6.2.1`, `r` y `r-n06` resuelven | `ping 8.8.8.8` responde (13 ms de media) |
| `PC-WIN-N06` | `10.6.2.102` | `10.6.2.1` | `10.6.2.1`, sufijo `g06.lan` | `ping 8.8.8.8` responde (10 ms de media) y `tracert` pasa por `10.6.2.1` |

En el registro del router (`journalctl -u isc-dhcp-server -f`) se ve el intercambio completo del cliente Windows: `DHCPDISCOVER → DHCPOFFER → DHCPREQUEST → DHCPACK` sobre `10.6.2.102`, con su MAC y el nombre `PC-WIN-N06`.

### 7.3 DNS en los servidores

| Servidor | DNS en su Netplan |
|---|---|
| `W-N06` | `10.6.1.1` (`R-N06`, lado DMZ) |
| `B-N06` | `10.6.2.1` (`R-N06`, lado Intranet) |
| `F-N06` | No configurado |

`F-N06` no tiene `nameservers` en su Netplan: no resuelve `g06.lan` por nombre y se administra por IP (`10.6.1.20`). Si se quisiera, bastaría añadir `10.6.1.1` como DNS. En cuanto a Bind9, la configuración no limita `listen-on` (escucha en todas las interfaces IPv4) y tiene `allow-query { any; }`, por lo que responde también por `10.6.1.1`; las pruebas documentadas se hicieron en `localhost` y desde la Intranet, no desde la DMZ. Ver [13](#13-limitaciones-conocidas-y-mejoras).

## 8. Dependencias entre máquinas

| Máquina | Depende de | Para qué |
|---|---|---|
| `W-N06` | `R-N06` (regla FORWARD y ruta `10.6.2.0/24`) | Llegar a la base de datos |
| `W-N06` | `B-N06` (usuario MySQL con `SELECT` y `bind-address`) | Mostrar los datos |
| `B-N06` | `R-N06` | Recibir tráfico solo desde `W-N06` |
| Clientes | `R-N06` (DHCP y DNS) | Obtener IP y resolver `w-n06.g06.lan` |
| Clientes | `W-N06` y `B-N06` | Ver la aplicación (la web falla sin BD) |
| Clientes | Reglas FORWARD de `R-N06` (NAT) | Salir a Internet |
| `R-N06` (Uptime Kuma) | `W-N06`, `F-N06`, `B-N06` | Monitorizar sus puertos |
| Todos | Red `Default` de Isard | Instalar paquetes y acceder a GitHub |

Orden de despliegue recomendado: `R-N06` (red y firewall) → `B-N06` (MySQL e importación) → `W-N06` (web) → `F-N06` → clientes.

## 9. Justificación del diseño

| Decisión | Motivo |
|---|---|
| **DMZ separada de la Intranet** | Los servicios expuestos (web, FTP) quedan en una zona aislada de los datos. Si un servidor de la DMZ se compromete, no tiene acceso libre a la Intranet. |
| **Un solo agujero DMZ → Intranet (3306 desde `W-N06`)** | Principio de mínimo privilegio: solo se abre lo imprescindible para la aplicación. |
| **BD sin acceso desde clientes ni Internet** | La base de datos solo es accesible a través de la aplicación, no directamente. |
| **Usuario `webuser` de solo lectura** | La aplicación solo necesita `SELECT`; así una inyección SQL no puede modificar los datos. |
| **FTP con chroot y sin acceso anónimo** | Cada usuario queda encerrado en su carpeta y no puede ver el resto del servidor. |
| **Router con NAT** | Las redes internas usan direccionamiento privado y salen a Internet con una única IP. |
| **IP fija en servidores, DHCP en clientes** | Los servicios necesitan direcciones estables (DNS, firewall); los clientes no. |
| **DNS propio (`g06.lan`)** | Permite acceder por nombre (`w-n06.g06.lan`) y es un requisito del enunciado (`R-N06` y `R`). |
| **Uptime Kuma en el router** | Un punto central con visibilidad sobre todas las redes. |

## 10. Usuario `bchecker` y acceso SSH

El enunciado exige un usuario administrador común en **todas** las máquinas: `bchecker` (contraseña `bchecker121`), miembro del grupo `sudo`.

```bash
sudo adduser bchecker
sudo usermod -aG sudo bchecker
```

Todas las máquinas tienen `openssh-server` instalado y habilitado:

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

| Equipo | Comando de acceso |
|---|---|
| `R-N06` | `ssh bchecker@10.6.1.1` (o `10.6.2.1`) |
| `W-N06` | `ssh bchecker@10.6.1.10` |
| `F-N06` | `ssh bchecker@10.6.1.20` |
| `B-N06` | `ssh bchecker@10.6.2.10` |

**Desde dónde se administra cada máquina:**

- `W-N06` y `F-N06` (DMZ): desde un cliente de la Intranet, ya que la Intranet puede ir a cualquier sitio (regla 2 del router).
- `B-N06` (Intranet): desde un cliente de la Intranet (`10.6.2.100–200`) o desde `R-N06` (`10.6.2.1`). **No** se puede desde la DMZ, porque la regla 5 del router bloquea DMZ → Intranet aunque el UFW de `B-N06` permita el 22.
- Alternativa en todos los servidores: la interfaz `enp1s0` (red de gestión de Isard).

**Usuario `bchecker` en los clientes:**

- `PC-LINUX-N06`: el usuario ya existía en la plantilla (`adduser` responde que ya existe), así que solo se ejecutó `usermod -aG sudo bchecker`.
- `PC-WIN-N06`: se creó desde `cmd` como administrador y queda en el grupo `Administradores` (verificado con `net user bchecker`):

```bat
net user bchecker bchecker121 /add
net localgroup Administradores bchecker /add
```

Los clientes son equipos desde los que se administra, no destinos de administración, por lo que no se documenta SSH en ellos.

> **Seguridad:** la contraseña `bchecker121` es solo de laboratorio, impuesta por el enunciado. En un entorno real se usaría autenticación por clave pública con `PasswordAuthentication no`, `PermitRootLogin no` y `AllowUsers`.

## 11. Git y flujo de trabajo

**Repositorio:** `P0.0-ASIXc2gC-G06` (GitHub) · **Rama principal:** `main`

### 11.1 Autenticación

`W-N06` se autentica en GitHub con un par de claves SSH (`ed25519`), sin contraseña:

```bash
ssh-keygen -t ed25519 -C "w-n06@P0.0-ASIXc2gC-G06" -f ~/.ssh/id_ed25519_github
```

La clave **pública** se registra en GitHub (*Settings → Deploy keys → Add deploy key*, con *Allow write access*). La **privada** no sale nunca del servidor. Configuración en `~/.ssh/config`:

```text
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes
```

Comprobación: `ssh -T git@github.com`.

El método de autenticación documentado es la clave SSH (*deploy key*). No se describe ningún token de acceso personal (PAT) en los procedimientos del proyecto.

### 11.2 Configuración inicial

```bash
git config --global user.name  "<nombre>"
git config --global user.email "<correo>"
git config --global init.defaultBranch main
git config --global pull.rebase true
```

`pull.rebase true` mantiene el historial lineal (sin commits de *merge* innecesarios).

### 11.3 Flujo de trabajo

```bash
git status
git add docs/02-w-n06.md app/
git commit -m "W-N06: descripción breve del cambio"
git pull --rebase origin main
git push origin main
```

Reglas del equipo:

1. Hacer `pull --rebase` **antes** de cada `push`.
2. Cada integrante trabaja solo en sus archivos (`docs/0X-*.md`), lo que evita conflictos.
3. Mensajes de commit con prefijo: `R-N06:`, `W-N06:`, `B-N06:`, `F-N06:`, `DOCS:`.
4. No subir claves privadas ni ficheros temporales.

| Situación | Solución |
|---|---|
| `Permission denied (publickey)` | Revisar la deploy key, `~/.ssh/config` y `ssh -T git@github.com` |
| `rejected (non-fast-forward)` | `git pull --rebase origin main` y repetir el `push` |
| Commit con mensaje erróneo (sin `push`) | `git commit --amend -m "nuevo mensaje"` |
| Fichero añadido por error | `git restore --staged <fichero>` |

### 11.4 Despliegue de la aplicación (repositorio → servidor)

```bash
cd ~/P0.0-ASIXc2gC-G06
git pull --rebase origin main
sudo rsync -av app/ /var/www/w-n06/public/
sudo chown -R www-data:www-data /var/www/w-n06/public
sudo systemctl reload apache2
```

```text
Edición → git add/commit → git push → (W-N06) git pull → rsync → Apache
```

Notas sobre el despliegue:

- Apache publica desde `/var/www/w-n06/public/` (`index.php` y `style.css`), no desde `/var/www/html/`.
- `db.php` no forma parte del despliegue: está fuera del DocumentRoot, en `/etc/w-n06/db.php` (`640`), y `rsync` no lo toca.
- No se usa `--delete`, para no borrar del destino nada que no esté en el repositorio.
- `app/` debe contener los ficheros reales (`index.php`, `style.css`). Si en el repositorio están guardados como `.md` para verse en GitHub, hay que renombrarlos antes de copiarlos, o Apache no los ejecutaría como PHP.

## 12. Ficheros de configuración clave

| Máquina | Fichero | Función |
|---|---|---|
| `R-N06` | `/etc/netplan/50-cloud-init.yaml` | IPs de las tres interfaces |
| `R-N06` | `/etc/sysctl.conf` | `net.ipv4.ip_forward=1` |
| `R-N06` | `/etc/iptables/rules.v4` | NAT y reglas FORWARD |
| `R-N06` | `/etc/bind/named.conf.options`, `/etc/bind/db.g06.lan` | DNS |
| `R-N06` | `/etc/bind/named.conf.local` | Declaración de la zona `g06.lan` |
| `R-N06` | `/etc/dhcp/dhcpd.conf` | DHCP |
| `R-N06` | `/etc/default/isc-dhcp-server` | Interfaz del DHCP (`INTERFACESv4="enp3s0"`) |
| `R-N06` | `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` | Impide que cloud-init reescriba el Netplan |
| `W-N06` | `/etc/netplan/00-installer-config.yaml` | IP y ruta a la Intranet |
| `W-N06` | `/etc/apache2/sites-available/w-n06.conf` y `w-n06-ssl.conf` | VirtualHosts HTTP (redirige) y HTTPS |
| `W-N06` | `/var/www/w-n06/public/` | DocumentRoot de la aplicación (`index.php`, `style.css`) |
| `W-N06` | `/etc/w-n06/db.php` | Credenciales de la BD (`640`, fuera del DocumentRoot) |
| `W-N06` | `/etc/ssl/w-n06/` | Certificado autofirmado y clave |
| `F-N06` | `/etc/vsftpd.conf`, `/etc/vsftpd.chroot_list` | FTP y chroot |
| `B-N06` | `/etc/netplan/50-cloud-init.yaml` | IP y ruta a la DMZ |
| `B-N06` | `/etc/mysql/mysql.conf.d/mysqld.cnf` | `bind-address` |

La configuración de cada máquina está documentada paso a paso en su propio archivo (`docs/01-r-n06.md` a `docs/05-clientes.md`).

## 13. Limitaciones conocidas y mejoras

Puntos detectados durante la revisión y que conviene reflejar en la memoria como análisis crítico:

| Observación | Mejora propuesta |
|---|---|
| La política por defecto de `FORWARD` es `ACCEPT`: solo se bloquea explícitamente DMZ → Intranet. | Cambiar a `iptables -P FORWARD DROP` y dejar solo las reglas necesarias. |
| La cadena `INPUT` del router también está en `ACCEPT`, y Uptime Kuma (`3001`) queda accesible desde la DMZ. | Restringir `INPUT` (SSH, DNS, DHCP y `3001` solo desde la Intranet). |
| Docker modifica `iptables`; si se cambian reglas hay que reiniciar Docker. | Documentar el orden: firewall primero, Docker después. |
| La contraseña de `bchecker` aparece en claro en la documentación y es también la del panel de Uptime Kuma (la impone el enunciado). Las credenciales de la BD ya están fuera del DocumentRoot (`/etc/w-n06/db.php`, `640`) y en el repositorio solo hay marcadores `<PASSWORD_...>`. | En un entorno real, no documentar contraseñas y gestionar los secretos con variables de entorno o un gestor de secretos. |
| FTP sin cifrado (vsftpd sin TLS). | Activar FTPS (`ssl_enable=YES`) o usar SFTP. |
| Los servidores tienen una segunda interfaz directa a Internet, que evita el router. | En un entorno real, sacar todo el tráfico por el router. |
| Uptime Kuma no tiene notificaciones: solo se ve el estado entrando al panel. Además, los monitores web y de base de datos pueden dar falsos negativos (ver [13](#13-limitaciones-conocidas-y-mejoras)). | Configurar avisos (correo o Telegram) y ajustar esos dos monitores. |
| El monitor del servidor web usa `http://10.6.1.10`, pero `W-N06` redirige a HTTPS con certificado autofirmado. | Monitorizar `https://10.6.1.10` marcando *Ignorar errores TLS/SSL*. |
| El monitor de la base de datos (`10.6.2.10:3306`) sale del router (`10.6.2.1`), y el UFW de `B-N06` solo acepta el 3306 desde `10.6.1.10`. Probablemente aparece caído. | Sustituirlo por un ping, o permitir en el UFW el 3306 desde `10.6.2.1`. |
| `F-N06` no tiene DNS configurado y no resuelve `g06.lan`. | Añadir `10.6.1.1` en `nameservers` de su Netplan. |
| Bind9 solo se probó en `localhost` y desde la Intranet, no desde la DMZ. | Probar `dig @10.6.1.1 r.g06.lan` desde `W-N06`. |
| En Windows, `nslookup r` no resolvió, aunque `r-n06` sí. | Usar `r.g06.lan` o `ping r` en Windows. |
| `CLI-W-N06` (`10.6.1.50`) aparecía en una versión antigua de la documentación y se ha descartado. | Ninguna: queda fuera de la arquitectura final. |
| El procedimiento de despliegue (11.4) está escrito para los ficheros reales de `app/`; si el repositorio los guarda como `.md`, no se pueden copiar tal cual. | Guardar `index.php` y `style.css` reales en `app/`. |

## 14. Reparto de responsabilidades

| Persona | Responsabilidad |
|---|---|
| **Aman** | `R-N06` (NAT, firewall, Bind9, DHCP, Uptime Kuma) y clientes |
| **Alex** | `B-N06` (MySQL e importación del CSV) y `F-N06` (FTP) |
| **Jheremy** | `W-N06` (Apache + PHP), Git |
| **Todos** | Usuario `bchecker`, SSH en sus máquinas y gestión de tareas en ProofHub |

---

**Documentación relacionada:** [R-N06](../01-r-n06.md) · [W-N06](../02-w-n06.md) · [F-N06](../03-f-n06.md) · [B-N06](../04-b-n06.md) · [Clientes](../05-clientes.md)
