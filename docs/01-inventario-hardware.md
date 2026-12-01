# Inventario investigado y viabilidad

## Contexto de la observación

- Fecha y sistema utilizado: 29/09/2026.
- Modalidad, equipo anfitrión y VM VirtualBox si procede: Entorno virtualizado, Linux y VirtualBox.
- Versión de Proxmox instalada: 9.2-1.

## Inventario inicial

| Área | Dato observado y evidencia | Especificación y fuente | Límite o diferencia | Justificación |
|---|---|---|---|---|
| CPU | Intel Pentium G4560 a 3,50 GHz, 2 núcleos y 4 hilos. | Intel confirma estas características y la compatibilidad con Intel VT-x. Ficha oficial de Intel. | Es un procesador antiguo y tiene pocos núcleos físicos. | Permite ejecutar tareas de virtualización básicas, aunque limita la cantidad de máquinas y procesos exigentes simultáneos. |
| RAM | 8 GB de RAM DDR4 a 2400 MHz, según las anotaciones tomadas del equipo. | Proxmox recomienda disponer de memoria adicional para las máquinas virtuales y contenedores, aparte de la necesaria para el sistema. Requisitos oficiales de Proxmox. | 8 GB es una cantidad limitada para ejecutar varias máquinas simultáneamente. | Será necesario controlar el consumo de memoria y utilizar sistemas operativos ligeros. |
| Almacenamiento | Unidad identificada en las notas como /dev/sda, con aproximadamente 465,8 GB visibles. El modelo parece ser Toshiba DT01ACA050, pendiente de confirmar. | Documentación oficial de Toshiba. El modelo DT01ACA050 corresponde a una unidad de 500 GB. | La capacidad visible no equivale necesariamente al espacio libre. Si se confirma que es un HDD, será más lento que un SSD. | Es necesario comprobar el modelo y el estado de la unidad antes de valorar su rendimiento. |
| Red | Tarjeta Realtek RTL8111/8168/8411 PCI Express Gigabit Ethernet. En las anotaciones iniciales, eth0 aparecía como DOWN. | La documentación de Proxmox contempla una interfaz de red para la gestión y la conectividad del nodo. | La interfaz aparecía desactivada en el sistema observado inicialmente. Posteriormente se ha comprobado la conectividad del nodo. | La conexión de red es necesaria para administrar el nodo y comunicar las máquinas virtuales. |
| Plataforma | Arquitectura x86-64. En las notas aparece el kernel Linux 6.5.0-15-generic. | La ficha de Intel confirma que el procesador admite Intel 64 y VT-x. | No se ha confirmado el modelo de la placa base, la versión de BIOS/UEFI ni que la virtualización esté activada en el firmware. | Es necesario comprobar la compatibilidad de la plataforma y la disponibilidad de virtualización por hardware. |

## 1. ¿Puedo instalar Proxmox en este equipo?

Se contrasta el inventario con los requisitos oficiales de la versión prevista.

**¿Puedo instalar y arrancar Proxmox?**

En principio, sí, aunque existen algunas comprobaciones pendientes.

El procesador Intel Pentium G4560 utiliza arquitectura de 64 bits y admite Intel VT-x, una característica importante para ejecutar máquinas virtuales. El equipo dispone de 8 GB de RAM y una unidad de almacenamiento que, según las anotaciones, tiene aproximadamente 465,8 GB visibles.

Estos datos indican que el equipo puede servir para realizar una instalación de prueba de Proxmox VE.

En este proyecto, Proxmox se ha instalado dentro de una máquina virtual de VirtualBox, por lo que también es necesario disponer de recursos suficientes en el ordenador anfitrión para ejecutar ambos sistemas.

Se ha conseguido instalar Proxmox VE 9.2-1 y comprobar que arranca correctamente, permite acceder a su interfaz web y dispone de conectividad de red.

La compatibilidad con Intel VT-x indicada por el fabricante no demuestra por sí sola que esta función esté activada en el firmware ni que la virtualización anidada esté correctamente configurada.

**¿Puedo ejecutar el servidor ASO y el cliente del proyecto?**

Sí, previsiblemente para un laboratorio educativo básico, aunque con limitaciones.

Se plantea utilizar un servidor `srv-aso` y un cliente `cli-linux`.

