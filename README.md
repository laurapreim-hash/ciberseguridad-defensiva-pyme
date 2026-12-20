# 🛡️ Infraestructura de Ciberseguridad Defensiva para PYMEs

Proyecto Final de Ciclo Formativo de Grado Superior en **Administración de Sistemas Informáticos en Red (ASIR)**.

## 📋 Descripción del Proyecto
Diseño de una arquitectura centralizada de ciberseguridad defensiva basada en el principio de **Defensa en Profundidad** y software **Open Source** (coste cero en licencias). Está orientada a proteger a Pequeñas y Medianas Empresas (10-50 empleados) frente a amenazas como el *Ransomware*, fugas de datos (RGPD) y accesos no autorizados en entornos de teletrabajo.

---

## 🏗️ Arquitectura y Tecnologías Utilizadas
* **Cortafuegos Perimetral:** `pfSense` (Segmentación por VLANs y filtrado de tráfico).
* **Detección y Prevención de Intrusos (IDS/IPS):** `Suricata`.
* **Monitorización y Respuesta Activa (SIEM/XDR):** `Wazuh` (Aislamiento automático de endpoints).
* **Acceso Remoto Seguro (VPN):** `WireGuard` (Túneles cifrados con Split Tunneling).
* **Virtualización recomendada para despliegue:** `Proxmox VE`.

### Esquema de Red Segmentada
![Arquitectura de Red](arquitectura-red.jpg)


---

## 📂 Estructura del Repositorio

* 🖼️ **arquitectura-red.jpg**: Esquema visual de la topología de red segmentada diseñado en *draw.io*.
* 📁 **`/configuraciones`**: Plantillas base listas para importar en producción:
  * [`pfsense-rules.conf`](configuraciones/pfsense-rules.conf) — Reglas de filtrado entre VLAN 10 (Empleados), VLAN 20 (Servidores) y VLAN 30 (Invitados).
  * [`wg0.conf`](configuraciones/wg0.conf) — Configuración del servidor VPN WireGuard para teletrabajo.
  * [`ossec.conf`](configuraciones/ossec.conf) — Reglas de *Active Response* en Wazuh para bloquear equipos infectados.

---

## 🚀 Guía Rápida de Puesta en Marcha
1. **Virtualización:** Desplegar el hipervisor **Proxmox VE** sobre el servidor físico de la PYME.
2. **Perímetro:** Crear una máquina virtual con **pfSense**, configurar las interfaces virtuales (`VLAN 10`, `VLAN 20`, `VLAN 30`) e importar las reglas de `pfsense-rules.conf`.
3. **Acceso Remoto:** Levantar el servicio **WireGuard** aplicando la plantilla `wg0.conf` y generar los pares de claves para cada teletrabajador.
4. **Monitorización:** Desplegar el servidor central **Wazuh SIEM**, instalar los agentes en los equipos de oficina (`192.168.10.0/24`) y activar el bloque de respuesta automática de `ossec.conf`.

---
*Desarrollado por Laura Fernández — Curso 2026/2027.*
