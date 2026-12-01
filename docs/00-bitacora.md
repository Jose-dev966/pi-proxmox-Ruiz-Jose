# Bitácora de sesiones

La bitácora es el registro cronológico del trabajo. Se añade una entrada al final de cada sesión y se conservan las anteriores. Se incluyen datos comprobables y enlaces a las evidencias útiles, evitando frases generales como "he trabajado en Proxmox".

## Sesión 01 - 29/09/26

- **Objetivo:** Iniciar GitHub y la documentación Markdown.
- **Acciones realizadas:** Pendiente de completar con las configuraciones, cambios e investigaciones concretas de esta sesión.
- **Decisiones y motivos:** Pendiente de completar.
- **Pruebas y resultados:** Pendiente de completar con los comandos o métodos utilizados y los resultados obtenidos.
- **Documentos o evidencias:** [Ficha inicial](00-ficha-inicial.md).
- **Incidencias y solución o estado pendiente:** Pendiente de completar.
- **Siguiente paso:** Continuar con la preparación del repositorio y la documentación inicial.

## Sesión 02 - 06/10/26

**Objetivo:** Crear el repositorio individual del proyecto y preparar la documentación inicial antes de comenzar el inventario de hardware y la instalación de Proxmox.

**Acciones realizadas:**
- Se ha creado el repositorio individual en GitHub.
- Se ha preparado la estructura inicial del proyecto.
- Se han creado los documentos iniciales en formato Markdown.
- Se ha preparado el README con la información básica del proyecto.
- Se ha iniciado la ficha inicial, la bitácora y la memoria técnica.
- Se ha preparado el archivo `.gitignore`.
- Se ha revisado la estructura de carpetas y documentos.

**Pruebas y resultados:**

Se ha comprobado que el repositorio local contiene los documentos iniciales y que Git reconoce los archivos preparados para el primer commit.

Quedaba pendiente comprobar la publicación del commit en GitHub y revisar que los enlaces del README funcionaban correctamente.

**Decisiones:**
- Se utilizará Git y GitHub para mantener el historial de cambios y publicar la documentación del proyecto.
- La modalidad definitiva y los recursos concretos quedaron pendientes de confirmar.

**Incidencias:**

Durante esta primera fase no se han producido incidencias importantes.

**Siguiente paso:**

Completar la información pendiente, publicar el primer commit en GitHub y comenzar el inventario del hardware disponible para el proyecto.

## Sesión 03 - 13/10/26

**Objetivo:** Realizar el inventario de hardware y estudiar la viabilidad de utilizar Proxmox en el equipo disponible.

**Acciones realizadas:**
- Se ha realizado el inventario inicial del ordenador, incluyendo CPU, memoria RAM, almacenamiento y red.
- Se ha comprobado si el equipo cumple los requisitos necesarios para utilizar Proxmox.
- Se han estudiado las limitaciones de hardware que podrían afectar al rendimiento.
- Se ha calculado un posible reparto de los recursos de RAM y almacenamiento.
- Se han identificado los componentes más importantes para el funcionamiento del servidor.

**Pruebas y resultados:**

Se ha comprobado que el equipo permite plantear una instalación de Proxmox, aunque sus recursos son limitados y sería necesario controlar el número de máquinas virtuales y los recursos asignados.

**Decisiones:**

Se ha decidido utilizar una máquina virtual en VirtualBox para instalar Proxmox, en lugar de realizar una instalación directamente sobre el equipo físico.

**Incidencias:**

No se han producido incidencias importantes durante esta fase.

**Siguiente paso:**

Diseñar la estructura de red del laboratorio antes de comenzar la instalación de los servicios.

## Sesión 04 - 20/10/26

**Objetivo:** Diseñar la red antes de instalar los servicios, identificando el nodo Proxmox, el servidor ASO y el cliente Linux.

**Acciones realizadas:**
- Se ha planteado la estructura de red del laboratorio.
- Se han identificado los equipos que formarán parte del entorno: Proxmox, servidor ASO y cliente Linux.
- Se ha estudiado la función de los adaptadores de red necesarios.
- Se ha preparado un esquema de las conexiones para facilitar la configuración posterior.

**Decisiones:**

Se ha decidido diseñar la red antes de crear las máquinas virtuales para tener clara la comunicación entre los equipos y separar la red de gestión de la red interna del laboratorio.

**Incidencias:**

Sin incidencias importantes.

**Siguiente paso:**

Configurar VirtualBox e instalar Proxmox utilizando la estructura de red planteada.