El ordenador físico dispone de 2 núcleos físicos, 4 hilos y 8 GB de RAM según el inventario inicial. Por otra parte, a la máquina virtual de Proxmox se le han asignado 3 vCPU, aproximadamente 6,3 GiB de RAM y un disco virtual de 62 GB.

En la comprobación realizada, Proxmox dispone de aproximadamente 4,9 GiB de memoria disponible. Esto permite plantear inicialmente un laboratorio pequeño, pero será necesario controlar el consumo de memoria y evitar ejecutar demasiadas tareas al mismo tiempo.

La viabilidad definitiva dependerá del consumo real de memoria, del espacio disponible en el almacenamiento y del rendimiento de la virtualización anidada.

No se puede garantizar un funcionamiento fluido hasta realizar una prueba con ambas máquinas encendidas simultáneamente.

**Condiciones o comprobaciones pendientes**

- Comprobar que Intel VT-x está activado en BIOS/UEFI.
- Verificar que VirtualBox permite la virtualización anidada.
- Confirmar el modelo y el estado físico del disco.
- Comprobar el espacio libre real del almacenamiento.
- Verificar que la tarjeta de red funciona correctamente.
- Realizar una prueba con `srv-aso` y `cli-linux` funcionando simultáneamente.
- Comprobar el consumo de RAM y CPU durante las pruebas.

## 2. ¿Qué limitaciones tendré con este hardware?

Se analizan los recursos de RAM, CPU, disco y red para las cargas previstas.

En este proyecto hay que diferenciar entre el hardware físico del ordenador y los recursos asignados a la máquina virtual de Proxmox mediante VirtualBox.

El ordenador anfitrión dispone de las características recogidas en el inventario inicial. Proxmox, por su parte, utiliza recursos virtuales asignados desde VirtualBox.

### Recursos actuales de Proxmox en VirtualBox

| Recurso | Asignación actual |
|---|---|
| CPU | 3 vCPU |
| RAM | Aproximadamente 6,3 GiB |
| RAM disponible en la comprobación | Aproximadamente 4,9 GiB |
| Disco virtual | 62 GB |
| Almacenamiento local | local y local-lvm |
| Red de gestión | vmbr0: 10.112.7.120/26 |
| Red interna | vmbr1: 192.168.56.10/24 |
| Gateway | 10.112.7.65 |

La interfaz principal de Proxmox se encuentra operativa y se ha comprobado el acceso desde el ordenador anfitrión.

También se ha comprobado que las dos interfaces de red están conectadas a sus respectivos puentes.

### Reparto de recursos

| Elemento | CPU/vCPU | RAM | Disco | Justificación |
|---|---|---|---|---|
| Proxmox | 3 vCPU asignadas | 6,3 GiB asignados | 62 GB | Administración y funcionamiento del nodo. |
| srv-aso | Por asignar | Por asignar | Por asignar | Alojar los servicios del laboratorio. |
| cli-linux | Por asignar | Por asignar | Por asignar | Realizar pruebas y conectarse a los servicios. |
| Plantillas, ISO y copias | No aplica | No aplica | Espacio disponible | Guardar instaladores y archivos de apoyo. |

El reparto de recursos de las máquinas invitadas se realizará posteriormente, teniendo en cuenta la memoria y el almacenamiento disponibles dentro de Proxmox.

### Cálculo orientativo de RAM

El nodo Proxmox dispone de aproximadamente 6,3 GiB de RAM asignados desde VirtualBox.

Para planificar el laboratorio se plantea inicialmente el siguiente reparto:

- Proxmox: necesita su propia memoria para funcionar y administrar el entorno.
- srv-aso: se plantea inicialmente una asignación de 2 GB.
- cli-linux: se plantea inicialmente una asignación de 1 GB.

Estas cantidades son orientativas y deberán ajustarse según el consumo real del nodo y los sistemas operativos instalados.

En la comprobación realizada, el nodo dispone de aproximadamente 4,9 GiB de memoria disponible. Sin embargo, también hay que considerar el consumo del sistema anfitrión y de VirtualBox.

La memoria disponible en un momento determinado no garantiza que todas las máquinas puedan funcionar correctamente de forma simultánea.

### Cálculo orientativo de disco

El disco virtual asignado a Proxmox tiene un tamaño de 62 GB.

Durante la revisión de almacenamiento se han observado los siguientes datos:

- `local`: almacenamiento de tipo directorio, con aproximadamente 25,2 GiB de capacidad total y 17 GiB disponibles.
- `local-lvm`: almacenamiento de tipo LVM-Thin, con aproximadamente 19,8 GiB disponibles.
- Ambos almacenamientos aparecen activos en Proxmox.

El volumen `local-lvm` aparece con un uso de 0 B y un porcentaje de ocupación del 0 % en la comprobación realizada.

El tamaño de los discos virtuales de las máquinas invitadas deberá ajustarse al espacio realmente disponible en `local-lvm`.

Los discos virtuales pueden utilizar aprovisionamiento fino (thin provisioning), por lo que su tamaño máximo no significa que todo ese espacio esté ocupado físicamente desde el principio.

Aun así, si las máquinas virtuales crecen demasiado, pueden agotar el almacenamiento real disponible.

Las copias de seguridad importantes deberían guardarse también en otro dispositivo o ubicación para evitar perderlas si falla el almacenamiento principal.

### Limitaciones del hardware

| Limitación | Evidencia o estimación | Consecuencia | Medida y límite que permanece |
|---|---|---|---|
| RAM | 8 GB en el ordenador físico según las notas y 6,3 GiB asignados a Proxmox. | Si las máquinas consumen demasiada memoria, pueden funcionar lentamente o utilizar memoria de intercambio. | Utilizar sistemas ligeros, ajustar la RAM y cerrar máquinas que no se estén usando. La memoria física sigue siendo limitada. |
| CPU | Pentium G4560 con 2 núcleos y 4 hilos. Proxmox dispone de 3 vCPU virtuales. | Varias tareas exigentes pueden competir por el procesador. | Ejecutar solo las máquinas necesarias y evitar cargas pesadas simultáneas. |
| Disco | Disco virtual de Proxmox de 62 GB. La unidad física tiene aproximadamente 465,8 GB visibles según las notas. | El almacenamiento virtual puede llenarse si crecen demasiado los discos de las máquinas. | Vigilar el espacio disponible y ajustar los discos virtuales. |
| Copias de seguridad | El almacenamiento local es limitado y las copias comparten el almacenamiento disponible si se guardan en el mismo disco. | Un fallo de la unidad principal podría afectar también a las copias. | Guardar las copias importantes en otro dispositivo o ubicación. |
| Red | Tarjeta Realtek Gigabit Ethernet. Proxmox tiene conectividad mediante vmbr0 y dispone de un segundo puente vmbr1 para la red interna. | Una configuración incorrecta puede impedir la administración y comunicación entre sistemas. | Comprobar las interfaces y mantener una configuración de red adecuada. Se ha comprobado la comunicación entre el anfitrión y Proxmox. |
| Virtualización anidada | Proxmox se ejecuta dentro de VirtualBox. | Puede existir pérdida de rendimiento al ejecutar máquinas virtuales dentro de otra máquina virtual. | Comprobar que la virtualización anidada está habilitada y utilizar máquinas ligeras. |

## 3. ¿Qué componentes son más críticos en mi servidor y por qué?

Se ordenan los componentes más importantes para este equipo y el servicio previsto, diferenciando entre rendimiento, disponibilidad e integridad de los datos.

| Prioridad y componente | Función | Efecto si es insuficiente | Efecto si falla | Evidencia y justificación |
|---|---|---|---|---|
| 1. RAM | Mantiene en memoria Proxmox y los sistemas virtualizados. | Puede causar lentitud y uso intensivo del disco como memoria de intercambio. | Un fallo físico puede provocar inestabilidad y apagar el nodo. | El ordenador dispone de 8 GB según las notas y Proxmox tiene aproximadamente 6,3 GiB asignados. Es uno de los recursos que más habrá que vigilar. |
| 2. Almacenamiento | Contiene Proxmox, las máquinas virtuales, sus datos y las copias locales. | Un disco lento puede alargar los arranques y las operaciones de lectura y escritura. | Si falla, se puede perder el acceso al nodo y a los datos que contiene. | El disco físico y su estado están pendientes de confirmar. Las copias en otro dispositivo son importantes. |
| 3. CPU | Ejecuta Proxmox y las tareas de las máquinas virtuales. | Las tareas simultáneas pueden tardar más en completarse. | Un fallo del procesador impediría utilizar el servidor. | El Pentium G4560 dispone de 2 núcleos físicos y 4 hilos. Es suficiente como punto de partida para un laboratorio sencillo, pero está limitado para cargas elevadas. |
| 4. Red | Permite la comunicación entre el nodo, el ordenador anfitrión y las máquinas virtuales. | Una conexión lenta o mal configurada puede dificultar el acceso a los servicios. | Un fallo de red puede impedir administrar el nodo de forma remota. | Se ha comprobado que el anfitrión puede comunicarse con Proxmox y acceder a su interfaz web. También se han comprobado los puentes vmbr0 y vmbr1. |

