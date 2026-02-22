# Mapa del Sistema de Archivos Linux

## Directorios de Nivel Superior

### / (Root)
- **Propósito:** Directorio raíz del sistema
- **Contenido:** Todos los demás directorios cuelgan de aquí
- **Permisos:** Solo root puede escribir directamente
- **Comando útil:** `cd / && ls -la`
- **Mi experiencia:** para ir a la raiz use el comando `cd /`
y para ver los archivos `ls -F`.Encontre los siguientes carpetas: 
bin@                lib@                proc/                sys/
bin.usr-is-merged/  lib64@              root/                tmp/
boot/               lib.usr-is-merged/  run/                 usr/
cdrom/              lost+found/         sbin@                var/
dev/                media/              sbin.usr-is-merged/
etc/                mnt/                srv/
home/               opt/                swapfile
### /home
- **Propósito:** Directorios personales de usuarios
- **Estructura:** `/home/usuario1/`, `/home/usuario2/` en mi caso `/home/oem`
- **Permisos:** Cada usuario solo accede a su directorio
- **Ejemplo:** use `ls -la` para ver las scarpetas que contenia:
total 160
drwxr-x--- 20 oem  oem   4096 feb 22 14:31 .
drwxr-xr-x  3 root root  4096 feb 13 22:50 ..
-rw-------  1 oem  oem    117 feb 22 02:49 .bash_history
-rw-r--r--  1 oem  oem    220 feb 13 22:50 .bash_logout
-rw-r--r--  1 oem  oem   3771 feb 13 22:50 .bashrc
drwx------ 20 oem  oem   4096 feb 22 13:49 .cache
drwxr-xr-x 19 oem  oem   4096 feb 22 13:49 .config
drwxr-xr-x  3 oem  oem   4096 feb 22 13:53 Descargas
drwxr-xr-x  2 oem  oem   4096 feb 22 01:40 Desktop
drwxr-xr-x  2 oem  oem   4096 feb 13 22:55 Documentos
-rw-rw-r--  1 oem  oem    108 feb 22 14:10 .gitconfig
-rw-r--r--  1 oem  oem    245 feb 22 13:36 .gtkrc-2.0
-rw-r--r--  1 oem  oem    516 feb 13 22:50 .gtkrc-xfce
drwx------  2 oem  oem   4096 feb 13 22:52 .gvfs
-rw-rw-r--  1 root root     0 feb 13 22:51 .hwdb
drwxrwxr-x  2 oem  oem   4096 feb 22 13:36 .icons
drwxr-xr-x  2 oem  oem   4096 feb 22 02:35 Imágenes
-rw-------  1 oem  oem     20 feb 22 14:13 .lesshst
drwxrwxr-x  4 oem  oem   4096 feb 22 14:33 linux-lab
drwxrwxrwx  3 oem  oem   4096 feb 13 23:05 .linuxmint
drwxr-xr-x  4 oem  oem   4096 feb 13 22:55 .local
drwx------  4 oem  oem   4096 feb 13 22:58 .mozilla
drwxr-xr-x  2 oem  oem   4096 feb 13 22:55 Música
drwx------  3 oem  oem   4096 feb 22 01:41 .pki
drwxr-xr-x  2 oem  oem   4096 feb 13 22:55 Plantillas
-rw-r--r--  1 oem  oem    807 feb 13 22:50 .profile
drwxr-xr-x  2 oem  oem   4096 feb 13 22:55 Público
-rw-r--r--  1 oem  oem      0 feb 22 01:27 .sudo_as_admin_successful
drwxrwxr-x  2 oem  oem   4096 feb 22 13:36 .themes
drwxr-xr-x  2 oem  oem   4096 feb 13 22:55 Vídeos
-rw-------  1 oem  oem     53 feb 22 13:36 .Xauthority
-rw-------  1 oem  oem  17427 feb 22 14:39 .xsession-errors
-rw-------  1 oem  oem  22374 feb 22 02:49 .xsession-errors.old

