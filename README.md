# Enterprise Identity & Access Management Lab

## Descripción

Enterprise Identity & Access Management Lab es un laboratorio práctico enfocado en la implementación, administración y documentación de infraestructuras basadas en Active Directory sobre Windows Server.

El proyecto documenta de forma progresiva los principales componentes de una infraestructura de identidad empresarial, incluyendo controladores de dominio, replicación, Group Policy, roles FSMO, DNS y procedimientos de recuperación ante desastres.

Cada módulo combina fundamentos técnicos, implementación, validación y documentación con el objetivo de analizar el funcionamiento de cada servicio y justificar las decisiones adoptadas durante su configuración.

---

## Objetivos

* Implementar y administrar una infraestructura basada en Active Directory Domain Services.
* Analizar la arquitectura y funcionamiento de los principales servicios de identidad en entornos Windows.
* Implementar configuraciones siguiendo buenas prácticas administrativas y principios de seguridad.
* Validar el comportamiento de los servicios mediante pruebas técnicas controladas.
* Documentar cada implementación de forma clara, reproducible y técnicamente fundamentada.
* Aplicar procedimientos de Backup, Recovery y Hardening sobre componentes críticos de Active Directory.

---

## Tecnologías utilizadas

| Componente | Tecnología |
|------------|------------|
| Sistema Operativo | Windows Server |
| Servicios de Directorio | Active Directory Domain Services (AD DS) |
| Resolución de nombres | DNS |
| Administración de directivas | Group Policy |
| Replicación | Active Directory Sites and Services |
| Backup y Recovery | Windows Server Backup |
| Administración | PowerShell |
| Monitoreo | Windows Event Viewer |



---

## Módulos del laboratorio

| Módulo | Contenido |
|---------|-----------|
| Module 01 | Multi-Domain Controller Infrastructure |
| Module 02 | Active Directory Sites and Services |
| Module 03 | Enterprise Group Policy Management |
| Module 04 | Active Directory FSMO Roles Administration |
| Module 05 | Enterprise DNS Architecture |
| Module 06 | Active Directory Disaster Recovery |


---

## Estructura del repositorio

```text
enterprise-identity-access-management-lab/
│
├── README.md
│
└── modules/
    ├── module-01-multi-domain-controller-infrastructure/
    ├── module-02-active-directory-sites-and-services/
    ├── module-03-enterprise-group-policy-management/
    ├── module-04-active-directory-fsmo-roles-administration/
    ├── module-05-enterprise-dns-architecture/
    └── module-06-active-directory-disaster-recovery/
```

---

## Metodología de documentación

Todos los módulos siguen una estructura de documentación común que incluye:

- Objetivos de la implementación.
- Arquitectura y fundamentos técnicos.
- Procedimiento de implementación.
- Validación de resultados.
- Evidencias técnicas.
- Análisis de funcionamiento.
- Conclusiones y lecciones aprendidas.

Esta metodología busca que cada implementación no solo documente la configuración aplicada, sino también el funcionamiento de la tecnología y la justificación de las decisiones adoptadas durante el proceso.

---

## Alcance del proyecto

Este laboratorio documenta la implementación y administración de una infraestructura de Active Directory desde una perspectiva técnica y progresiva.

Cada módulo desarrolla un área específica del entorno, analizando su funcionamiento y su relación con los demás servicios que conforman la infraestructura.

El objetivo es mantener una documentación consistente que pueda utilizarse como material de consulta, referencia técnica y base para futuras implementaciones relacionadas con identidad y administración de infraestructura Windows.