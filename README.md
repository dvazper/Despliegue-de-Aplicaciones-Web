# Despliegue de Servidor en Máquina Virtual Ubuntu

Proyecto de despliegue de un servidor web en una máquina virtual Ubuntu, configurando dominios locales y múltiples sitios web mediante Apache.

## Requisitos previos

- Máquina virtual con Ubuntu
- Usuario con permisos sudo
- Conexión a Internet

## Preparación inicial del sistema

Se actualiza el sistema y se instalan las utilidades básicas necesarias para el despliegue.

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install curl wget unzip git
```
Configuración de dominios locales

Se edita el archivo /etc/hosts para definir los dominios locales que apuntarán a localhost.

sudo nano /etc/hosts


Se añaden las siguientes líneas al final del archivo:
```
127.0.0.1 centro.intranet
127.0.0.1 departamentos.centro.intranet
127.0.0.1 servidor2.centro.intranet
```

Comprobación de la configuración

Se comprueba que los dominios se resuelven correctamente.
```
ping -c 1 centro.intranet
ping -c 1 departamentos.centro.intranet
ping -c 1 servidor2.centro.intranet
```

Instalación del servidor Apache

Se instala el servidor web Apache junto con utilidades adicionales.

sudo apt -y install apache2 apache2-utils


Creación de los directorios web

Se crean las carpetas donde se alojarán los distintos sitios web.
```
sudo mkdir -p /var/www/centro.intranet
sudo mkdir -p /var/www/departamentos.centro.intranet
```

Asignación de permisos

Se asigna la propiedad de los directorios al usuario de Apache y se configuran los permisos adecuados.
```
sudo chown -R www-data:www-data /var/www/centro.intranet /var/www/departamentos.centro.intranet
sudo chmod -R 755 /var/www
```
