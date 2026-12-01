# Memoria técnica: nodo Proxmox individual

La memoria presenta el resultado técnico por temas. Debe explicar cómo está construido el laboratorio, por qué se tomaron las decisiones y con qué pruebas se demostró su funcionamiento. Utiliza la bitácora como fuente, pero no copies el diario completo: resume la configuración final, los resultados y las limitaciones que sigan abiertas.

## Resumen

Este proyecto tiene como finalidad diseñar, desplegar, configurar y documentar una infraestructura virtualizada utilizando Proxmox VE. Durante el proyecto se estudian los recursos disponibles del equipo anfitrión, se configura el entorno de virtualización y se prepara la infraestructura de red necesaria para desplegar máquinas virtuales y servicios.

Proxmox VE se ha instalado en una máquina virtual de VirtualBox, lo que permite realizar las pruebas sin modificar directamente el sistema operativo principal del ordenador.

Actualmente, el nodo Proxmox está instalado y dispone de acceso a su interfaz web. También se han revisado sus almacenamientos y configurado dos interfaces de red para separar la gestión del nodo y la futura comunicación interna del laboratorio.

Queda pendiente completar el despliegue de las máquinas virtuales, la instalación de los servicios y las pruebas finales de funcionamiento.

## Necesidad y objetivos

**Necesidad que atiende el laboratorio:** disponer de un entorno de pruebas virtualizado que permita practicar la administración de sistemas, la configuración de redes y el despliegue de servicios sin modificar la infraestructura principal del equipo anfitrión.

- El proyecto pretende poner en práctica los conocimientos de administración de sistemas, virtualización, redes y servicios mediante la creación de una infraestructura virtualizada y documentada.

- Objetivo comprobable 1: Instalar y configurar Proxmox VE como plataforma de virtualización.
- Objetivo comprobable 2: Diseñar una infraestructura virtual adecuada a los recursos disponibles.
- Objetivo comprobable 3: Configurar y comprobar la conectividad de la infraestructura.
- Objetivo comprobable 4: Crear y configurar las máquinas virtuales necesarias para el laboratorio.
- Objetivo comprobable 5: Instalar y comprobar los servicios previstos en el proyecto.
- Objetivo comprobable 6: Documentar las configuraciones, incidencias y pruebas realizadas.

## Alcance y criterios de aceptación

El proyecto incluirá el diseño y despliegue de la infraestructura virtualizada, la configuración de Proxmox, las máquinas virtuales y los servicios que se determinen durante el desarrollo.

Los principales criterios de aceptación serán:

- Proxmox VE debe estar instalado y permitir el acceso a su interfaz de administración web.
- Los almacenamientos del nodo deben estar habilitados y disponer de espacio suficiente para el laboratorio.
- La configuración de red debe permitir la comunicación prevista entre el anfitrión, Proxmox y las máquinas virtuales.
- Las máquinas virtuales `srv-aso` y `cli-linux` deben estar creadas y disponer de los recursos adecuados.
- Los servicios instalados deben funcionar y superar las pruebas de conectividad y resolución que correspondan.
- Las copias de seguridad y los procedimientos de restauración deben estar documentados y comprobados, si forman parte del alcance definitivo.
- La documentación debe incluir las evidencias necesarias para justificar las configuraciones y los resultados obtenidos.

## Modalidad e inventario

[Inventario](01-inventario-hardware.md)

El laboratorio se desarrolla en modalidad virtualizada mediante VirtualBox sobre el ordenador anfitrión. Proxmox VE funciona como nodo de virtualización y dispone de recursos asignados de CPU, memoria RAM y almacenamiento.

## Diseño de red

[Diagrama y direccionamiento](02-diagrama-red.md)

La infraestructura dispone de dos interfaces de red principales en Proxmox:

- `vmbr0`: interfaz de gestión con dirección IP `10.112.7.120/26` y puerta de enlace `10.112.7.65`.
- `vmbr1`: interfaz destinada a la red interna del laboratorio, con dirección IP `192.168.56.10/24`.

La red interna está prevista para conectar las futuras máquinas virtuales `srv-aso` y `cli-linux`.

La conectividad entre el ordenador anfitrión y Proxmox se ha comprobado mediante `ping` y el acceso a la interfaz web. Queda pendiente verificar la correspondencia definitiva entre los adaptadores de VirtualBox y el diseño de red previsto.

## Instalación y configuración de Proxmox

