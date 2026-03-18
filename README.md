# Configuración de servidor ubuntu

# Restringir privilegios:
Lista de comandos permitidos aplicando en el archivo /etc/sudoers, esta lista se edita con el comando 'sudo visudo'

//lista

# Control de instalación de paquetes.
Denegar la instalación de cualquier paquete de entorno gráfico. (XFCE, KDE, etc)

Crear archivo de preferencias de instalación

- sudo nano /etc/apt/preferences.d/no-gui

Agregar paquetes restringidos, ej:

- Package: ubuntu-desktop*  
Pin: release *  
Pin-Priority: -1


# Restricción sobre el sistema de archivos.
Limitar al usuario a solamente su propio directorio home, con solo permisos de lectura fuera de esta a travez de los comandos 'chmod' y 'chown'

Restricción a home

- chmod 750 /home/usuario_restringido  
chown usuario_restringido:usuario_restringido /home/usuario_restringido

Restringir folders 

- chmod 750 /root  
chmod 750 /etc

# Limite de recursos del usuario.
Se limitó el espacio que puede utilizar del disco duro el usuario en cuestión, por medio de un quota.

Se instala el paquete quota

- sudo apt install quota

Preparamos el disco para poder habilitar quotas

- sudo nano /etc/fstab

Agregamos grpquota

- UUID=xxxx-xxxx  /home  ext4  defaults,usrquota,grpquota  0  2

Guardamos y remontamos el disco

- sudo mount -o remount /home

Generamos los archivos de quotas

- sudo quotacheck -cum /  
sudo quotaon /

Abrimos el archivo de edicion de quotas

- sudo edquota -u exampleuser

Definimos los limites de disco (soft = warning, hard = bloqueo), cada bloque representa 1KB, asi que para limitar a 1.2GB sería así

  - Filesystem   blocks     soft      hard   inodes   soft   hard  
  /dev/sda1     2048     1000000    1200000       10      0      0


Creditos:

Chandrashekhar, and HostMyCode. “Disk Quotas on Ubuntu to Manage User Storage - HostMyCode.” HostMyCode, 2025, www.hostmycode.in/tutorials/disk-quotas-on-ubuntu-to-manage-user-storage.

Dalton, Quincy. “Baeldung.” Baeldung on Linux, 8 Oct. 2024, www.baeldung.com/linux/visudo-command-tutorial. Accessed 18 Mar. 2026.

Khera, Gunjit. “How to Disable, Lock, or Blacklist Package Updates with APT.” How to Disable Package Updates in Ubuntu, Debian and Mint, 14 Oct. 2024, www.tecmint.com/disable-lock-blacklist-package-updates-ubuntu-debian-apt/. Accessed 18 Mar. 2026.