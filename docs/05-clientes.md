# Clientes · PC Linux y PC Windows

Los dos clientes sirven para comprobar que el DHCP y el DNS del router funcionan y para acceder a los servicios del grupo como lo haría un usuario.

| Dato | PC Linux | PC Windows |
|---|---|---|
| **Nombre del equipo** | `PC-LINUX-N06` | `PC-WIN-N06` |
| **Plantilla de Isard** | Ubuntu Desktop | Windows |
| **Red de Isard** | ASIXc2-ITB6a (Intranet) | ASIXc2-ITB6a (Intranet) |
| **IP** | Por DHCP (`10.6.2.100`) | Por DHCP (`10.6.2.102`) |
| **Puerta de enlace y DNS** | `10.6.2.1` (R-N06) | `10.6.2.1` (R-N06) |
| **Usuario** | `bchecker` | `bchecker` |
| **Responsable** | Aman | Aman |

## Índice

1. [PC Linux](#1-pc-linux)
2. [PC Windows](#2-pc-windows)
3. [Resumen de pruebas](#3-resumen-de-pruebas)

---

## 1. PC Linux

### 1.1 Creación

Hemos creado un escritorio a partir de la plantilla **Ubuntu Desktop**, conectado solo a la red **ASIXc2-ITB6a**. La red se queda en automático (DHCP).

### 1.2 Nombre del equipo y usuario bchecker

Cambiamos el nombre del equipo:

```bash
sudo hostnamectl set-hostname PC-LINUX-N06
```

Abrimos un terminal y creamos el usuario (contraseña `bchecker121`). En nuestro caso el usuario ya existía, así que solo le hemos dado permisos de administrador:

```bash
sudo adduser bchecker
sudo usermod -aG sudo bchecker
```

```text
fatal: L'usuari «bchecker» ja existeix.
```

### 1.3 Comprobaciones

**IP recibida por DHCP**

```bash
ip a
```

```text
2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1446 qdisc fq_codel state UP
    inet 10.6.2.100/24 brd 10.6.2.255 scope global dynamic noprefixroute enp1s0
```

El cliente ha recibido la `10.6.2.100`, la primera IP del rango del DHCP.

**Puerta de enlace**

```bash
ip route
```

```text
default via 10.6.2.1 dev enp1s0 proto dhcp src 10.6.2.100 metric 100
10.6.2.0/24 dev enp1s0 proto kernel scope link src 10.6.2.100 metric 100
```

La puerta de enlace es el router (`10.6.2.1`) y la ha dado el DHCP (`proto dhcp`).

**DNS y conectividad**

| Comando | Resultado |
|---|---|
| `ping -c2 r` | `PING r.g06.lan (10.6.2.1)` · 2 enviados, 2 recibidos, 0 % de pérdida |
| `ping -c2 r-n06` | `PING r-n06.g06.lan (10.6.2.1)` · 2 enviados, 2 recibidos, 0 % de pérdida |
| `ping -c2 8.8.8.8` | 2 enviados, 2 recibidos, 0 % de pérdida · tiempo medio 13 ms |

- `r` y `r-n06` se resuelven a `10.6.2.1`: el DNS funciona y el dominio `g06.lan` se añade solo.
- `8.8.8.8` responde: tenemos salida a Internet a través del router.

**Aplicación web**

En el navegador abrimos `http://w-n06.g06.lan` para ver la aplicación. Se muestra la tabla `equipaments` con sus 2709 filas.

![Aplicación web del servidor W-N06 vista desde el PC Linux](img/pc-linux-aplicacion-web.png)

---

## 2. PC Windows

### 2.1 Creación

Hemos creado un escritorio nuevo en IsardVDI a partir de la plantilla **Windows**. En *Editar → Hardware → Redes* hemos dejado la red **ASIXc2-ITB6a**. No le hemos puesto la red Default: así todo el tráfico del cliente pasa por el router y las pruebas son reales.

El adaptador de red lo hemos dejado en automático (DHCP), que es como viene por defecto.

### 2.2 Usuario bchecker

Hemos abierto `cmd` como administrador y hemos creado el usuario que pide el enunciado:

```bat
net user bchecker bchecker121 /add
net localgroup Administradores bchecker /add
```

```text
Se ha completado el comando correctamente.
Se ha completado el comando correctamente.
```

Hemos comprobado que se ha creado bien:

```bat
net user bchecker
```

```text
Nombre de usuario                    bchecker
Cuenta activa                        Sí
Miembros del grupo local             *Administradores
                                     *Usuarios
Se ha completado el comando correctamente.
```

### 2.3 Nombre del equipo

Hemos cambiado el nombre del equipo en *Configuración → Sistema → Información → Cambiar el nombre de este equipo*. Hemos puesto `PC-WIN-N06` (antes era `DESKTOP-N65CDQ5`) y hemos reiniciado.

### 2.4 DHCP

Hemos liberado la IP y hemos pedido una nueva para ver que la da nuestro servidor DHCP:

```bat
ipconfig /release
ipconfig /renew
ipconfig /all
```

```text
Nombre de host. . . . . . . . . . . . . . : PC-WIN-N06
Lista de búsqueda de sufijos DNS. . . . . : g06.lan

Adaptador de Ethernet Ethernet 2:
   Sufijo DNS específico para la conexión. . : g06.lan
   DHCP habilitado . . . . . . . . . . . . . : sí
   Dirección IPv4. . . . . . . . . . . . . . : 10.6.2.102(Preferido)
   Máscara de subred . . . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . : 10.6.2.1
   Servidor DHCP . . . . . . . . . . . . . . : 10.6.2.1
   Servidores DNS. . . . . . . . . . . . . . : 10.6.2.1
```

| Campo | Valor esperado | Resultado |
|---|---|---|
| DHCP habilitado | Sí | Sí |
| Dirección IPv4 | Entre `10.6.2.100` y `10.6.2.200` | `10.6.2.102` |
| Máscara de subred | `255.255.255.0` | `255.255.255.0` |
| Puerta de enlace predeterminada | `10.6.2.1` | `10.6.2.1` |
| Servidor DHCP | `10.6.2.1` | `10.6.2.1` |
| Servidores DNS | `10.6.2.1` | `10.6.2.1` |
| Sufijo DNS | `g06.lan` | `g06.lan` |

Mientras tanto, en el router teníamos abierto el registro del DHCP para verlo en directo:

```bash
sudo journalctl -u isc-dhcp-server -f
```

```text
R-N06 dhcpd: DHCPRELEASE of 0.0.0.0 from 52:54:00:25:f1:37 via enp3s0 (not found)
R-N06 dhcpd: DHCPDISCOVER from 52:54:00:25:f1:37 (PC-WIN-N06) via enp3s0
R-N06 dhcpd: DHCPOFFER on 10.6.2.102 to 52:54:00:25:f1:37 (PC-WIN-N06) via enp3s0
R-N06 dhcpd: DHCPREQUEST for 10.6.2.102 (10.6.2.1) from 52:54:00:25:f1:37 (PC-WIN-N06) via enp3s0
R-N06 dhcpd: DHCPACK on 10.6.2.102 to 52:54:00:25:f1:37 (PC-WIN-N06) via enp3s0
```

Aparecen los cuatro pasos del DHCP (**DISCOVER → OFFER → REQUEST → ACK**) con la MAC y el nombre del cliente Windows.

### 2.5 DNS

| Comando | Resultado |
|---|---|
| `nslookup r` | `Servidor: 10.6.2.1` · `Non-existent domain` |
| `nslookup r-n06` | `r-n06.g06.lan` → `10.6.2.1` |
| `nslookup w-n06` | `w-n06.g06.lan` → `10.6.1.10` |
| `nslookup b-n06` | `b-n06.g06.lan` → `10.6.2.10` |
| `nslookup google.com` | Respuesta no autoritativa → `173.194.76.x` (y direcciones IPv6) |
| `nslookup noexisteix.g06.lan` | `Non-existent domain` |

- Todas las consultas las responde nuestro servidor DNS (`10.6.2.1`).
- `r-n06`, `w-n06` y `b-n06` se resuelven con el sufijo `g06.lan` que da el DHCP.
- `google.com` se resuelve gracias a los *forwarders* del router.
- Un nombre que no existe en la zona devuelve `Non-existent domain`, que es lo correcto.
- `nslookup r` no lo ha encontrado, aunque `r-n06` sí. El registro `r` existe en la zona (el PC Linux lo resuelve con `ping r`), así que en Windows lo comprobamos con el nombre completo: `nslookup r.g06.lan`.

### 2.6 Conectividad y paso por el router

| Comando | Resultado |
|---|---|
| `ping 10.6.2.1` | 4 enviados, 4 recibidos, 0 % perdidos |
| `ping 8.8.8.8` | 4 enviados, 4 recibidos, 0 % perdidos · media 10 ms |
| `tracert -d 8.8.8.8` | El primer salto es `10.6.2.1` |

```text
Traza a 8.8.8.8 sobre caminos de 30 saltos como máximo.

  1    <1 ms    <1 ms    <1 ms  10.6.2.1
  2    <1 ms    <1 ms    <1 ms  192.168.120.1
  ...
 14    10 ms    11 ms    11 ms  8.8.8.8

Traza completa.
```

El primer salto es el router (`10.6.2.1`) y el segundo es la red de Isard que hay detrás: el cliente sale a Internet a través de R-N06.

Para demostrar que el tráfico pasa por el firewall, hemos mirado en el router los contadores de la regla de la Intranet después del `ping 8.8.8.8`:

```bash
sudo iptables -L FORWARD -n -v --line-numbers
```

```text
num  pkts bytes target          in      out     source       destination
1    5242 9964K DOCKER-USER     *       *       0.0.0.0/0    0.0.0.0/0
2    5242 9964K DOCKER-FORWARD  *       *       0.0.0.0/0    0.0.0.0/0
3    5126 9953K ACCEPT          *       *       0.0.0.0/0    0.0.0.0/0    state RELATED,ESTABLISHED
4      97  5076 ACCEPT          enp3s0  *       0.0.0.0/0    0.0.0.0/0
5       0     0 ACCEPT          enp2s0  enp1s0  0.0.0.0/0    0.0.0.0/0
6       0     0 ACCEPT          enp2s0  enp3s0  10.6.1.10    10.6.2.10    tcp dpt:3306
7       0     0 DROP            enp2s0  enp3s0  0.0.0.0/0    0.0.0.0/0
```

La regla 4 (tráfico que sale de la Intranet por `enp3s0`) tiene 97 paquetes, y la regla 3 cuenta las respuestas que vuelven. Las reglas 1 y 2 las añade Docker automáticamente.

---

## 3. Resumen de pruebas

| Prueba | PC Linux | PC Windows |
|---|---|---|
| Recibe IP por DHCP | ✅ `10.6.2.100` | ✅ `10.6.2.102` |
| Puerta de enlace `10.6.2.1` | ✅ | ✅ |
| DNS `10.6.2.1` y sufijo `g06.lan` | ✅ | ✅ |
| Resuelve `r-n06` | ✅ | ✅ |
| Resuelve `r` | ✅ | Con `nslookup` hay que escribir `r.g06.lan` (ver 2.5) |
| Sale a Internet | ✅ | ✅ |
| El tráfico pasa por el router | — | ✅ `tracert` y contadores de `iptables` |
| Accede a la aplicación web | ✅ | — |
| Usuario `bchecker` creado | ✅ | ✅ (grupo Administradores) |
