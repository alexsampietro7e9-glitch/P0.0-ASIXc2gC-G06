# Manual de usuario

Guía básica para usar los servicios del grupo 06 desde un ordenador de la Intranet (PC Linux o PC Windows).

## 1. Servicios disponibles

| Servicio | Para qué sirve | Dirección |
|---|---|---|
| **Aplicación web** | Consultar los 2709 equipamientos de educación de Barcelona | `https://w-n06.g06.lan` |
| **Servidor de ficheros (FTP)** | Subir y descargar ficheros | `f-n06.g06.lan` (puerto 21) |
| **Monitor de red** | Ver si los servicios funcionan | `http://r-n06.g06.lan:3001` |

Si un nombre no funciona, se puede usar la IP: web `https://10.6.1.10`, FTP `10.6.1.20`, monitor `http://10.6.2.1:3001`.

## 2. Antes de empezar

El ordenador tiene que estar conectado a la red de la Intranet. La configuración de red se recibe sola (DHCP).

Para comprobar que hay red:

| Sistema | Comando | Correcto si… |
|---|---|---|
| Linux | `ip a` | La IP empieza por `10.6.2.` |
| Windows | `ipconfig` | La IP empieza por `10.6.2.` |

## 3. Consultar los equipamientos (web)

1. Abrir el navegador y escribir `https://w-n06.g06.lan`.
2. La primera vez sale un aviso de seguridad porque el certificado es propio del proyecto. La conexión sí va cifrada.
   - **Firefox:** *Avanzado…* → *Aceptar el riesgo y continuar*.
   - **Edge:** *Configuración avanzada* → *Continuar a w-n06.g06.lan*.
3. Aparece la tabla **equipaments** con 25 filas por página.
4. Para cambiar de página, usar **« Anterior** y **Següent »**, abajo.
5. Para buscar un centro en la página, pulsar **Ctrl + F** y escribir el nombre o el barrio.

La aplicación es solo de consulta: no permite modificar datos.

## 4. Guardar y recuperar ficheros (FTP)

Cada usuario tiene su carpeta personal y solo ve la suya. **Los ficheros se guardan dentro de la carpeta `files`.**

Usuarios: `bchecker`, `usuario1` y `usuario2`. La contraseña la da el administrador.

### Desde Windows

1. Abrir el **Explorador de archivos**.
2. Escribir en la barra de direcciones `ftp://f-n06.g06.lan`.
3. Introducir usuario y contraseña.
4. Entrar en `files` y arrastrar los ficheros para subirlos o descargarlos.

### Desde Linux

```bash
ftp f-n06.g06.lan
```

| Comando | Qué hace |
|---|---|
| `cd files` | Entra en la carpeta de trabajo |
| `ls` | Lista los ficheros |
| `put fichero` | Sube un fichero |
| `get fichero` | Descarga un fichero |
| `bye` | Sale |

Si el comando `ftp` no existe: `sudo apt install ftp`.

## 5. Ver el estado de los servicios

Abrir `http://r-n06.g06.lan:3001`. Cada servicio sale en **verde** si funciona y en **rojo** si está caído. Si algo sale en rojo, avisar al administrador.

## 6. Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| No hay conexión | Comprobar la IP (apartado 2). Si no empieza por `10.6.2.`, desconectar y conectar la red |
| "No se ha encontrado el servidor" | Probar con la IP. Si así funciona, avisar al administrador (fallo de DNS) |
| "La conexión no es segura" | Es normal la primera vez: aceptar el aviso (apartado 3) |
| "No se pudo conectar con la base de datos." | Avisar al administrador |
| El FTP dice "Login incorrect" | Revisar usuario (en minúsculas) y contraseña |
| No puedo subir ficheros al FTP | Entrar antes en la carpeta `files` |

Al avisar al administrador, indicar qué se estaba haciendo, el mensaje de error y la IP del ordenador.
