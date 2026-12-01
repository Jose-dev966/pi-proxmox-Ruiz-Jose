# Ficha inicial del proyecto

## 1. Datos generales

| Campo | Contenido |
|---|---|
| Identificador del alumno | Jose Ruiz |
| URL del repositorio GitHub | https://github.com/Jose-dev966/pi-proxmox-Ruiz-Jose |
| Acceso docente comprobado | Sí |
| Modalidad del proyecto | Virtualizada |
| Plataforma de virtualización | Proxmox VE sobre VirtualBox |

## 2. Recursos del entorno

Los recursos corresponden a la máquina virtual de Proxmox creada en VirtualBox. Se diferencian de los recursos físicos del equipo anfitrión, que están recogidos en el inventario de hardware.

| Recurso | Configuración |
|---|---|
| Sistema anfitrión | Linux |
| Software de virtualización | VirtualBox |
| Procesadores asignados a Proxmox | 3 vCPU |
| Memoria RAM asignada | Aproximadamente 6,3 GiB |
| Disco virtual asignado | 62 GB |
| Adaptadores de red | Dos adaptadores de red virtuales, conectados a los puentes vmbr0 y vmbr1 |

## 3. Configuración inicial de Proxmox

| Campo | Contenido |
|---|---|
| Nombre del nodo | pve-ruiz |
| Sistema de virtualización | Proxmox VE 9.2-1 |
| Tipo de instalación | Máquina virtual en VirtualBox |
| Servicio ASO previsto | Pendiente de elegir |
| Máquinas virtuales previstas | srv-aso y cli-linux (planificadas) |
| Contenedores LXC previstos | Pendiente de decidir |

## 4. Red de laboratorio

La configuración de red se documenta de forma detallada en `docs/02-diagrama-red.md`.

| Campo | Configuración |
|---|---|
| Red de gestión | 10.112.7.64/26 |
| Interfaz de gestión | vmbr0 |
| Puente principal de Proxmox | vmbr0 |
| Red interna de laboratorio | 192.168.56.0/24 |
| Interfaz de red interna | vmbr1 |
| Dirección IP del nodo | 10.112.7.120/26 |
| Dirección IP interna del nodo | 192.168.56.10/24 |
| Puerta de enlace | 10.112.7.65 |
| Servidor DNS | Pendiente de confirmar |

**Comprobaciones realizadas:**
- El equipo anfitrión puede comunicarse con Proxmox mediante `ping`.
- Se puede acceder al panel web de administración mediante `https://10.112.7.120:8006`.
- La interfaz `vmbr0` está configurada con la dirección IP de gestión indicada.
- La interfaz `vmbr1` está configurada con la dirección IP `192.168.56.10/24`.
- Se ha comprobado que `nic0` está conectada a `vmbr0` y `nic1` a `vmbr1`.
- Las dos interfaces físicas virtuales aparecen en estado `UP`.
- La tabla de rutas contiene las rutas correspondientes a ambas redes.

## 5. Riesgos y dudas iniciales

| Riesgo o duda | Descripción |
|---|---|
| Recursos limitados | La máquina virtual de Proxmox comparte los recursos del equipo anfitrión. |
| Rendimiento | La virtualización anidada puede afectar al rendimiento de las máquinas virtuales que se ejecuten dentro de Proxmox. |
| Almacenamiento | Es necesario controlar el espacio disponible para las máquinas virtuales, contenedores e imágenes ISO. |
| Configuración de red | Una configuración incorrecta de los adaptadores o puentes puede impedir la comunicación entre los equipos. |
| Copias de seguridad | Será necesario establecer un procedimiento para proteger las configuraciones y los datos del laboratorio. |

## 6. Observaciones

Esta ficha recoge la planificación inicial del proyecto y los datos que se han podido comprobar durante la instalación y configuración de Proxmox.

La máquina virtual de Proxmox ya está instalada y el panel web es accesible desde el equipo anfitrión. También se ha comprobado la conectividad mediante `ping`.

Actualmente, Proxmox dispone de dos puentes de red configurados: `vmbr0`, destinado a la red de gestión, y `vmbr1`, destinado a la red interna del laboratorio.

Se ha comprobado que ambos puentes están activos y que las interfaces `nic0` y `nic1` están conectadas correctamente a sus respectivos puentes.

Queda pendiente contrastar la configuración actual con el diseño de red previsto en el proyecto, confirmar la configuración de los adaptadores en VirtualBox y crear las máquinas virtuales previstas.

Los cambios importantes y las decisiones tomadas se registrarán en la bitácora de sesiones y se trasladarán posteriormente a la memoria técnica.

---

[Volver al índice](../README.md)
