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
| Adaptadores de red | Pendiente de verificar la configuración completa en VirtualBox |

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
| Red interna de laboratorio | Pendiente de configurar |
| Dirección IP del nodo | 10.112.7.120/26 |
| Puerta de enlace | 10.112.7.65 |
| Servidor DNS | Pendiente de confirmar |

**Comprobaciones realizadas:**
- El equipo anfitrión puede comunicarse con Proxmox mediante `ping`.
- Se puede acceder al panel web de administración mediante `https://10.112.7.120:8006`.
- La interfaz `vmbr0` está configurada con la dirección IP de gestión indicada.

## 5. Riesgos y dudas iniciales

| Riesgo o duda | Descripción |
|---|---|
| Recursos limitados | La máquina virtual de Proxmox comparte los recursos del equipo anfitrión. |
| Rendimiento | La virtualización anidada puede afectar al rendimiento de las máquinas virtuales que se ejecuten dentro de Proxmox. |
| Almacenamiento | Es necesario controlar el espacio disponible para las máquinas virtuales, contenedores e imágenes ISO. |
| Configuración de red | Una configuración incorrecta de los adaptadores o puentes puede impedir la comunicación entre los equipos. |
| Copias de seguridad | Será necesario establecer un procedimiento para proteger las configuraciones y los datos del laboratorio. |

## 6. Observaciones

Esta ficha recoge la planificación inicial del proyecto y los datos que se han podido comprobar durante la instalación y configuración inicial de Proxmox.

La máquina virtual de Proxmox ya está instalada y el panel web es accesible desde el equipo anfitrión. También se ha comprobado la conectividad con la dirección IP de gestión.

Quedan pendientes la configuración de la red interna del laboratorio, la comprobación completa de los adaptadores de red y la creación de las máquinas virtuales previstas.

Los cambios importantes y las decisiones tomadas se registrarán en la bitácora de sesiones y se trasladarán posteriormente a la memoria técnica.

---

[Volver al índice](../README.md)
