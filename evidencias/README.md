# Evidencias del proyecto

3)

### Evidencia 0-configuracion-virtualbox
![configuracion](capturas-o-salidas/03-0.1-configuracion.png)
![configuracion2](capturas-o-salidas/03-0.2-configuracion.png)
![configuracion3](capturas-o-salidas/03-0.3-configuracion.png)

### Evidencia 1-virtualbox
![Virtualbox](capturas-o-salidas/03-01-vm-version.png)
![red1](capturas-o-salidas/03-01.2-red.png)
![red2](capturas-o-salidas/03-01.3-red.png)
![pantalla](capturas-o-salidas/03-01.4-pantalla.png)
![almacenamiento](capturas-o-salidas/03-01.5-almacenamiento.png)
![procesador](capturas-o-salidas/03-01.6-procesador.png)

### Evidencia 2-instalador
![instalador](capturas-o-salidas/03-02-instalador.png)

### Evidencia 3-configuracion
![configuracion 1](capturas-o-salidas/03-03-configuración.png)
![configuracion2](capturas-o-salidas/03-03.2-configuracion.png)
![configuracion3](capturas-o-salidas/03-03.3-configuracion.png)
![configuracion4](capturas-o-salidas/03-03.4-configuracion.png)

### Evidencia 4-primer arranque
![primer arranque](capturas-o-salidas/03-04-primer-arranque.png)

### Evidencia 5-interfaz web
![interfazweb1](capturas-o-salidas/03-05-interfaz-web.png)
![interfazweb2](capturas-o-salidas/03-05.2-interfaz-web.png)

### Comandos
![comandos1](capturas-o-salidas/03-comandos.png)
![comandos2](capturas-o-salidas/03.2-comandos.png)
![comandos3](capturas-o-salidas/03.3-comandos.png)
![comandos4](capturas-o-salidas/03.4-comandos.png)

4)


### Evidencia 1-nodo
![almacenamiento](capturas-o-salidas/04-01-almacenamiento.png)
![usuarios](capturas-o-salidas/04-02-usuarios.png)
![memoria](capturas-o-salidas/04-03-memoria-ram.png)
![discos](capturas-o-salidas/04-04-discos.png)
![configuracion-red](capturas-o-salidas/04-05-configuracion-red.png)

### Evidencias varias
![almacenamientoweb](capturas-o-salidas/04-0.1.png)
![adaptador1](capturas-o-salidas/04-06-adaptador1.png)

Aqui se ve el primer adaptador de proxmox que es adaptador puente

![adaptador2](capturas-o-salidas/04-07-adaptador2.png)

Y el segundo es solo anfitrión

![DNS](capturas-o-salidas/04-08-DNS.png)

Se ha configurado la resolución DNS del nodo Proxmox utilizando los servidores DNS proporcionados por la red del centro:

- **DNS primario:** 10.239.3.7.
- **DNS secundario:** 10.239.3.8.

Se han establecido estos servidores para permitir que Proxmox pueda resolver nombres de dominio y acceder a los servicios de red utilizando direcciones legibles en lugar de direcciones IP.

Se configura un servidor DNS secundario como alternativa en caso de que el principal no esté disponible.

![enterprise](capturas-o-salidas/04-09-enterprise)

En esta captura he quitado los sources enterprise por que requieren de una suscripción para ser usados.

![enterprise2](capturas-o-salidas/04-09-enterprise2)

Por lo que he añadido un source con el modo no-suscription para que funciona aun sin pagar.

![](capturas-o-salidas/04-10-.png)

Se ha activado la segunda interfaz de red del nodo Proxmox (`nic1`) mediante el comando `ip link set nic1 up`.

Posteriormente, se ha comprobado su estado con `ip -br link` y `ethtool nic1`, verificando que el enlace está activo (`Link detected: yes`), con una velocidad de 100 Mbps y comunicación Full-Duplex.

Esta comprobación permite confirmar que la segunda tarjeta de red virtual dispone de conexión y puede utilizarse para configurar el bridge `vmbr1`, destinado a la red interna del laboratorio.

![](capturas-o-salidas/04-11.png)

Se ha comprobado la configuración de red del ordenador anfitrión mediante los comandos `ip -br addr` y `VBoxManage list hostonlyifs`.

Se observa que la interfaz virtual `vboxnet0` está activa y tiene asignada la dirección IP `192.168.56.1/24`. Esta interfaz pertenece a la red Host-Only de VirtualBox y permite establecer comunicaciones entre el ordenador anfitrión y las máquinas virtuales conectadas a esta red.

También se ha comprobado que el servidor DHCP de esta red está deshabilitado, por lo que las direcciones IP deberán configurarse manualmente en los equipos que la utilicen.

![](capturas-o-salidas/04-12.png)

Se ha revisado y configurado el archivo `/etc/network/interfaces` para establecer las dos conexiones de red del nodo Proxmox.

Se han definido dos bridges:

- **vmbr0:** utiliza la interfaz física virtual `nic0` y tiene asignada la dirección IP `10.112.7.120/26`, con puerta de enlace `10.112.7.65`. Esta interfaz se utiliza para la gestión de Proxmox y su conexión con la red del centro.
- **vmbr1:** utiliza la interfaz física virtual `nic1` y tiene asignada la dirección IP `192.168.56.10/24`. Está destinada a la red interna Host-Only del laboratorio, permitiendo la comunicación entre el anfitrión y las futuras máquinas virtuales.

Las interfaces `nic0` y `nic1` se configuran en modo manual porque las direcciones IP se asignan a los bridges correspondientes.