[Procedimiento](03-instalacion-proxmox.md)

Proxmox VE 9.2-1 se ha instalado en una máquina virtual de VirtualBox. Se han asignado 3 CPU virtuales, aproximadamente 6,3 GiB de memoria RAM y un disco virtual de 62 GB.

Se han revisado los almacenamientos `local` y `local-lvm`, las interfaces de red, los discos y los usuarios del nodo.

El acceso administrativo se realiza mediante el usuario `root` y la interfaz web HTTPS, disponible a través del puerto 8006.

## Plantilla Linux y despliegue

[Plantilla](04-plantilla-linux.md) y [VMs/LXC](05-vms-lxc.md)

En esta fase se documentará la preparación de los sistemas Linux y el despliegue de las máquinas virtuales y contenedores que formen parte del laboratorio.

Está pendiente completar la configuración definitiva de `srv-aso` y `cli-linux`, así como documentar los recursos asignados y sus conexiones de red.

## Servicio ASO

[Instalación y pruebas](06-servicio-aso.md)

En este apartado se documentará la instalación y configuración del servicio previsto para el laboratorio, incluyendo los parámetros utilizados, las pruebas realizadas y los resultados obtenidos.

Pendiente de completar tras desplegar el servidor correspondiente.

## Automatización con Bash y Ansible

[Automatización](07-automatizacion.md)

En este apartado se recogerán los scripts y procedimientos de automatización utilizados para facilitar las tareas de administración y configuración de los sistemas.

Pendiente de completar con las tareas de automatización que se desarrollen durante el proyecto.

## Copias y restauración

[Procedimiento y validación](08-copias-restauracion.md)

Se documentará la configuración de las copias de seguridad, su almacenamiento y las pruebas de restauración realizadas para comprobar que los sistemas pueden recuperarse correctamente.

Pendiente de completar.

## Rendimiento y seguridad

[Resultados](09-rendimiento-seguridad.md)

Se documentarán las medidas de seguridad aplicadas, la configuración de los permisos, el control de acceso y las pruebas de rendimiento realizadas sobre la infraestructura.

También se analizará el consumo de recursos para comprobar que el laboratorio funciona dentro de las limitaciones del equipo anfitrión.

Pendiente de completar con las pruebas y resultados definitivos.

## Incidencias y decisiones

[Bitácora](00-bitacora.md)

Durante la instalación de Proxmox se detectó un problema con la pantalla negra del instalador en VirtualBox. Se solucionó revisando la configuración de la máquina virtual y seleccionando correctamente el tipo de sistema operativo Linux.

También se revisó la configuración de red del nodo. Inicialmente se habían contemplado direcciones correspondientes a una configuración NAT, pero la configuración actual utiliza la red del centro para la interfaz de gestión y una segunda interfaz destinada a la red interna del laboratorio.

Se comprobó la conectividad entre el anfitrión y Proxmox y el acceso a la interfaz web. La configuración definitiva de los adaptadores de VirtualBox y el despliegue de las máquinas virtuales siguen pendientes de validación.

## Presupuesto y sostenibilidad

El proyecto aprovecha el equipo informático disponible y utiliza VirtualBox y Proxmox VE para desarrollar el laboratorio en un entorno virtualizado.

Esta modalidad permite reutilizar los recursos existentes, evitar la adquisición de equipos físicos adicionales para las pruebas y facilitar la creación y eliminación de máquinas virtuales cuando sea necesario.

El consumo de recursos debe mantenerse dentro de la capacidad del ordenador anfitrión, teniendo en cuenta sus limitaciones de CPU, memoria RAM y almacenamiento.

El presupuesto definitivo y el análisis del consumo energético quedan pendientes de completar.

## Conclusiones

La instalación de Proxmox VE y la configuración inicial del nodo constituyen la base de la infraestructura virtualizada.

Se ha conseguido instalar el entorno, acceder a su interfaz web, revisar los almacenamientos y configurar dos interfaces de red. También se ha comprobado la conectividad entre el ordenador anfitrión y el nodo Proxmox.

El proyecto continúa con la validación definitiva de la red y la creación de las máquinas virtuales necesarias para desplegar los servicios previstos.

La valoración final del laboratorio dependerá de completar las fases pendientes y realizar las pruebas de funcionamiento, seguridad, rendimiento y restauración correspondientes.

## Fuentes y anexos

[Evidencias](../evidencias/README.md) y [volver al índice](../README.md)