### /etc
- **Propósito:** Archivos de configuración del sistemaContiene los archivos de configuración estáticos de todo el sistema. Son archivos de texto plano que definen cómo se comportan
los programas y el propio sistema operativo.
- **Archivos importantes:**
  - `/etc/passwd` - Información de usuarios
  - `/etc/group` - Información de grupos
  - `/etc/hosts` - Resolución de nombres local
  - `/etc/ssh/sshd_config` - Configuración SSH
- **Nota:** Requiere `sudo` para modificar

### /var
- **Propósito:** Contiene archivos que cambian constantemente
 de tamaño durante el funcionamiento normal del sistema.
- **Subdirectorios:**
  - `/var/log/` - Logs del sistema
  - `/var/www/` - Sitios web
  - `/var/cache/` - Cache de aplicaciones
  - `/var/spool/` - Colas de impresión
  - `/var/lib/` - Estado persistente de aplicaiones (ej. base de datos)
- **Característica:** Crece con el tiempo

### /bin
- **Propósito:** Binarios esenciales del sistemaComandos fundamentales
necesarios para que el sistema arranque o se repare en "modo rescate".
- **Contenido:** `ls`, `cp`, `mv`, `cat`, `bash`
- **Disponible:** Para todos los usuarios
- **Diferencias:** `/bin`.Comandos par todos los usuarios(`ls`, `cp`, `grep`)
mientras que `/sbin`.Comandos para el adminitrador como: `fdisk`, `reboot`, iptables`.
- **Nota:** En sistemas modernos, symlink a `/usr/bin`

### /usr
- **Propósito:** Es la parte más grande del sistema; contiene los programas
 instalados por el usuario y sus librerías.
- **Estructura:**
  - `/usr/bin/` - Binarios de usuario
  - `/usr/lib/` - Librerías compartidas
  - `/usr/local/` - Software instalado localmente
  - `/usr/share/` - Datos compartidos

### /opt
- **Propósito:** Software "propietario" o de terceros que se instala como un
 paquete completo en su propia carpeta
- **Ejemplo:** `/opt/google/chrome`
- **Diferencias:** Aiferencia de `/usr`, donde los archivos de un programa se
reparten en varias carpetas, en `/opt/google/chrome` está todo lo de Chrome
en un solo sitio.
- **Uso:** Software que no sigue el estándar FHS
### /tmp
- **Propósito:** Espacio de "borrador" para el sistema y las aplicaciones.
- **Características:** Se limpia en cada reinicio
- **Permisos:** Cualquier usuario puede escribir 

### /boot
- **Propósito:** Todo lo necesario para que la computadora encienda antes
de que el sistema operativo tome el control.
- **Contenido:** Kernel de Linux (vmlinuz), GRUB
- **Importante:** NO modificar sin conocimiento (Si borras algo aquí o te
quedas sin espacio, la PC no volverá a encender)

### /dev
- **Propósito:** Archivos de dispositivos
- **Concepto:** "Todo es un archivo" en Linux (el hardware se maneja como
si fuera un archivo de texto. )
- **Ejemplos:**
  - `/dev/sda` - Primer disco duro
  - `/dev/sdX` -Discos fisicos (SATA/USB)
  - `/dev/nuvmeX` -Discos de estado solido modernos
  - `/dev/null` - "Agujero negro" (descarta todo)
  - `/dev/random` - Generador aleatorio

### /proc
- **Propósito:** Sistema de archivos virtual
- **Contenido:** Información de procesos y kernel
- **Ejemplos:**
  - `/proc/cpuinfo` - Info del CPU
  - `/proc/meminfo` - Info de memoria
  - `/proc/1234/` - Info del proceso 1234

### /sys
- **Propósito:** Interfaz moderna al kernel
- **Contenido:** Información de hardware y drivers
 