De esta forma, se separa la red de gestión de Proxmox de la red interna destinada a las máquinas virtuales.

![](capturas-o-salidas/04-13.png)

Una vez configurado el archivo `/etc/network/interfaces`, se ha aplicado la configuración mediante el comando `ifreload -a`.

Posteriormente, se han comprobado las interfaces y la tabla de rutas mediante `ip -br addr` e `ip route`.

Los resultados muestran que:

- `vmbr0` está activa (UP) y tiene asignada la dirección `10.112.7.120/26`.
- `vmbr1` está activa (UP) y tiene asignada la dirección `192.168.56.10/24`.
- La ruta predeterminada utiliza la puerta de enlace `10.112.7.65` a través de `vmbr0`.
- La red `192.168.56.0/24` está conectada directamente a través de `vmbr1`.

Durante la aplicación de la configuración, el bridge `vmbr1` ha incorporado correctamente la interfaz `nic1`, pasando al estado forwarding.

De esta forma, se comprueba que las dos interfaces de red están configuradas y que Proxmox dispone de conectividad tanto con la red de gestión como con la red interna del laboratorio.

![](capturas-o-salidas/04-14.png)

Para verificar la conectividad de la red interna, se ha realizado una prueba desde el ordenador anfitrión hacia la dirección IP `192.168.56.10` del nodo Proxmox mediante el comando `ping -c 4 192.168.56.10`.

El resultado ha sido satisfactorio: se han enviado cuatro paquetes y se han recibido los cuatro, sin pérdida de paquetes (0 %).

Esta comprobación confirma que existe comunicación entre el ordenador anfitrión y Proxmox a través de la red Host-Only `192.168.56.0/24`.

![](capturas-o-salidas/04-15.png)

También se ha comprobado la conectividad desde el nodo Proxmox hacia el ordenador anfitrión mediante el comando `ping -c 4 192.168.56.1`.

La prueba ha sido satisfactoria, con cuatro paquetes enviados y cuatro recibidos, sin pérdida de paquetes (0 %).

Con esta comprobación se verifica la comunicación bidireccional entre Proxmox (`192.168.56.10`) y el ordenador anfitrión (`192.168.56.1`) a través de la red interna Host-Only `192.168.56.0/24`.

![](capturas-o-salidas/04-16.png)

Se ha realizado una comprobación final de la configuración de red del nodo Proxmox mediante los comandos `ip -br addr`, `ip route` y `cat /etc/network/interfaces`.

Los resultados permiten verificar que:

- El bridge `vmbr0` utiliza la interfaz `nic0` y tiene asignada la dirección `10.112.7.120/26`.
- El bridge `vmbr1` utiliza la interfaz `nic1` y tiene asignada la dirección `192.168.56.10/24`.
- La puerta de enlace predeterminada es `10.112.7.65`, asociada a `vmbr0`.
- Ambas redes aparecen correctamente en la tabla de rutas.

La configuración del archivo `/etc/network/interfaces` coincide con el estado actual de las interfaces y las rutas del sistema.

![](capturas-o-salidas/04-17.png)

Se ha comprobado el estado de los recursos disponibles en el nodo Proxmox mediante los comandos `pvesm status` y `free -h`.

En cuanto al almacenamiento, los resultados muestran que los dos espacios configurados (`local` y `local-lvm`) se encuentran activos. El almacenamiento `local` dispone de aproximadamente 17 GiB libres, mientras que `local-lvm` dispone de aproximadamente 19,8 GiB libres.

Respecto a la memoria, el nodo tiene asignados 6,3 GiB de RAM, de los cuales aproximadamente 4,9 GiB están disponibles en el momento de la comprobación.

Estos resultados permiten confirmar que Proxmox dispone de almacenamiento y memoria disponibles para continuar con el despliegue del laboratorio. La asignación definitiva de recursos a las máquinas virtuales se realizará teniendo en cuenta las limitaciones del equipo anfitrión.

![](capturas-o-salidas/04-18.png)

![](capturas-o-salidas/04-19.png)
![](capturas-o-salidas/04-20.png)
![](capturas-o-salidas/04-21.png)
![](capturas-o-salidas/04-22.png)
![](capturas-o-salidas/04-23.png)
![](capturas-o-salidas/04-24.png)
![](capturas-o-salidas/04-25.png)
![](capturas-o-salidas/04-26.png)
![](capturas-o-salidas/04-27.png)

# Proyecto de infraestructura con Proxmox

## Identificación

* **Alumno:** Jose Ruiz
* **Repositorio:** pi-proxmox-jose-ruiz
* **Curso:** 2º ASIR
* **Estado:** Documentación inicial

## Objetivo

El objetivo de este proyecto es diseñar, desplegar, configurar y documentar una infraestructura virtualizada utilizando Proxmox, aplicando los conocimientos adquiridos durante el curso.

## Estado actual

En esta primera fase se ha creado el repositorio y se ha preparado la documentación inicial del proyecto.

La instalación y configuración de Proxmox, así como el inventario del hardware, se realizarán en las siguientes sesiones.

## Modalidad

La modalidad de trabajo y los recursos definitivos están pendientes de confirmar.

## Índice

* [Ficha inicial](docs/00-ficha-inicial.md)
* [Bitácora](docs/00-bitacora.md)
* [Memoria técnica](docs/10-memoria-tecnica.md)
* [Evidencias](evidencias/README.md)

## Comandos utilizados

```bash
git status
git add .
git commit
git push
```


[Volver al indice](../README.md)
