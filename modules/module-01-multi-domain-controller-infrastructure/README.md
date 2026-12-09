# Module 01 - Multi Domain Controller Infrastructure

## Objetivo del módulo

Implementar una infraestructura Active Directory con múltiples Domain Controllers para reducir el riesgo asociado a un Single Point of Failure (SPoF), mejorar la disponibilidad de los servicios de identidad y establecer una base sólida para futuras capacidades de administración, auditoría y hardening.

---

## Riesgo Identificado

La infraestructura actual depende de un único Domain Controller.

La indisponibilidad de este servidor puede afectar:

* Autenticación de usuarios.
* Resolución de nombres mediante DNS.
* Disponibilidad de Active Directory.
* Administración centralizada de identidades.
* Aplicación de políticas de dominio.

La incorporación de un Domain Controller adicional permitirá introducir mecanismos de redundancia y replicación para reducir este riesgo.

---

## Estado Inicial

### Situación Inicial

La organización dispone actualmente de una infraestructura Active Directory operativa basada en un único Domain Controller.

#### Infraestructura Existente

| Componente   | Valor                                         |
| ------------ | --------------------------------------------- |
| Hostname     | gabriel-dc01                                  |
| Dominio      | gabriel.local                                 |
| Dirección IP | 192.168.10.10                                 |
| Servicios    | Active Directory Domain Services (AD DS), DNS |

Antes de realizar modificaciones sobre la arquitectura, se efectuará una validación del estado de salud de la infraestructura existente.

---

## Architecture & Design

### Contexto del módulo

La organización simulada para este laboratorio representa una empresa mediana con múltiples áreas operativas que requieren una administración centralizada de identidades, autenticación y control de acceso a recursos corporativos.

A medida que la organización crece, la administración manual de usuarios, grupos y permisos se vuelve más compleja, incrementando el riesgo de errores operativos, inconsistencias de configuración y dificultades para aplicar controles de seguridad de forma uniforme.

Para resolver estos desafíos, se utiliza Active Directory Domain Services (AD DS) como plataforma central de identidad.

Debido a que los servicios de directorio son componentes críticos para las operaciones diarias de la organización, la infraestructura deberá evolucionar hacia un modelo que reduzca la dependencia de un único servidor.

---

### Technical Requirements

La infraestructura deberá proporcionar las siguientes capacidades:

#### Centralized Authentication

Permitir la autenticación centralizada de usuarios mediante Active Directory.

#### Centralized Authorization

Administrar permisos y acceso a recursos desde una ubicación centralizada.

#### DNS Integration

Integrar los servicios DNS con Active Directory para garantizar la correcta resolución de nombres.

#### Fault Tolerance

Reducir el impacto operativo ante la falla de un único Domain Controller.

#### Active Directory Replication

Mantener la consistencia de la información mediante replicación entre controladores de dominio.

#### Administrative Scalability

Proporcionar una base adecuada para futuras tareas de administración, delegación, auditoría y hardening.

---

### Forest Design

La infraestructura mantiene un modelo Single Forest y Single Domain.

#### Justificación Técnica

* Menor complejidad administrativa.
* Administración centralizada de identidades.
* Menor consumo de recursos asociados a replicación.
* Escalabilidad mediante Organizational Units (OUs).

---

### Naming Strategy

La infraestructura existente utiliza actualmente el dominio:

**gabriel.local**

#### Consideraciones

Si bien Microsoft recomienda actualmente el uso de dominios basados en nombres válidos y registrables, el objetivo de este laboratorio consiste en trabajar sobre una infraestructura ya desplegada y comprender escenarios habituales de administración, mantenimiento y expansión de Active Directory.

Por este motivo, el dominio existente será conservado durante el desarrollo del laboratorio.

---

### Domain Controller Strategy

La arquitectura evolucionará desde un único Domain Controller hacia una infraestructura compuesta por dos controladores de dominio.

#### DC01

Servidor actualmente operativo.

Aloja Active Directory y DNS.

Actúa como controlador principal de la infraestructura existente.

#### DC02

Fue incorporado como controlador de dominio adicional del dominio gabriel.local.

Su función será proporcionar redundancia, replicación y continuidad operativa ante la indisponibilidad de DC01.

#### Justificación

La incorporación de un segundo controlador de dominio elimina el Single Point of Failure existente y permite validar mecanismos reales de replicación, disponibilidad y recuperación.

---

### Network Architecture

La infraestructura opera dentro del segmento:

`192.168.10.0/24`

Todos los servidores críticos utilizan direccionamiento IP estático.

#### Infrastructure Hosts

| Hostname     | IP Address    | Estado    | Rol                          |
| ------------ | ------------- | --------- | ---------------------------- |
| GABRIEL-DC01 | 192.168.10.10 | Operativo | Domain Controller            |
| GABRIEL-DC02 | 192.168.10.20 | Operativo | Additional Domain Controller |

#### Justificación

La utilización de direcciones IP estáticas garantiza estabilidad operativa para Active Directory, DNS y los mecanismos de replicación.

---

### DNS Strategy

Los servicios DNS se encuentran integrados con Active Directory.

La resolución de nombres constituye un componente fundamental para:

* Autenticación.
* Localización de Domain Controllers.
* Replicación.
* Aplicación de políticas de dominio.

