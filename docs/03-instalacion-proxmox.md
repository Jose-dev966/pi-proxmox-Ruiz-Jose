# 03-instalacion-proxmox

## Objetivo

El objetivo es instalar Proxmox VE en una máquina virtual de VirtualBox para disponer de un entorno de virtualización.

La instalación se realiza en un entorno virtual de pruebas. De esta forma, se puede practicar la administración de sistemas y la configuración de redes virtuales sin modificar el sistema operativo principal del ordenador.

## Procedimiento

**Preparación del entorno:** se comprueba que VirtualBox está instalado y que el equipo dispone de recursos suficientes para ejecutar la máquina virtual.

**Descarga de la ISO:** se obtiene la imagen de instalación de Proxmox VE desde su página web oficial.

**Creación de la máquina virtual:** se crea una nueva máquina virtual en VirtualBox y se asignan los recursos necesarios, como memoria RAM, procesadores y almacenamiento virtual.

**Configuración de la ISO:** se monta la imagen ISO de Proxmox VE en la unidad óptica virtual para iniciar el instalador.

**Inicio de la instalación:** se arranca la máquina virtual y se selecciona la opción de instalación de Proxmox VE.

**Configuración inicial:** se siguen los pasos del instalador, aceptando las condiciones correspondientes y configurando el almacenamiento, la ubicación, la contraseña de administración y los datos de red solicitados.

**Finalización:** se completa la instalación y se reinicia la máquina virtual, retirando la ISO si fuera necesario para evitar que vuelva a iniciarse el instalador.

**Comprobación:** se verifica que Proxmox VE arranca correctamente y que es posible acceder a su interfaz de administración web.

## Comandos usados

```bash
# Mostrar información del sistema
hostnamectl

# Mostrar las interfaces de red y sus direcciones IP
ip -br addr

# Consultar la versión de Proxmox
pveversion

# Comprobar el espacio disponible en los discos
df -h
```

## Evidencias

### Evidencia 0 - Configuración VirtualBox

![configuracion](../evidencias/capturas-o-salidas/03-0.1-configuracion.png)

![configuracion2](../evidencias/capturas-o-salidas/03-0.2-configuracion.png)

![configuracion3](../evidencias/capturas-o-salidas/03-0.3-configuracion.png)

### Evidencia 1 - VirtualBox

![Virtualbox](../evidencias/capturas-o-salidas/03-01-vm-version.png)

![red1](../evidencias/capturas-o-salidas/03-01.2-red.png)

![red2](../evidencias/capturas-o-salidas/03-01.3-red.png)

![pantalla](../evidencias/capturas-o-salidas/03-01.4-pantalla.png)

![almacenamiento](../evidencias/capturas-o-salidas/03-01.5-almacenamiento.png)

![procesador](../evidencias/capturas-o-salidas/03-01.6-procesador.png)

### Evidencia 2 - Instalador

![instalador](../evidencias/capturas-o-salidas/03-02-instalador.png)

### Evidencia 3 - Configuración

![configuracion 1](../evidencias/capturas-o-salidas/03-03-configuración.png)

![configuracion2](../evidencias/capturas-o-salidas/03-03.2-configuracion.png)

![configuracion3](../evidencias/capturas-o-salidas/03-03.3-configuracion.png)

![configuracion4](../evidencias/capturas-o-salidas/03-03.4-configuracion.png)

### Evidencia 4 - Primer arranque

![primer arranque](../evidencias/capturas-o-salidas/03-04-primer-arranque.png)

### Evidencia 5 - Interfaz web

![interfazweb1](../evidencias/capturas-o-salidas/03-05-interfaz-web.png)

![interfazweb2](../evidencias/capturas-o-salidas/03-05.2-interfaz-web.png)

### Comandos

![comandos1](../evidencias/capturas-o-salidas/03-comandos.png)

![comandos2](../evidencias/capturas-o-salidas/03.2-comandos.png)

![comandos3](../evidencias/capturas-o-salidas/03.3-comandos.png)

![comandos4](../evidencias/capturas-o-salidas/03.4-comandos.png)

## Incidencias

La principal incidencia encontrada fue que la pantalla de la máquina virtual aparecía en negro al iniciar el instalador de Proxmox.

El problema se solucionó revisando la configuración de VirtualBox y seleccionando correctamente el tipo de sistema operativo Linux.

Después de realizar este cambio, el instalador pudo iniciarse correctamente y se completó la instalación.

