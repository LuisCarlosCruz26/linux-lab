
# Ejemplos Prácticos de Comandos Linux


## Navegación Básica

```bash
# ¿Dónde estoy?
pwd

# Listar archivos con detalles
ls -la

# Ir a directorios
cd /var/log
cd ~
cd -


## Exploracin del sistema 

# Ver estructura con tree 
sudo apt install tree -y
tree -L 2 /

# Tamaño de directorios
du -sh /home
du -h --max-depth=1 /var

# Espacio en disco
df -h

# Información del sistema
uname -a
cat /etc/os-release
lscpu | head -5
free -h


## Trabajo con archivos

# Crear archivo temporal
echo "Hola Linux" > ~/prueba.txt

# Ver tipo de archivo
file ~/prueba.txt

# Copiar y mover
cp ~/prueba.txt ~/prueba_backup.txt
mkdir ~/test
mv ~/prueba.txt ~/test/

# Buscar archivos
find ~ -name "*.txt" 2>/dev/null
find /etc -name "*.conf" | head -5 


## Explorar directorios especiales 

# Ver dispositivos
ls -la /dev | head -10

# Información de CPU
cat /proc/cpuinfo | grep "model name"

# Logs del sistema
tail -5 /var/log/syslog

# Archivos de configuración
ls /etc/*.conf | head -5