Durante la implementación del segundo Domain Controller se validará la replicación de las zonas DNS integradas en Active Directory.

---

## Implementación

### Fase 1 - Health Assessment de la Infraestructura Existente

Antes de incorporar un nuevo Domain Controller se realizará una evaluación del estado actual de Active Directory.

#### Objetivos

* Verificar el estado operativo del Domain Controller existente.
* Validar el funcionamiento de DNS.
* Confirmar la disponibilidad de Active Directory.
* Detectar posibles errores antes de introducir replicación.

---

### Validaciones Ejecutadas
Se realizó una evaluación del estado operativo del Domain Controller existente utilizando herramientas de diagnóstico nativas de Active Directory.
```powershell
dcdiag
dcdiag /test:dns
```

### Resultados Obtenidos

| Validación     | Resultado |
| -------------- | --------- |
| Advertising    | Passed    |
| SysVolCheck    | Passed    |
| NetLogons      | Passed    |
| Services       | Passed    |
| Replications   | Passed    |
| RidManager     | Passed    |
| MachineAccount | Passed    |
| DNS            | Passed    |

### Observaciones

Se identificaron advertencias relacionadas con configuraciones de seguridad LDAP y eventos históricos del sistema. No se detectaron errores críticos que afecten la operación actual de Active Directory, DNS o SYSVOL.

### Conclusión de la Validación

La infraestructura existente se encuentra operativa y apta para continuar con la incorporación de un segundo Domain Controller.


---

### Fase 2 - Incorporación de un Domain Controller Adicional

## Objetivo de la Fase
Con la infraestructura inicial validada, se procedió a incorporar un segundo controlador de dominio al bosque existente con el objetivo de eliminar el Single Point of Failure (SPoF) y proporcionar redundancia para los servicios de identidad.


#### Actividades Realizadas

* Creación de una segunda máquina virtual con Windows Server 2022.
* Configuración del hostname `GABRIEL-DC02`.
* Configuración de direccionamiento IP estático (`192.168.10.20`).
* Configuración del servicio DNS apuntando inicialmente al controlador de dominio existente.
* Instalación del rol **Active Directory Domain Services (AD DS)**.
* Promoción del servidor como controlador de dominio adicional del dominio `gabriel.local`.
* Replicación inicial de la base de datos de Active Directory.

---

## Validación de la Infraestructura

Una vez finalizada la promoción de `GABRIEL-DC02`, se realizaron diferentes verificaciones para confirmar el correcto funcionamiento de la infraestructura de Active Directory.

### Verificación de Replicación

Se comprobó el estado de la replicación entre ambos Domain Controllers mediante la herramienta nativa de Active Directory.

```powershell
repadmin /showrepl
```

### Evidencias
![01-dc02-domain-properties](assets/01-dc02-domain-properties.png)

### Resultado

La replicación entre `GABRIEL-DC01` y `GABRIEL-DC02` finalizó correctamente en todas las particiones del directorio.

Estado observado:

* Successful

---

### Verificación del Estado del Controlador de Dominio

Se ejecutó nuevamente la herramienta de diagnóstico de Active Directory.

```powershell
dcdiag
```

### Resultado

Se verificó correctamente el funcionamiento de los componentes principales del controlador de dominio.

| Validación     | Resultado |
| -------------- | --------- |
| Advertising    | Passed    |
| SysVolCheck    | Passed    |
| NetLogons      | Passed    |
| Services       | Passed    |
| Replications   | Passed    |
| MachineAccount | Passed    |
| RidManager     | Passed    |

### Observaciones

Durante la validación se detectó una advertencia temporal asociada a eventos recientes de DFS Replication posteriores a la promoción del controlador de dominio.

No se identificaron problemas que afectaran la replicación, la disponibilidad de SYSVOL o el funcionamiento general de Active Directory.

---

### Validación de Alta Disponibilidad

Como prueba funcional de la nueva arquitectura, se apagó completamente el controlador de dominio principal (`GABRIEL-DC01`) para verificar la continuidad operativa de los servicios.

Posteriormente se ejecutaron las siguientes consultas desde `GABRIEL-DC02`.

```powershell
Get-ADDomainController -Filter *

Get-ADUser Administrator
```

### Resultado

`GABRIEL-DC02` continuó proporcionando correctamente los servicios de autenticación y directorio, confirmando que la infraestructura puede operar aun cuando uno de los controladores de dominio no se encuentra disponible.

---

## Conclusión

La infraestructura evolucionó exitosamente desde un modelo basado en un único Domain Controller hacia una arquitectura con múltiples controladores de dominio.

La incorporación de `GABRIEL-DC02` permitió implementar replicación de Active Directory, redundancia para los servicios críticos de identidad y eliminar el Single Point of Failure (SPoF) presente en la infraestructura inicial.

Las validaciones realizadas confirmaron el correcto funcionamiento de la replicación entre controladores de dominio y demostraron que el entorno mantiene la disponibilidad de los servicios incluso ante la indisponibilidad de uno de los servidores.

Con esta implementación finalizada, la infraestructura queda preparada para avanzar hacia escenarios más avanzados de administración, replicación, diseño lógico y seguridad de Active Directory.