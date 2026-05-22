# Informe Técnico: Proyecto 15 - Sistema de Votación Electrónica con Auditoría

## Universidad San Francisco Xavier de Chuquisaca

**Asignatura:** Infraestructura, Plataformas Tecnológicas y Redes (SIS313)  
**Docente:** Ing. Marcelo Quispe Ortega  
**Integrantes:** 
- Jose Luis Bayo Mora
- Fidel Cristian Castro Choque
- Luis Mario Arias Medrano
- Betzabe Damaris Montoya Coa

**Semestre:** 1/2026  

---
# 1. Introducción

El presente proyecto consiste en la implementación de una infraestructura tecnológica segura y de alta disponibilidad para un sistema de votación electrónica.  

El objetivo principal es garantizar la continuidad del servicio, la integridad de los votos y la protección de la información mediante técnicas modernas de seguridad informática, segmentación de red, cifrado de comunicaciones y mecanismos de auditoría.

La solución fue diseñada considerando principios de:

- Alta disponibilidad.
- Seguridad perimetral e interna.
- Tolerancia a fallos.
- Automatización de respaldos.
- Auditoría y monitoreo continuo.

La infraestructura busca asegurar que el proceso electoral sea transparente, confiable y resistente frente a ataques externos, accesos no autorizados o intentos de manipulación de datos.

---

# 2. Objetivos

## 2.1 Objetivo General

Implementar una plataforma de votación electrónica segura, segmentada y altamente disponible utilizando tecnologías Linux.

## 2.2 Objetivos Específicos

- Desplegar una arquitectura de alta disponibilidad utilizando balanceadores de carga.
- Garantizar la confidencialidad e integridad de los votos mediante TLS 1.2/1.3.
- Implementar segmentación de red mediante VLANs para aislar usuarios, servidores y servicios críticos.
- Aplicar políticas de hardening y firewall en todos los servidores.
- Automatizar tareas de respaldo y verificación de integridad mediante scripts Bash y tareas cron.
- Detectar accesos sospechosos mediante herramientas de monitoreo y bloqueo automático.

---

# 3. Arquitectura de Red y Segmentación

La infraestructura se encuentra dividida en múltiples segmentos lógicos para reducir la superficie de ataque y mejorar el aislamiento de servicios críticos.

## 3.1 VLAN de Votantes

**Propósito:**  
Segmento destinado a los usuarios que acceden al sistema de votación.

### Características

- Acceso web HTTPS.
- Red semipública.
- Acceso únicamente a la IP virtual del balanceador.

### Servicios Permitidos

| Servicio | Puerto |
|---|---|
| HTTPS | 443 |
| HTTP (redirección) | 80 |

---

## 3.2 VLAN de Servidores (DMZ)

**Propósito:**  
Segmento donde residen los servidores de aplicación y balanceadores de carga.

### Componentes

- Balanceador Principal.
- Balanceador Secundario.
- Servidor App 1.
- Servidor App 2.

### Características

- Acceso restringido.
- Comunicación únicamente con la base de datos y servicios autorizados.
- Protección mediante firewall y Fail2ban.

---

## 3.3 VLAN de Gestión y Base de Datos

**Propósito:**  
Red aislada para servicios críticos internos.

### Componentes

- Servidor MariaDB.
- Servidor de monitoreo.
- Scripts de auditoría.

### Características

- No accesible desde usuarios finales.
- Acceso limitado únicamente desde servidores autorizados.
- Segmento protegido mediante reglas estrictas de firewall.

---

# 4. Descripción de Componentes y Roles

## 4.1 Nodo de Tráfico y Alta Disponibilidad

### Servicios Utilizados

- NGINX
- Keepalived

### Función

Actúa como puerta de enlace principal del sistema.

Los dos balanceadores comparten una IP Virtual:

- Balanceador Maestro.
- Balanceador Esclavo.

En caso de fallo del nodo maestro, Keepalived transfiere automáticamente la IP virtual al nodo secundario, permitiendo continuidad del servicio sin interrupciones.

### Características de Seguridad

- Terminación SSL/TLS.
- Políticas HSTS.
- Redirección HTTP → HTTPS.
- Restricción de protocolos inseguros.

---

## 4.2 Granja de Servidores Web

### Servicios Utilizados

- Node.js / PHP
- PM2

### Función

Procesar la lógica de votación y atender solicitudes de usuarios.

### Características

- Arquitectura Activo-Activo.
- Balanceo de carga.
- Escalabilidad horizontal.
- Alta disponibilidad.

### Beneficios

- Distribución de carga.
- Mantenimiento sin interrupción del servicio.
- Redundancia ante fallos.

---

## 4.3 Servidor de Base de Datos

### Servicio Utilizado

- MariaDB

### Función

Almacenar los votos y datos críticos del sistema.

### Medidas de Seguridad

- `bind-address` configurado únicamente para red interna.
- Restricción de conexiones por IP.
- Firewall con acceso exclusivo desde servidores web.
- Usuarios con privilegios mínimos.

### Puerto Permitido

| Servicio | Puerto |
|---|---|
| MariaDB | 3306 |

---

## 4.4 Nodo de Auditoría y Monitoreo

### Servicios Utilizados

- Grafana
- Scripts Bash
- Logs del sistema

### Función

Supervisar continuamente:

- Integridad de los votos.
- Actividad sospechosa.
- Estado de servidores.
- Disponibilidad de servicios.

### Características

- Monitoreo en tiempo real.
- Generación de alertas.
- Verificación de integridad mediante hashes.
- Registro de auditoría centralizado.

---

# 5. Estrategia de Seguridad y Hardening

