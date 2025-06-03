## Comandos

### Paso 1: Configurar red y hostname

Editar netplan para fijar IP estática:

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```
Ejemplo de configuración (ajusta el nombre de la interfaz si no es enp0s8):

```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
        - 192.168.20.1/24
      dhcp4: no
```

Aplicar cambios y verificar IP:
```bash
sudo netplan apply
ip a  # Aquí se verifica si la IP fue colocada de buena manera
```

Asignar nombre de host:
```bash
sudo hostnamectl set-hostname ub0 #Aquí se puede poner el nombre que se desee 
```

Editar /etc/hosts para resolver los nombres de las máquinas:
```bash
sudo nano /etc/hosts
```

Agregar las siguientes líneas:
```bash
127.0.0.1       localhost
192.168.20.1    ub0
192.168.20.2    ub1
192.168.20.3    ub2
192.168.20.4    ub3 #Para este ejercicio, estas fueron las configuraciones asignadas
```

### Paso 2: Instalar dependencias y configurar NFS

Actualizar paquetes e instalar NFS y OpenMPI:
```bash
sudo apt update
sudo apt install -y nfs-kernel-server openssh-server openmpi-bin openmpi-common libopenmpi-dev
```

Crear y preparar carpeta compartida:
```bash
sudo mkdir -p /mirror
sudo chown nobody:nogroup /mirror
```

Configurar exportaciones NFS:
```bash
sudo nano /etc/exports
```
Agregar:
```bash
/mirror   192.168.20.0/24(rw,sync,no_subtree_check)
```

Aplicar configuración y reiniciar servicio:
```bash
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

Verificar exportación:
```bash
sudo exportfs -v
```

### Paso 3: Crear usuario mpiu con home en /mirror/mpiu

```bash
sudo mkdir -p /mirror/mpiu
sudo useradd -m -u 1001 -d /mirror/mpiu -s /bin/bash mpiu
sudo chown -R mpiu:mpiu /mirror/mpiu
```

Asignar contraseña:
```bash
sudo passwd mpiu
```
### Paso 4: Habilitar SSH sin contraseña

Cambiar a usuario mpiu:
```bash
sudo su - mpiu
```

Generar claves SSH:
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
[ -f ~/.ssh/id_rsa ] || ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa
```

Copiar la clave pública a esclavos:
```bash
ssh-copy-id mpiu@ub1
ssh-copy-id mpiu@ub2
ssh-copy-id mpiu@ub3
```

Verificar permisos:
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Probar acceso sin contraseña:
```bash
ssh ub1 hostname
ssh ub2 hostname
ssh ub3 hostname
```

### Paso 5: Configurar archivo machinefile

Editar el archivo:
```bash
sudo nano /mirror/machinefile
```

Contenido sugerido:
```bash
ub0 slots=6
ub1 slots=6
ub2 slots=6
ub3 slots=6
```

Asignar permisos:
```bash
sudo chown mpiu:mpiu /mirror/machinefile
chmod 644 /mirror/machinefile
```

### Configuración de Esclavo (ejemplo: ub2)

### Paso 1: Comfigurar red y hostname

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

Contenido:
```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
        - 192.168.20.3/24
      dhcp4: no
```

Actualizamos los cambios y vemos la IP
```bash
sudo netplan apply
ip a
```

Asignar hostname:
```bash
sudo hostnamectl set-hostname ub2
```

Editar /etc/hosts:
```bash
sudo nano /etc/hosts
```

Agregar:
```bash
192.168.20.1  ub0
192.168.20.2  ub1
192.168.20.3  ub2
192.168.20.4  ub3
```

### Paso 2: Instalar dependencias

```bash
sudo apt update
sudo apt install -y nfs-common openssh-server openmpi-bin openmpi-common libopenmpi-dev
```

### Paso 3: Montar carpeta NFS

```bash
sudo mkdir -p /mirror
sudo nano /etc/fstab
```

Agregar:
```bash
192.168.20.1:/mirror /mirror nfs defaults 0 0
```

Montar:
```bash
sudo mount -a
ls /mirror
```

### Paso 4: Crear usuario mpiu

```bash
sudo useradd -m -u 1001 -d /mirror/mpiu -s /bin/bash mpiu
sudo chown -R mpiu:mpiu /mirror/mpiu
sudo usermod -aG sudo mpiu  # Opcional
```

### Paso 5: Habilitar SSH sin contraseña

```bash
su - mpiu
ssh-keygen -t rsa
```

Desde ub0 (como mpiu):

```bash
ssh-copy-id mpiu@ub2
ssh-copy-id mpiu@ub3
```

Verificar permisos:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Probar conexión:

```bash
ssh ub0 hostname
```

### Paso 6: Verificar archivo machinefile

Asegúrate de que /mirror/machinefile contenga:
```bash
ub0 slots=6
ub1 slots=6
ub2 slots=6
ub3 slots=6
```
