# Manual del administrador

Guía básica para mantener la infraestructura del grupo 06. La instalación paso a paso está en el documento de cada máquina.

## 1. Máquinas y servicios

| Máquina | IP | Red | Servicios |
|---|---|---|---|
| **R-N06** | DHCP Isard / `10.6.1.1` / `10.6.2.1` | NAT / DMZ / Intranet | Router, NAT, firewall `iptables`, DNS (bind9), DHCP, Uptime Kuma (Docker), SSH |
| **W-N06** | `10.6.1.10` | DMZ | Apache + PHP (HTTPS), UFW, SSH |
| **F-N06** | `10.6.1.20` | DMZ | vsftpd, UFW, SSH |
| **B-N06** | `10.6.2.10` | Intranet | MySQL (`equipaments_db`), UFW, SSH |
| **PC Linux / PC Windows** | DHCP `10.6.2.100–200` | Intranet | Clientes |

- Dominio interno: `g06.lan`.
- Usuario de administración en todas las máquinas: `bchecker` (con `sudo`).
- Orden para encender todo: **R-N06 → B-N06 → W-N06 → F-N06 → clientes**.

## 2. Acceso

Desde un cliente de la Intranet:

```bash
ssh bchecker@r-n06.g06.lan
ssh bchecker@w-n06.g06.lan
ssh bchecker@f-n06.g06.lan
ssh bchecker@b-n06.g06.lan
```

Si SSH no responde, entrar desde el visor de IsardVDI.

## 3. Comprobación rápida

Abrir el monitor en `http://r-n06.g06.lan:3001`. Si los 9 monitores están en verde, todo funciona.

| Monitor | Qué comprueba |
|---|---|
| Router | Ping a `10.6.2.1` |
| Internet | Ping a `8.8.8.8` |
| Servidor web | HTTP a `10.6.1.10` |
| Servidor FTP | Puerto 21 de `10.6.1.20` |
| Base de datos | Puerto 3306 de `10.6.2.10` |
| SSH W-N06 / F-N06 / B-N06 | Puerto 22 de cada servidor |
| DNS | Que `r-n06.g06.lan` se resuelve en `10.6.2.1` |

Si un monitor sale en rojo, revisar esa máquina con el apartado 5.

## 4. Servicios

| Máquina | Servicio | Ver estado | Reiniciar |
|---|---|---|---|
| R-N06 | DNS | `systemctl status bind9` | `sudo systemctl restart bind9` |
| R-N06 | DHCP | `systemctl status isc-dhcp-server` | `sudo systemctl restart isc-dhcp-server` |
| R-N06 | Monitor | `sudo docker ps` | `sudo docker restart uptime-kuma` |
| W-N06 | Web | `systemctl status apache2` | `sudo systemctl restart apache2` |
| F-N06 | FTP | `systemctl status vsftpd` | `sudo systemctl restart vsftpd` |
| B-N06 | MySQL | `systemctl status mysql` | `sudo systemctl restart mysql` |
| Todas | SSH | `systemctl status ssh` | `sudo systemctl restart ssh` |

Para ver los últimos mensajes de un servicio: `sudo journalctl -u <servicio> -n 50`.

## 5. Tareas habituales

### Ver las reglas del firewall (R-N06)

```bash
sudo iptables -L FORWARD -n -v --line-numbers
sudo iptables -t nat -L -n -v
```

Deben aparecer el `MASQUERADE` y las 5 reglas de `FORWARD`, con la del puerto 3306 **antes** del `DROP`.

Después de cambiar una regla:

```bash
sudo netfilter-persistent save
sudo systemctl restart docker
```

### Añadir un nombre al DNS (R-N06)

1. `sudo nano /etc/bind/db.g06.lan` y añadir la línea, por ejemplo `nuevo IN A 10.6.2.20`.
2. Subir en 1 el número `Serial`.
3. Comprobar y reiniciar:

```bash
sudo named-checkzone g06.lan /etc/bind/db.g06.lan
sudo systemctl restart bind9
```

### Ver las IPs que ha dado el DHCP (R-N06)

```bash
cat /var/lib/dhcp/dhcpd.leases
```

### Crear un usuario de FTP (F-N06)

```bash
sudo adduser --home /srv/ftp/usuario3 --shell /usr/sbin/nologin --no-create-home usuario3
sudo mkdir -p /srv/ftp/usuario3/files
sudo chown root:root /srv/ftp/usuario3
sudo chmod 755 /srv/ftp/usuario3
sudo chown usuario3:usuario3 /srv/ftp/usuario3/files
```

### Ver el firewall local (W-N06, F-N06, B-N06)

```bash
sudo ufw status numbered
```

### Actualizar el sistema

```bash
sudo apt update && sudo apt upgrade
```

## 6. Copia de seguridad de la base de datos (B-N06)

Hacer la copia:

```bash
sudo mysqldump equipaments_db > ~/backup_equipaments_$(date +%F).sql
```

Comprobar los datos:

```bash
sudo mysql equipaments_db -e "SELECT COUNT(*) FROM equipaments;"
```

Debe devolver **2709**.

Restaurar una copia:

```bash
sudo mysql equipaments_db < ~/backup_equipaments_AAAA-MM-DD.sql
```

## 7. Problemas conocidos

| Síntoma | Causa | Solución |
|---|---|---|
| Los clientes no reciben IP | DHCP parado o cliente en otra red de Isard | `sudo systemctl restart isc-dhcp-server` y dejar el cliente solo en ASIXc2-ITB6a |
| No se resuelven los nombres `g06.lan` | bind9 parado | `sudo named-checkconf` y `sudo systemctl restart bind9` |
| El router no resuelve `g06.lan` (Firefox: "Server Not Found") | El router pregunta al DNS de Isard | En `/etc/systemd/resolved.conf`: `DNS=127.0.0.1` y `Domains=g06.lan`; después `sudo systemctl restart systemd-resolved` |
| Los clientes no salen a Internet | Falta el NAT o el reenvío | `sysctl net.ipv4.ip_forward` debe dar `1`; revisar el `MASQUERADE` |
| W-N06 no hace `ping` a B-N06 | Es correcto: el firewall solo deja pasar el puerto 3306 | Probar con `nc -zv 10.6.2.10 3306` desde W-N06 |
| La web dice "No se pudo conectar con la base de datos." | B-N06 parado o firewall | En W-N06: `nc -zv 10.6.2.10 3306`. En B-N06: `systemctl status mysql` y `sudo ufw status` |
| El monitor del servidor web sale caído con *self-signed certificate* | La web usa un certificado autofirmado | En el monitor: *Editar → Avanzado →* marcar "Ignorar error TLS/SSL para sitios web HTTPS" |
| Monitores de F-N06 caídos con `EHOSTUNREACH` | F-N06 apagada o sin IP | Encender F-N06 y comprobar `ip -br a` |
| Uptime Kuma no carga tras tocar el firewall | Docker ha perdido sus reglas | `sudo systemctl restart docker` |
| La IP fija se pierde al reiniciar | cloud-init reescribe netplan | Crear `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` con `network: {config: disabled}` |
| SSH sale `inactive` en el router | En Ubuntu 24.04 arranca a demanda | `sudo systemctl enable --now ssh` |
| FTP: `500 OOPS: ... writable root inside chroot` | La carpeta raíz del usuario es escribible | `sudo chown root:root /srv/ftp/<usuario>` y `sudo chmod 755 /srv/ftp/<usuario>` |
| FTP: entra pero `ls` se queda colgado | Puertos pasivos cerrados | En F-N06: `sudo ufw allow 40000:40100/tcp` |
