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


