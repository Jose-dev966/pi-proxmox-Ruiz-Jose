# 02-diagrama-red

## Objetivo

Diseñar la red antes de instalar los servicios identificando el nodo Proxmox, el Servidor ASO y el cliente Linux.

## Procedimiento

Se ha comprobado la configuración de red del ordenador anfitrión y del nodo Proxmox, verificando las direcciones IP, las interfaces y las rutas de red.

| Elemento | Nombre | IP | Función | Recursos |
|---|---|---|---|---|
| Interfaz de red del host | eth0 | 10.112.7.80/26 | Conecta el ordenador anfitrión a la red del centro. | Adaptador de red del ordenador anfitrión. |
| Gateway del host | Gateway del host | 10.112.7.65 | Puerta de enlace para salir de la red local. | Red del centro. |
| DNS del host | DNS del host | 10.239.3.7, 10.239.3.8 | Servidores DNS configurados para resolver nombres de dominio. | Configuración de red del centro. |
| Interfaz de Docker | docker0 | 10.10.0.1/16 | Red virtual utilizada por Docker. Actualmente aparece como DOWN. | Interfaz virtual de Docker. |
| Interfaz local | lo | 127.0.0.1/8 | Comunicación interna del propio ordenador. | Interfaz de loopback del sistema; no necesita tarjeta de red física. |
| Interfaz solo-anfitrión del host | vboxnet0 | 192.168.56.1/24 | Permite la comunicación entre el ordenador anfitrión y las máquinas virtuales. | Adaptador de red virtual de VirtualBox. |
| Proxmox vmbr0 | vmbr0 | 10.112.7.120/26 | Interfaz principal del nodo Proxmox, conectada a la red de gestión. | Bridge de Proxmox asociado a nic0. |
| Gateway de Proxmox | Gateway de vmbr0 | 10.112.7.65 | Puerta de enlace utilizada por Proxmox para acceder a otras redes. | Configuración de red del nodo. |
| Proxmox vmbr1 | vmbr1 | 192.168.56.10/24 | Interfaz adicional destinada a la comunicación con la red interna del laboratorio. | Bridge de Proxmox asociado a nic1. |
| Servidor ASO | srv-aso | 192.168.56.20/24 (prevista) | Servidor Linux para realizar las prácticas. | CPU, RAM, disco virtual y tarjeta de red virtual. Pendiente de crear. |
| Cliente Linux | cli-linux | 192.168.56.30/24 (prevista) | Cliente Linux para probar los servicios del servidor. | CPU, RAM, disco virtual y tarjeta de red virtual. Pendiente de crear. |

### Gateway y DNS

- **Gateway de gestión:** Proxmox utiliza la dirección 10.112.7.65 como puerta de enlace a través de vmbr0.
- **Gateway del laboratorio:** las máquinas virtuales que se comuniquen únicamente dentro de una red aislada no necesitan gateway para comunicarse entre ellas. Para acceder a Internet necesitarán una salida configurada.
- **DNS:** el ordenador anfitrión tiene configurados los servidores DNS 10.239.3.7 y 10.239.3.8. La configuración DNS de Proxmox y de las futuras máquinas virtuales deberá comprobarse por separado.
- **VLAN:** no es necesaria para este laboratorio, ya que se puede utilizar una red virtual separada sin necesidad de configurar VLAN.

### Puertos necesarios

| Puerto | Protocolo | Uso | Medida de seguridad |
|---|---|---|---|
| 8006 | TCP | Interfaz web de Proxmox mediante HTTPS. | Permitir únicamente el acceso a equipos autorizados. |
| 22 | TCP | SSH para administrar Proxmox mediante terminal. | Restringir el acceso si no se necesita. |
| 80/443 | TCP | Servicios web del servidor, si los exige la práctica. | Permitir únicamente las conexiones necesarias. |

## Comandos usados

```bash
# Mostrar las interfaces de red y sus direcciones IP
ip -br addr

# Mostrar la tabla de rutas
ip route

# Comprobar la conectividad con Proxmox
ping -c 4 10.112.7.120

# Consultar los vecinos de red
ip neigh show
```

## Evidencias

- Captura de la configuración de red del ordenador anfitrión.
- Captura de la configuración de red del nodo Proxmox.
- Captura de la comprobación de conectividad mediante ping.
- Captura del acceso al panel web de Proxmox.

## Incidencias

Durante la configuración se revisaron las conexiones de red del anfitrión y del nodo Proxmox.

Inicialmente se habían contemplado direcciones de una configuración NAT de VirtualBox, pero la configuración actual de `vmbr0` utiliza la dirección 10.112.7.120/26 y el gateway 10.112.7.65.

También se ha configurado `vmbr1` con la dirección 192.168.56.10/24 para disponer de una segunda red destinada a la comunicación interna del laboratorio.

Se comprobó que existe conectividad entre el ordenador anfitrión y Proxmox y que el panel web es accesible. Queda pendiente verificar que el modo de conexión de los adaptadores de VirtualBox coincide con el diseño previsto y configurar las tarjetas de red de las futuras máquinas virtuales.

## Conclusión

La red se ha diseñado y comprobado antes de instalar los servicios para identificar las conexiones necesarias y reducir el acceso innecesario al laboratorio.

El nodo Proxmox dispone de dos interfaces de red configuradas: `vmbr0`, destinada a la gestión y conectividad con la red del centro, y `vmbr1`, destinada a la comunicación interna del laboratorio.

Se ha comprobado la conectividad entre el ordenador anfitrión y Proxmox, así como el acceso a su interfaz web. La creación y configuración de las máquinas virtuales `srv-aso` y `cli-linux` se realizará en fases posteriores.

[Volver al índice](../README.md)