## Conclusión

Esta fase constituye la base para continuar con la configuración de la red, la revisión del nodo y la posterior creación de máquinas virtuales que formarán parte del proyecto.

La instalación se ha completado correctamente y Proxmox VE funciona, permitiendo acceder a su interfaz de administración web.

---

# 04-Configuración-base-del-nodo

## 1. Revisión de almacenamientos

Se ha revisado el apartado **Datacenter → Storage** y se han utilizado los comandos `pvesm status` y `df -h` para comprobar los almacenamientos y el espacio disponible.

El nodo dispone de dos almacenamientos principales:

**local:** almacenamiento de tipo directorio (dir), con aproximadamente 25,2 GiB de capacidad total y 17 GiB disponibles. Se utiliza para guardar archivos como imágenes ISO, plantillas y copias de seguridad, según los contenidos habilitados.

**local-lvm:** almacenamiento de tipo LVM-Thin (lvmthin), destinado principalmente a los discos de las máquinas virtuales y contenedores. Dispone de aproximadamente 19,8 GiB de capacidad disponible.

Ambos almacenamientos aparecen habilitados en Datacenter → Storage.

El almacenamiento LVM-Thin se encuentra dentro del grupo de volúmenes `pve` y utiliza el volumen de datos `data`.

También se ha comprobado el espacio de la partición principal mediante `df -h`, así como el estado de los almacenamientos mediante `pvesm status`.

![almacenamiento](../evidencias/capturas-o-salidas/04-01-almacenamiento.png)

Por último, se han ejecutado `free -h` y `lsblk` para revisar la memoria RAM y la distribución de los discos.

El nodo dispone de aproximadamente 6,3 GiB de RAM y, en el momento de la comprobación, tenía unos 4,9 GiB disponibles.

![memoria](../evidencias/capturas-o-salidas/04-03-memoria-ram.png)

En conclusión, el nodo dispone de almacenamiento y memoria disponibles para continuar con la configuración del laboratorio, aunque será necesario controlar los recursos al crear las máquinas virtuales.

## 2. Revisión de interfaces de red

Se han comprobado las interfaces de red del nodo Proxmox mediante los comandos `ip -br addr` e `ip route`.

La interfaz principal de gestión es `vmbr0`, que tiene configurada la dirección IP **10.112.7.120/26**.

La puerta de enlace predeterminada es **10.112.7.65**.

También se ha configurado una segunda interfaz, `vmbr1`, con la dirección IP **192.168.56.10/24**, destinada a la comunicación interna del laboratorio.

Las interfaces físicas virtuales `nic0` y `nic1` aparecen activas (UP), y están asociadas respectivamente a los puentes `vmbr0` y `vmbr1`.

La configuración permite disponer de una interfaz para la gestión del nodo y otra para la futura red interna de las máquinas virtuales.

Además, se ha comprobado desde el ordenador anfitrión que existe conectividad con Proxmox mediante `ping` y que es posible acceder a su interfaz web utilizando HTTPS a través del puerto 8006.

![configuracion-red](../evidencias/capturas-o-salidas/04-05-configuracion-red.png)

## 3. Usuarios y permisos

Se ha revisado el apartado **Datacenter → Permissions → Users** de la interfaz web de Proxmox para comprobar los usuarios existentes.

Inicialmente, únicamente aparecía el usuario `root@pam`, habilitado y sin fecha de caducidad. Esta cuenta mantiene los privilegios administrativos para gestionar el nodo Proxmox.

### 3.1. Creación de un usuario de lectura

Se ha creado un usuario adicional para consultar los recursos del entorno sin disponer de permisos de administración.

- **Usuario:** `alumno-lectura@pve`
- **Realm:** `pve`
- **Comentario:** Usuario de lectura.
- **Estado:** habilitado.

También se ha configurado su contraseña desde la interfaz web de Proxmox.

![](../evidencias/capturas-o-salidas/04-21.png)
![](../evidencias/capturas-o-salidas/04-22.png)
![](../evidencias/capturas-o-salidas/04-24.png)

### 3.2. Creación del rol personalizado

Se ha creado el rol `AulaLectura`, destinado a proporcionar permisos de consulta.

Se han asignado los siguientes privilegios:

- `Datastore.Audit`
- `Mapping.Audit`
- `Pool.Audit`
- `SDN.Audit`
- `Sys.Audit`
- `VM.Audit`
- `VM.GuestAgent.Audit`