## Sesión 05 - 27/10/26

**Objetivo:** Instalar Proxmox en un entorno virtual mediante VirtualBox, siguiendo las decisiones y anotaciones de las sesiones anteriores.

**Acciones realizadas:**
- Se ha configurado la máquina virtual de Proxmox con los ajustes previstos de memoria, pantalla, procesador y almacenamiento.
- Se ha montado la imagen ISO de Proxmox en la máquina virtual.
- Se ha iniciado el instalador y se han configurado los parámetros necesarios.
- Se ha completado la instalación de Proxmox VE.

**Pruebas y resultados:**

Se ha instalado Proxmox correctamente y se ha conseguido iniciar el sistema después de finalizar la instalación.

**Incidencias:**

Durante el proceso apareció una pantalla negra al iniciar el instalador. Se revisó la configuración de VirtualBox y se corrigió el tipo de sistema operativo de la máquina virtual, seleccionando Linux. Después del cambio, el instalador pudo mostrarse correctamente.

**Siguiente paso:**

Acceder a la interfaz web de Proxmox y comenzar la configuración base del nodo.

## Sesión 06 - 10/11/26

**Objetivo:** Revisar y ajustar la máquina virtual con los nuevos recursos asignados y continuar con la configuración base del nodo Proxmox.

**Acciones realizadas:**
- Se han revisado y actualizado los ajustes de la máquina virtual en VirtualBox.
- Se ha accedido al apartado Storage de la interfaz web de Proxmox para revisar los almacenamientos disponibles.
- Se ha consultado la función de los almacenamientos, el contenido que admiten y el espacio disponible.
- Se ha contrastado la información desde la consola mediante los comandos `pvesm status` y `df -h`.
- Se han revisado las interfaces de red y su relación con el diseño propuesto.
- Se ha comprobado qué usuarios tienen permisos para administrar el nodo.
- Se ha revisado el reparto de recursos asignados a la máquina virtual.

**Pruebas y resultados:**

Se ha conseguido acceder a la interfaz web y a la consola del nodo. Se han identificado los almacenamientos `local` y `local-lvm` y se ha avanzado en la revisión de la configuración base.

**Incidencias:**

No se han registrado incidencias importantes durante esta sesión.

**Siguiente paso:**

Completar la revisión de la configuración de red y actualizar la documentación con los valores definitivos comprobados.

## Sesión 07 - 17/11/26

**Objetivo:** Comprobar los datos actuales del entorno Proxmox y actualizar la documentación Markdown del proyecto para que coincida con la configuración real.

**Acciones realizadas:**
- Se ha revisado la configuración de red del equipo anfitrión mediante `ip -br addr` e `ip route`.
- Se ha identificado la interfaz `eth0` del anfitrión con la dirección `10.112.7.80/26`.
- Se ha comprobado que la interfaz `vboxnet0` del anfitrión utiliza la dirección `192.168.56.1/24`.
- Se ha comprobado la conectividad entre el anfitrión y Proxmox mediante `ping`.
- Se ha verificado el acceso al panel web de Proxmox mediante `https://10.112.7.120:8006`.
- Se ha confirmado la dirección de gestión del nodo Proxmox: `10.112.7.120/26`, con puerta de enlace `10.112.7.65`.
- Se han revisado los recursos asignados a la máquina virtual: 3 vCPU, aproximadamente 6,3 GiB de RAM y 62 GB de disco virtual.
- Se han revisado los almacenamientos `local` y `local-lvm`.
- Se ha comprobado la información del almacenamiento LVM-Thin, identificando el volumen `data` del grupo `pve`, con un tamaño de 21,13 GB.
- Se han actualizado la ficha inicial, el diagrama de red y la documentación de instalación y configuración base.
- Se ha revisado el inventario de hardware para diferenciar los recursos físicos del equipo anfitrión de los recursos asignados a Proxmox.

**Pruebas y resultados:**

Las pruebas de conectividad han sido satisfactorias: el anfitrión responde correctamente al nodo Proxmox y permite acceder a su interfaz web.

Se ha confirmado que `vmbr0` utiliza la dirección `10.112.7.120/26` y que la puerta de enlace configurada es `10.112.7.65`.

También se han identificado los almacenamientos disponibles y se ha actualizado la documentación con los datos comprobados.

**Decisiones:**
- Se utilizarán los valores de red comprobados para mantener actualizados los documentos del proyecto.
- Se diferenciarán los recursos físicos del anfitrión de los recursos asignados a la máquina virtual de Proxmox.
- Se mantendrán como pendientes los datos de red y configuración que todavía no se hayan comprobado.