La infraestructura fue fortalecida mediante múltiples capas de seguridad.

---

## 5.1 Hardening SSH

### Medidas Aplicadas

- Deshabilitación del acceso root.
- Cambio del puerto SSH por defecto.
- Uso exclusivo de usuarios autorizados.
- Restricción mediante claves SSH.

### Beneficios

- Reducción de ataques automatizados.
- Mayor control de accesos administrativos.

---

## 5.2 Firewall y Control de Acceso

### Herramienta

- UFW / IPTables

### Política General

```bash
Default Policy: DROP
```
## 5. Seguridad de Red y Servidores

### 5.2 Puertos Permitidos

| Servicio | Puerto | Notas |
| :--- | :--- | :--- |
| **HTTP** | 80 | Redirección a HTTPS |
| **HTTPS** | 443 | Tráfico cifrado |
| **SSH** | Personalizado | Acceso administrativo |
| **MariaDB** | 3306 | Solo IPs autorizadas |

### 5.3 Protección Proactiva
*   **Herramienta:** Fail2ban
*   **Función:** Monitorear intentos fallidos de autenticación y bloquear automáticamente IPs sospechosas.
*   **Configuración:** 
    *   Bloqueo tras 3 intentos fallidos.
    *   Monitoreo de: SSH, NGINX y Logs del sistema.

### 5.4 Cifrado y Seguridad Web
*   **Tecnologías:** TLS 1.2, TLS 1.3.
*   **Medidas Aplicadas:**
    *   Deshabilitación de TLS 1.0 y 1.1.
    *   Certificados SSL válidos y HSTS habilitado.
    *   Cifrado total de tráfico HTTPS.
*   **Beneficios:**
    *   Protección contra ataques MITM (Man-in-the-Middle).
    *   Confidencialidad de los votos e integridad de las comunicaciones.

---

## 6. Automatización y Recuperación

### 6.1 Sistema de Backups
*   **Herramienta:** Script Bash automatizado mediante `mysqldump`.
*   **Características:**
    *   Compresión automática y cifrado mediante **GPG**.
    *   Rotación semanal de backups.
    *   Ejecución programada vía **cron**.
*   **Beneficios:** Recuperación ante fallos y protección contra pérdida de datos críticos.

### 6.2 Auditoría de Integridad
*   **Función:** Comparar cantidad de votos en MariaDB vs. solicitudes en logs de NGINX.
*   **Objetivo:** Detectar alteraciones, inconsistencias o manipulación de datos.
*   **Métodos:** Uso de Hashes **SHA256** y verificación automática con scripts Bash.

---

## 7. Justificación de Alta Disponibilidad

La arquitectura implementa redundancia para garantizar la continuidad operativa:

1.  **Balanceadores de Carga (Activo - Pasivo):** Permite *failover* automático mediante **Keepalived**.
2.  **Servidores Web (Activo - Activo):** Distribución de carga, mayor rendimiento y continuidad ante fallos.
3.  **Base de Datos:** Acceso restringido, monitoreo continuo y backups automáticos.

---

## 9. Conclusiones
El proyecto implementa una infraestructura moderna para entornos críticos. La combinación de segmentación por **VLANs**, balanceo de carga, *hardening* de servidores y firewalls restrictivos garantiza un entorno seguro para un sistema de votación electrónica. La arquitectura es escalable para soportar mayor volumen de usuarios en el futuro.

---
### 10. Esquema General de Infraestructura
```text
          INTERNET

             |
     [ IP Virtual VIP ]
    -----------------------
    |                     |
[ Proxy Master ]    [ Proxy Backup ]

    | -----------+----------- |
    -----------------------

    |           |           |
[ APP-01 ]  [ APP-02 ]  [ MariaDB ]

    |           |           |
    [ Auditoría / Grafana ]
```
# 11. Estrategia de Respaldos y Recuperación

Con el objetivo de garantizar la continuidad operativa del sistema de votación electrónica y evitar pérdida de información crítica, se implementaron múltiples mecanismos de respaldo y recuperación ante desastres.

La estrategia contempla respaldos de infraestructura, bases de datos, configuraciones críticas y mecanismos de recuperación rápida.

---

# 12 Backup Completo de Máquinas Virtuales

Se realizaron respaldos completos de las máquinas virtuales utilizadas en la infraestructura mediante la copia de:

- Archivos `.vdi`
- Configuraciones `.vbox`
- Snapshots de VirtualBox
- Scripts y configuraciones internas

Los respaldos fueron almacenados en:

- Memorias USB externas
- Discos externos
- Equipos adicionales del grupo

## Objetivo

Permitir la recuperación total de la infraestructura ante:

- Fallos críticos
- Corrupción del sistema
- Eliminación accidental
- Daño de equipos

## Beneficios

- Recuperación rápida del entorno completo
- Portabilidad de la infraestructura
- Continuidad operativa

---
# 13 Replicación de Respaldos

Los respaldos fueron copiados a dispositivos y equipos adicionales para evitar un único punto de falla.

## Métodos Utilizados

- USB externos
- Discos externos
- Otra máquina virtual
- Transferencia mediante SCP
# Herramientas Utilizadas

- VirtualBox
- Ubuntu Server
- NGINX
- MariaDB
- PM2
- Grafana
- Prometheus
- Fail2ban
- OpenSSL
- GPG
- UFW
# Lecciones Aprendidas

- Importancia de la segmentación de red.
- Aplicación práctica de hardening Linux.
- Gestión de servicios distribuidos.
- Implementación de alta disponibilidad.
- Integración entre monitoreo y seguridad.
- Automatización de tareas críticas.