Estos privilegios permiten consultar información sobre el almacenamiento, las máquinas virtuales, el sistema y otros recursos del entorno, sin conceder permisos de modificación.

![](../evidencias/capturas-o-salidas/04-19.png)
![](../evidencias/capturas-o-salidas/04-20.png)

### 3.3. Asignación de permisos ACL

Se ha asignado el rol `AulaLectura` al usuario `alumno-lectura@pve` mediante una ACL en la ruta `/` del Datacenter.

La configuración permite que los permisos se propaguen a los recursos inferiores.

Posteriormente, se ha comprobado el acceso iniciando sesión con el nuevo usuario desde la interfaz web de Proxmox, verificando que puede consultar los recursos.
![](../evidencias/capturas-o-salidas/04-23.png)

### 3.4. Configuración del Firewall

Se ha revisado el estado inicial del cortafuegos mediante el comando `pve-firewall status`.

Inicialmente, el servicio aparecía como `disabled/running`, por lo que estaba en ejecución, pero deshabilitado.

Antes de activarlo, se comprobaron los servicios de administración:

- **Puerto TCP 8006:** interfaz web de Proxmox.
- **Puerto TCP 22:** servicio SSH.

También se revisó la detección automática de la red local. Proxmox identificó la red `10.112.7.64/26`, correspondiente a la interfaz `vmbr0`.

A continuación, se habilitó el Firewall en los dos niveles:

- **Datacenter → Firewall → Options**
- **Node pve-ruiz → Firewall → Options**

Tras la activación, el estado del servicio pasó a ser `enabled/running`.

Finalmente, se comprobó que seguía siendo posible acceder a la interfaz web mediante `https://10.112.7.120:8006`, confirmando que el acceso de administración continuaba funcionando.

![](../evidencias/capturas-o-salidas/04-25.png)
![](../evidencias/capturas-o-salidas/04-26.png)
![](../evidencias/capturas-o-salidas/04-27.png)

## 4. Comprobación de discos

Se ha utilizado el comando `lsblk` para identificar los discos disponibles y su distribución en el sistema.

Esta comprobación permite conocer los dispositivos de almacenamiento y las particiones utilizadas por Proxmox.

El nodo dispone de un disco virtual de aproximadamente 62 GB, utilizado para instalar el sistema y configurar sus almacenamientos.

![discos](../evidencias/capturas-o-salidas/04-04-discos.png)

## 5. Reparto de recursos

Se ha revisado el hardware virtual asignado al nodo Proxmox mediante los comandos `lscpu`, `free -h` y `lsblk`.

El nodo dispone de:

- 3 CPU virtuales.
- Aproximadamente 6,3 GiB de memoria RAM.
- Un disco virtual de 62 GB.

Para el laboratorio se plantea realizar un reparto de recursos entre las máquinas virtuales `srv-aso` y `cli-linux`, dejando siempre recursos disponibles para que el nodo Proxmox pueda funcionar correctamente.

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | 3 | 6,3 GiB | 62 GB | Administración y funcionamiento del nodo. |
| srv-aso | Por asignar | Por asignar | Por asignar | Alojar los servicios del laboratorio. |
| cli-linux | Por asignar | Por asignar | Por asignar | Realizar pruebas y conectarse a los servicios. |
| Plantillas, ISO, copias y margen | - | - | Espacio restante | Guardar archivos y disponer de espacio adicional. |

La asignación definitiva de recursos a las máquinas virtuales queda pendiente de comprobar la capacidad disponible y las necesidades de los servicios que se instalarán.

## 6. Incidencias y conclusiones

Durante la configuración inicial se detectaron aspectos de la red que necesitaban revisión, especialmente la segunda interfaz de red del nodo.

Tras realizar los cambios correspondientes, se ha comprobado que los puentes `vmbr0` y `vmbr1` están configurados y que las interfaces `nic0` y `nic1` aparecen activas.

También se ha comprobado que los almacenamientos están habilitados, que la interfaz de gestión funciona correctamente y que el usuario administrador dispone de acceso al sistema.

Se ha verificado la conectividad entre el ordenador anfitrión y Proxmox, así como el acceso a la interfaz web.

El nodo se encuentra preparado para continuar con las siguientes fases del proyecto, que incluirán la creación y configuración de las máquinas virtuales y la instalación de sus sistemas operativos.

[Volver al índice](../README.md)