**Incidencias:**

No se han registrado incidencias nuevas que impidan acceder al nodo o a su interfaz web.

## Sesión 8 - 24/11/26

**Objetivos de la sesión**
- Continuar con la configuración del entorno virtualizado.
- Revisar los ajustes realizados en sesiones anteriores.
- Comprobar que los servicios y la infraestructura funcionaban correctamente.

**Trabajo realizado**

1. Se ha continuado revisando la configuración general del nodo Proxmox.
2. Se han comprobado diferentes parámetros de configuración para verificar que los ajustes realizados anteriormente eran correctos.
3. Se ha revisado el funcionamiento general del entorno virtualizado.
4. Se han realizado comprobaciones para detectar posibles errores y asegurar que la infraestructura estuviera preparada para continuar con el proyecto.

**Problemas encontrados**
Durante la sesión no se han documentado incidencias importantes. Se ha continuado revisando la configuración para evitar posibles problemas en las siguientes fases.

**Estado al finalizar la sesión**
Se ha continuado avanzando en la preparación del entorno Proxmox, revisando su configuración y comprobando el funcionamiento general de la infraestructura.

**Próximos pasos**
- Continuar con la configuración de red.
- Verificar la conectividad entre el anfitrión y Proxmox.
- Revisar los recursos disponibles.
- Preparar el despliegue de las máquinas virtuales del laboratorio.

## Sesión 9 - 1/12/26

**Objetivos de la sesión**
- Comprobar el funcionamiento de los bridges de red `vmbr0` y `vmbr1`.
- Verificar la conectividad entre el ordenador anfitrión y Proxmox.
- Revisar la configuración de red y la tabla de rutas.
- Comprobar los recursos de almacenamiento y memoria disponibles.
- Actualizar las evidencias del proyecto.

**Trabajo realizado**

- Se ha aplicado la configuración de red mediante `ifreload -a`, comprobando que los bridges `vmbr0` y `vmbr1` se encuentran activos.

- Se han revisado las direcciones IP y la tabla de rutas mediante los comandos `ip -br addr` e `ip route`.

- Se ha comprobado que las interfaces `nic0` y `nic1` están correctamente asociadas a sus respectivos bridges y en estado `forwarding`, mediante `bridge link`.

- Se ha verificado la conectividad entre el ordenador anfitrión y Proxmox a través de la red Host-Only `192.168.56.0/24`:
   - Desde el anfitrión hacia Proxmox (`192.168.56.10`).
   - Desde Proxmox hacia el anfitrión (`192.168.56.1`).
   - Ambas pruebas finalizaron con un 0 % de pérdida de paquetes.

- Se ha comprobado el almacenamiento mediante `pvesm status`, verificando que `local` y `local-lvm` están activos y disponen de espacio libre.

- Se ha revisado la memoria disponible mediante `free -h`, obteniendo aproximadamente 4,9 GiB disponibles de los 6,3 GiB asignados a Proxmox.

- Se han revisado las máquinas virtuales existentes mediante `qm list`. Actualmente aparece una máquina Ubuntu (VMID 100), detenida, con 2 GB de RAM y un disco de 32 GB.

- Se ha comprobado que Proxmox dispone de 3 procesadores virtuales mediante `nproc`.

- Se han actualizado las evidencias de la instalación y configuración del nodo, incorporando las nuevas comprobaciones de red y recursos.

**Problemas encontrados**
- Se ha detectado un aviso de obsolescencia relacionado con la opción `hash_elasticity` al aplicar la configuración de red. No ha impedido que los bridges funcionen correctamente.
- Todavía está pendiente determinar la configuración definitiva de las máquinas virtuales `srv-aso` y `cli-linux`.

**Estado al finalizar la sesión**
La configuración de red del nodo Proxmox está aplicada y verificada. Se ha confirmado la comunicación bidireccional entre el anfitrión y Proxmox mediante la red Host-Only.

Los almacenamientos `local` y `local-lvm` están activos y se dispone de memoria y espacio suficientes para continuar planificando el despliegue del laboratorio.

**Próximos pasos**
- Revisar la configuración de la máquina Ubuntu existente.
- Determinar si puede aprovecharse para el servidor `srv-aso`.
- Desplegar y configurar la máquina cliente `cli-linux`.
- Comprobar la comunicación entre las máquinas virtuales a través de `vmbr1`.
- Continuar completando la documentación y las evidencias del proyecto.

[Volver al índice](../README.md)