**Componente que mejoraría primero y motivo para priorizarlo frente a otro:**

Mejoraría primero la RAM, siempre que las pruebas confirmen que es el principal cuello de botella.

Disponer de una capacidad superior, si la placa base lo permite, facilitaría ejecutar Proxmox y las dos máquinas virtuales con más margen.

La RAM tiene prioridad porque el laboratorio necesita ejecutar varios sistemas operativos al mismo tiempo. Sin embargo, antes de realizar una ampliación sería conveniente comprobar el consumo real durante las pruebas.

## Fuentes técnicas

Se consultan fuentes primarias para contrastar las características del hardware y los requisitos de virtualización.

| Fuente y URL | Versión/modelo y fecha de consulta | Afirmación respaldada | Aplicación al nodo |
|---|---|---|---|
| Proxmox VE: requisitos oficiales https://www.proxmox.com/en/products/proxmox-virtual-environment/requirements | Requisitos oficiales consultados el 13/10/2026. | Arquitectura compatible, virtualización y necesidades de memoria y almacenamiento. | Permite contrastar los recursos del equipo con los requisitos de Proxmox. |
| Intel: Pentium G4560 https://www.intel.com/content/www/us/en/products/sku/97143/intel-pentium-processor-g4560-3m-cache-3-50-ghz/specifications.html | Intel Pentium G4560; consultado el 13/10/2026. | 2 núcleos, 4 hilos, 3,50 GHz, arquitectura Intel 64 y compatibilidad con VT-x. | Justifica la evaluación de la CPU y la virtualización por hardware. |
| Toshiba: documentación de la serie DT01ACA https://toshiba-semicon-storage.com/content/dam/toshiba-ss-v3/master/en/storage/product/internal-specialty/cHDD-DT01ACAxxx-Product-Overview.pdf | Serie DT01ACA; consultado el 13/10/2026. | Características de las unidades de la serie, incluida la variante de 500 GB. | Sirve para contrastar el modelo si se confirma que la unidad instalada es una DT01ACA050. |
| Oracle VirtualBox: documentación oficial https://www.virtualbox.org/manual/ | Documentación de VirtualBox; consultada el 19/11/2026. | Configuración de máquinas virtuales y virtualización anidada. | Permite entender cómo se asignan CPU, RAM y almacenamiento a Proxmox dentro de VirtualBox. |

## Dictamen de viabilidad

**Apto con condiciones.**

El equipo dispone de un procesador de 64 bits compatible con Intel VT-x, 8 GB de RAM según las anotaciones iniciales y una unidad de almacenamiento con aproximadamente 465,8 GB visibles.

Se ha conseguido instalar Proxmox VE 9.2-1 dentro de VirtualBox, asignándole 3 vCPU, aproximadamente 6,3 GiB de RAM y un disco virtual de 62 GB.

También se ha comprobado que el nodo arranca correctamente, dispone de conectividad de red, permite acceder a su interfaz web y tiene los almacenamientos `local` y `local-lvm` habilitados.

Además, se han comprobado los dos puentes de red configurados en Proxmox:

- `vmbr0`: red de gestión, con dirección IP `10.112.7.120/26`.
- `vmbr1`: red interna, con dirección IP `192.168.56.10/24`.

Por tanto, el entorno es válido para realizar las prácticas y preparar un laboratorio educativo con un servidor ASO y un cliente Linux.

Sin embargo, los recursos son limitados y será necesario utilizar máquinas virtuales ligeras, controlar el consumo de memoria y comprobar el funcionamiento de la virtualización anidada.

La viabilidad definitiva se confirmará cuando se creen y ejecuten simultáneamente `srv-aso` y `cli-linux`.

[Volver al índice](../README.md)
