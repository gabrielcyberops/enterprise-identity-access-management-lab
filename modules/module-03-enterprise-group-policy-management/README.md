# Module 03 - Enterprise Group Policy Management

## Objetivo del módulo

Diseñar, implementar y administrar una infraestructura de Group Policy orientada a entornos empresariales, aplicando una línea base de configuración y seguridad sobre Active Directory mediante Group Policy Objects (GPO).

El objetivo de este módulo es comprender cómo las organizaciones utilizan Group Policy para administrar de forma centralizada usuarios, equipos y servidores, aplicando configuraciones consistentes, reduciendo tareas administrativas y estableciendo controles de seguridad comunes para todo el dominio.

Durante este módulo se implementarán políticas corporativas, se validará su procesamiento sobre equipos cliente y se estudiarán las herramientas utilizadas para administrar, filtrar y verificar la aplicación de las GPO.

---
## Contexto del módulo

La infraestructura ya dispone de múltiples Controladores de Dominio, servicios de DNS redundantes y una topología Multi-Site preparada para escenarios de crecimiento.

Sin embargo, la administración de usuarios y equipos continúa dependiendo de configuraciones individuales sobre cada sistema, generando diferencias entre estaciones de trabajo y aumentando el esfuerzo administrativo.

Para resolver este escenario se implementará una estrategia centralizada de administración mediante Group Policy, permitiendo aplicar configuraciones de forma consistente sobre equipos y usuarios del dominio, además de establecer una línea base de seguridad preparada para futuros módulos del laboratorio.

---

## Arquitectura de Administración

La administración de Group Policy fue organizada utilizando una estructura jerárquica de Organizational Units (OU), permitiendo separar usuarios, equipos, servidores, grupos y cuentas administrativas según su función dentro del dominio.

Sobre esta estructura se implementarán Group Policy Objects (GPO) con distintos alcances, facilitando la administración centralizada de configuraciones corporativas y la aplicación de políticas específicas según el tipo de objeto administrado.

La infraestructura utilizada durante este módulo está compuesta por:

| Host / Equipo | Rol / Tipo de Equipo | Función en la Infraestructura |
|:---|:---|:---|
| **GABRIEL-DC01** | Domain Controller | Controlador de Dominio principal |
| **GABRIEL-DC02** | Domain Controller | Controlador de Dominio adicional |
| **CLIENT01** | (Windows 11 Pro) | Estación de trabajo cliente unida al dominio |
| **GABRIEL-SRV-01** | (Ubuntu Server) | Servidor integrado al dominio mediante Active Directory |

Esta arquitectura permite validar el procesamiento de Group Policy sobre distintos tipos de equipos manteniendo una infraestructura similar a la utilizada en entornos empresariales.

---
## Objetivos Técnicos

Al finalizar este módulo la infraestructura deberá ser capaz de:

- Administrar usuarios y equipos mediante una estructura organizada de Organizational Units.
- Implementar y administrar Group Policy Objects (GPO) utilizando buenas prácticas.
- Comprender el procesamiento de las políticas de grupo.
- Aplicar una línea base de seguridad común para el dominio.
- Validar el procesamiento de las GPO utilizando herramientas nativas de Windows Server.
- Administrar el alcance de las políticas mediante Security Filtering y WMI Filtering.
- Comprender las herramientas de administración y simulación disponibles en Group Policy Management.
- Preparar la infraestructura para futuras tareas de administración y hardening.

---

# Fase 1 - Enterprise Organizational Design

## Objetivo de la Fase

Diseñar una estructura de Organizational Units (OU) que permita administrar usuarios, equipos, servidores y cuentas administrativas de forma organizada, facilitando la aplicación de Group Policy y el crecimiento de la infraestructura.

Antes de implementar políticas de grupo fue necesario reorganizar Active Directory utilizando una estructura lógica preparada para administrar distintos tipos de objetos de manera independiente.

---

## Implementación 01 - Organizational Unit Design

### Objetivo de la implementación

Las Organizational Units (OU) permiten organizar los objetos de Active Directory de forma lógica y representan el principal punto de aplicación de Group Policy.

Una estructura bien diseñada facilita la administración del dominio, simplifica la delegación de tareas administrativas y permite aplicar políticas diferentes según el tipo de usuario o de equipo.

---

### Riesgo mitigado

Mantener todos los usuarios, equipos y servidores dentro de los contenedores predeterminados de Active Directory dificulta la administración y limita la aplicación organizada de Group Policy.

Una estructura basada en Organizational Units reduce este problema al separar los distintos tipos de objetos según su función dentro del dominio.

---

### Justificación de la implementación

En un entorno empresarial es habitual administrar usuarios, estaciones de trabajo, servidores y cuentas administrativas de forma independiente.

Esto permite aplicar políticas específicas a cada conjunto de objetos sin afectar al resto de la infraestructura y facilita el mantenimiento del dominio a medida que la organización crece.

---

### Diseño de la implementación

La estructura existente fue reorganizada para representar una organización corporativa.

Durante esta fase se creó la OU `Corporate` como punto central de administración y se definieron Organizational Units específicas para separar usuarios, grupos, servidores, estaciones de trabajo, cuentas administrativas y futuras cuentas de servicio.

La OU `Domain Controllers` se mantuvo sin modificaciones siguiendo las recomendaciones de Microsoft, ya que contiene políticas específicas para los Controladores de Dominio.

---

### Configuración aplicada

Durante la reorganización de Active Directory se realizaron las siguientes tareas:

- Creación de la OU `Corporate`.
- Creación de la OU `Admin Accounts`.
- Creación de la OU `Users`.
- Creación de las OU `HR`, `Finance` e `IT`.
- Creación de la OU `Groups`.
- Creación de la OU `Servers`.
- Creación de la OU `Service Accounts`.
- Creación de la OU `Workstations`.
- Reubicación de `CLIENT01` dentro de `Corporate\Workstations`.
- Reubicación de `GABRIEL-SRV-01` dentro de `Corporate\Servers`.

---

### Validación

Se verificó que la nueva estructura organizacional estuviera correctamente creada mediante **Active Directory Users and Computers**, comprobando:

- La creación de todas las Organizational Units.
- La ubicación correcta de usuarios, equipos y servidores.
- La permanencia de la OU `Domain Controllers` sin modificaciones.

---

### Resultado obtenido

La infraestructura quedó preparada para administrar Group Policy de forma organizada, permitiendo aplicar políticas específicas según el tipo de objeto administrado y estableciendo una base sólida para las siguientes fases del módulo.

---

# Fase 2 - Group Policy Fundamentals

## Objetivo de la Fase

Comprender el funcionamiento de Group Policy dentro de Active Directory mediante la creación de la primera Group Policy Object (GPO), su vinculación a una Organizational Unit y la validación de su procesamiento sobre un equipo cliente unido al dominio.

Antes de implementar políticas de seguridad específicas fue necesario verificar que la infraestructura de Group Policy funcionara correctamente y que las configuraciones pudieran distribuirse de forma centralizada.

---

## Implementación 01 - Corporate Baseline GPO

### Objetivo de la implementación

Una Group Policy Object (GPO) permite administrar de forma centralizada la configuración de usuarios y equipos dentro de un dominio de Active Directory.

Las GPO pueden vincularse a Sites, Domains u Organizational Units (OU), permitiendo que las configuraciones se apliquen únicamente a los objetos que se encuentren dentro de su alcance.

Durante esta implementación se creó la primera política del laboratorio con el objetivo de comprender el ciclo completo de procesamiento de Group Policy antes de comenzar a implementar configuraciones de seguridad más avanzadas.

---

### Riesgo mitigado

Aplicar configuraciones manualmente sobre cada estación de trabajo genera diferencias entre equipos, incrementa el esfuerzo administrativo y dificulta mantener una configuración dentro del dominio.

Group Policy permite centralizar esta administración y que las configuraciones definidas por la organización sean aplicadas de forma uniforme sobre los equipos correspondientes.

---

### Justificación de la implementación

En un entorno empresarial resulta habitual definir una línea base de configuración común para todas las estaciones de trabajo.

Este enfoque permite distribuir configuraciones corporativas desde Active Directory, reducir tareas administrativas y asegurar que todos los equipos reciban las mismas políticas sin necesidad de configurarlos individualmente.

---

### Diseño de la implementación

Se creó la GPO **BL-Corporate-Base** como primera política del laboratorio.

Esta GPO fue vinculada únicamente a la Organizational Unit **Corporate\Workstations**, permitiendo limitar su alcance exclusivamente a las estaciones de trabajo administradas por el dominio.

Como equipo de validación se utilizó **CLIENT01**, previamente unido al dominio **gabriel.local** y ubicado dentro de la OU correspondiente.

La primera configuración implementada consistió en un mensaje corporativo mostrado antes del inicio de sesión de Windows, utilizado como evidencia para comprobar el correcto procesamiento de Group Policy.

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Creación de la GPO **BL-Corporate-Base**.
- Configuración del mensaje corporativo previo al inicio de sesión.
- Vinculación de la GPO a la OU **Corporate\Workstations**.
- Incorporación del equipo **CLIENT01** al dominio **gabriel.local**.
- Reubicación de **CLIENT01** dentro de la OU **Corporate\Workstations**.
- Actualización de políticas sobre el equipo cliente.
- Verificación del procesamiento de Group Policy.

---

### Validación

La implementación fue validada utilizando herramientas nativas de Windows.

### Herramientas utilizadas

- `gpupdate /force`
- `gpresult`
- Group Policy Results Wizard

### Validaciones realizadas

| Validación | Resultado |
|------------|-----------|
| Creación de la GPO | Correcto |
| Vinculación a la OU Workstations | Correcta |
| CLIENT01 unido al dominio | Correcto |
| Procesamiento de Group Policy | Correcto |
| Aplicación de la GPO sobre CLIENT01 | Correcta |
| Visualización del mensaje corporativo antes del inicio de sesión | Correcta |

---

### Evidencias

![01-gpo-corporate-base-link](assets/01-gpo-corporate-base-link.png)
![02-logon-banner-client01](assets/02-logon-banner-client01.png)

---

### Resultado obtenido

La infraestructura de Group Policy quedó validada correctamente.

Se comprobó que Active Directory distribuye las políticas definidas mediante GPO hacia los equipos cliente que pertenecen a la Organizational Unit correspondiente.

Esta implementación confirmó el correcto funcionamiento del procesamiento de Group Policy y estableció la base necesaria para comenzar a aplicar políticas de seguridad durante las siguientes fases del módulo.

---

# Fase 3 - Enterprise Security Baseline

## Objetivo de la Fase

Implementar una línea base de seguridad para el dominio mediante políticas orientadas a fortalecer el proceso de autenticación y proteger las estaciones de trabajo administradas por Active Directory.

Una vez validado el funcionamiento de Group Policy, el siguiente paso consiste en comenzar a definir configuraciones de seguridad comunes para toda la organización.

Durante esta fase se implementarán políticas utilizadas habitualmente en entornos empresariales con el objetivo de reducir riesgos relacionados con la autenticación, el acceso a los equipos y la protección del sistema operativo.

Las configuraciones seleccionadas representan una línea base de seguridad inicial y servirán como fundamento para las siguientes fases de endurecimiento (Hardening) del laboratorio.

## Implementación 01 - Domain Password Policy

### Objetivo de la implementación

La Domain Password Policy define los requisitos mínimos que deben cumplir las contraseñas de los usuarios del dominio.

Esta política forma parte de las políticas de seguridad de Active Directory y se aplica a todas las cuentas del dominio. Permite establecer la longitud mínima de las contraseñas, su complejidad, el tiempo máximo de validez y el historial de contraseñas utilizadas.

En este laboratorio la configuración se realizó sobre la **Default Domain Policy**, ya que la política de contraseñas clásica de Active Directory se administra tradicionalmente desde esta GPO y afecta a todo el dominio.

---

### Riesgo mitigado

Permitir que los usuarios utilicen contraseñas débiles, demasiado cortas o reutilizadas aumenta el riesgo de accesos no autorizados y facilita ataques como fuerza bruta o el uso de credenciales previamente comprometidas.

Definir una política de contraseñas común ayuda a establecer un nivel mínimo de seguridad para todas las cuentas del dominio y reduce la probabilidad de que credenciales poco seguras comprometan la infraestructura.

---

### Diseño de la implementación

Para este laboratorio se decidió utilizar la **Default Domain Policy** en lugar de crear una GPO independiente.

Esta decisión sigue el funcionamiento tradicional de Active Directory, donde la política clásica de contraseñas del dominio se administra desde la GPO predeterminada vinculada al dominio.

El objetivo de esta implementación fue establecer una línea base de autenticación común antes de comenzar a aplicar políticas de seguridad adicionales sobre las estaciones de trabajo.

---

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Apertura de la **Default Domain Policy** mediante Group Policy Management.
- Acceso a la configuración de **Password Policy**.
- Modificación de los parámetros de seguridad definidos para el dominio.
- Aplicación de la nueva configuración sobre Active Directory.
- Replicación de la política entre los Controladores de Dominio.

---

### Configuración aplicada

| Configuración | Valor configurado | Justificación |
|-------------------------------|-----------------|--------------------------------------------------------------|
| Enforce password history | 5 | Evita la reutilización inmediata de contraseñas. |
| Maximum password age | 90 días | Favorece la renovación periódica de las credenciales. |
| Minimum password age | 0 días | Permite cambiar una contraseña inmediatamente durante el laboratorio. En un entorno productivo podría utilizarse un valor mayor. |
| Minimum password length | 14 caracteres | Reduce el riesgo de contraseñas débiles y aumenta la dificultad de ataques de fuerza bruta. |
| Password must meet complexity requirements | Enabled | Obliga a utilizar contraseñas con mayor nivel de complejidad. |
| Store passwords using reversible encryption | Disabled | Evita almacenar contraseñas utilizando un método menos seguro salvo que una aplicación heredada lo requiera. |

---

### Validación

La implementación fue validada comprobando que la política quedara configurada correctamente dentro de la **Default Domain Policy** y que los valores definidos fueran visibles desde Group Policy Management.

También se verificó que la infraestructura de Active Directory replicara correctamente la configuración entre ambos Domain Controllers.

---

### Resultado obtenido

El dominio dispone ahora de una política de contraseñas común para todas las cuentas administradas por Active Directory.

Esta implementación establece una línea base de autenticación sobre la que se construirán las siguientes políticas de seguridad del laboratorio, comenzando por la configuración de **Account Lockout Policy**.

---

## Implementación 02 - Account Lockout Policy

### Objetivo de la implementación
Objetivo limitar la cantidad de intentos de autenticación permitidos antes de bloquear temporalmente una cuenta, reduciendo la posibilidad de que un atacante adivine una contraseña mediante intentos repetitivos.

La Account Lockout Policy define el comportamiento que debe seguir Active Directory cuando un usuario introduce una contraseña incorrecta varias veces de forma consecutiva.

Al igual que la Domain Password Policy, esta configuración forma parte de las políticas de seguridad del dominio y fue implementada sobre la **Default Domain Policy**, ya que afecta a todas las cuentas administradas por Active Directory.

---

### Riesgo mitigado

Permitir intentos ilimitados de inicio de sesión facilita ataques de fuerza bruta y otras técnicas utilizadas para descubrir credenciales válidas.

Una política de bloqueo de cuentas reduce este riesgo al limitar la cantidad de intentos consecutivos permitidos y obliga a esperar un período determinado antes de volver a intentar la autenticación.

---

### Diseño de la implementación

Para este laboratorio se decidió implementar la política de bloqueo de cuentas utilizando la **Default Domain Policy**, siguiendo el funcionamiento tradicional de Active Directory para las políticas de autenticación del dominio.

Se configuró un umbral de cinco intentos fallidos antes de bloquear la cuenta temporalmente. Además, se habilitó el bloqueo de la cuenta integrada **Administrator**, aprovechando una característica disponible en versiones recientes de Windows Server que mejora la protección de una de las cuentas más sensibles del dominio.

El objetivo fue representar una configuración equilibrada entre seguridad y usabilidad, similar a la que podría encontrarse en una organización de tamaño pequeño o mediano.

---

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Apertura de la **Default Domain Policy** mediante **Group Policy Management**.
- Acceso a la sección **Account Lockout Policy**.
- Configuración del umbral de bloqueo de cuentas.
- Configuración de la duración del bloqueo.
- Configuración del reinicio del contador de intentos fallidos.
- Habilitación del bloqueo para la cuenta integrada **Administrator**.
- Aplicación de la política sobre el dominio.

---

### Configuración aplicada

| Configuración | Valor configurado | Justificación |
|-------------------------------|-----------------|--------------------------------------------------------------|
| Account lockout threshold | 5 intentos | Limita la cantidad de intentos consecutivos permitidos antes de bloquear una cuenta. |
| Account lockout duration | 30 minutos | Mantiene la cuenta bloqueada temporalmente para dificultar ataques automatizados. |
| Reset account lockout counter after | 30 minutos | Reinicia el contador de intentos fallidos una vez transcurrido el tiempo configurado. |
| Allow Administrator account lockout | Enabled | Permite que la cuenta integrada **Administrator** también quede protegida por la política de bloqueo. |
---

### Validación

La implementación fue validada comprobando que los parámetros configurados quedaran correctamente configurados dentro de la **Default Domain Policy**.

También se verificó que la infraestructura replicara correctamente la configuración entre ambos Domain Controllers, garantizando que la política se aplicara de forma consistente en todo el dominio.

---

### Resultado obtenido

El dominio dispone ahora de una política de bloqueo de cuentas que complementa la Domain Password Policy implementada anteriormente.

Con esta configuración se limita la cantidad de intentos consecutivos de autenticación permitidos, reduciendo el riesgo de ataques de fuerza bruta y fortaleciendo la línea base de seguridad definida para el dominio.

## Implementación 03 - Windows Defender

### Objetivo de la implementación

El objetivo de esta implementación es establecer una capa base de protección sobre el equipo usando Microsoft Defender Antivirus,verificando y configurando la protección necesaria para reducir la exposicion frente a malware y otras amenazas que puedan comprometer el sistema.

En esta primera implementación se configuró la protección en tiempo real (Real-Time Protection), considerada una de las funciones más importantes de Microsoft Defender, ya que permite supervisar continuamente la actividad del sistema y actuar de forma inmediata cuando se detecta un comportamiento sospechoso.

---

### Riesgo mitigado

Mantener una protección únicamente basada en análisis manuales o depender de la intervención del usuario aumenta el riesgo de que archivos maliciosos sean ejecutados antes de ser detectados.

La protección en tiempo real reduce este riesgo al inspeccionar continuamente archivos, procesos y scripts durante su ejecución, permitiendo bloquear amenazas antes de que comprometan el sistema.

---

### Diseño de la implementación

Para esta implementación se creó una nueva Group Policy Object denominada **BL-Workstation-Security**, destinada exclusivamente a administrar la configuración de seguridad de las estaciones de trabajo del dominio.

La GPO fue vinculada a la Organizational Unit **Corporate\Workstations**, permitiendo que únicamente los equipos cliente reciban estas configuraciones, sin afectar a los Controladores de Dominio ni a otros servidores de la infraestructura.

Durante esta primera etapa se implementó únicamente la línea base correspondiente a **Real-Time Protection**, dejando el resto de las funcionalidades de Microsoft Defender para las siguientes implementaciones del módulo.

---

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Creación de la GPO **BL-Workstation-Security**.
- Vinculación de la GPO a la OU **Corporate\Workstations**.
- Acceso a **Microsoft Defender Antivirus > Real-time Protection**.
- Habilitación de las principales configuraciones de protección en tiempo real.
- Actualización de las políticas sobre **CLIENT01** mediante `gpupdate /force`.

---

### Configuración aplicada

| Configuración | Estado | Justificación |
|-------------------------------|---------|--------------------------------------------------------------|
| Turn on behavior monitoring | Enabled | Permite detectar comportamientos sospechosos durante la ejecución de procesos. |
| Scan all downloaded files and attachments | Enabled | Analiza archivos descargados antes de que puedan ejecutarse. |
| Monitor file and program activity on your computer | Enabled | Supervisa continuamente la actividad del sistema. |
| Turn on process scanning whenever real-time protection is enabled | Enabled | Amplía la inspección de procesos activos mientras la protección en tiempo real permanece habilitada. |
| Turn on script scanning | Enabled | Permite inspeccionar scripts antes de su ejecución para reducir el riesgo de código malicioso. |

---

### Validación

La implementación fue validada utilizando herramientas nativas de Windows.

#### Herramientas utilizadas

- `gpupdate /force`
- `gpresult /r /scope computer`
- Group Policy Results Wizard

#### Validaciones realizadas

| Validación | Resultado |
|------------|-----------|
| Creación de la GPO | Correcta |
| Vinculación a la OU Workstations | Correcta |
| Aplicación sobre CLIENT01 | Correcta |
| Procesamiento de Group Policy | Correcto |
| GPO **BL-Workstation-Security** aplicada correctamente | Correcto |

---

### Evidencias

Resultado de `gpresult /r /scope computer` mostrando la aplicación de las GPO **BL-Corporate-Base**, **BL-Workstation-Security** y **Default Domain Policy** sobre **CLIENT01**.


![03-gpo-bl-workstation-security-validation](assets/03-gpo-bl-workstation-security-validation.png)

---

### Resultado obtenido

Se implementó la primera línea base de seguridad para Microsoft Defender Antivirus mediante Group Policy.

Las estaciones de trabajo del dominio cuentan ahora con una configuración común de protección en tiempo real administrada centralmente desde Active Directory, estableciendo una base sólida para continuar con la configuración de las restantes funcionalidades de Microsoft Defender en las siguientes implementaciones.

---

### Etapa 2 - Microsoft Active Protection Service (MAPS)

#### Objetivo

El objetivo de esta implementación es incorporar las capacidades de inteligencia en la nube de Microsoft Defender Antivirus para mejorar la detección de amenazas que puedan no estar identificadas mediante las capacidades de detección locales del antivirus.

Cuando Defender encuentra un archivo o comportamiento sospechoso puede consultar los servicios de inteligencia de Microsoft para obtener información adicional y determinar con mayor rapidez si representa un riesgo para el equipo.

De esta manera, esta etapa complementa la protección local implementada anteriormente, incorporando una capa adicional de análisis y detección basada en inteligencia de amenazas, con el objetivo de mejorar la capacidad de respuesta frente a amenazas nuevas o desconocidas.

---

#### Riesgo mitigado

Depender únicamente de las firmas almacenadas localmente puede retrasar la detección de amenazas recientes o poco frecuentes.

La integración con MAPS permite utilizar inteligencia basada en la nube para identificar comportamientos sospechosos con mayor rapidez y mejorar la capacidad de respuesta frente a malware desconocido.

---

#### Implementación

Durante esta etapa se realizaron las siguientes tareas:

- Acceso a **Microsoft Defender Antivirus > MAPS** dentro de la GPO **BL-Workstation-Security**.
- Habilitación de la participación en **Microsoft MAPS** utilizando el modo **Advanced MAPS**.
- Habilitación de **Block at First Sight**.
- Configuración del envío automático de muestras seguras para análisis adicional.
- Actualización de las políticas mediante `gpupdate /force`.

---

#### Configuración aplicada

| Configuración | Estado | Justificación |
|-------------------------------|---------|--------------------------------------------------------------|
| Join Microsoft MAPS | Enabled (Advanced MAPS) | Permite que Microsoft Defender utilice los servicios de inteligencia en la nube de Microsoft. |
| Configure Block at First Sight | Enabled | Mejora la detección de amenazas nuevas antes de que existan firmas locales. |
| Send file samples when further analysis is required | Send safe samples automatically | Permite enviar automáticamente muestras consideradas seguras cuando Microsoft requiere información adicional para mejorar la detección. |

---

#### Validación

La implementación fue validada utilizando herramientas nativas de Windows.

##### Herramientas utilizadas

- `gpupdate /force`
- `gpresult /r /scope computer`
- Windows Security
- Event Viewer

##### Validaciones realizadas

| Validación | Resultado |
|------------|-----------|
| Aplicación de la GPO BL-Workstation-Security | Correcta |
| Procesamiento de Group Policy | Correcto |
| Microsoft Defender operativo | Correcto |
| Registro de actividad de Defender en Event Viewer | Correcto |

Durante la validación también se comprobó que Microsoft Defender registrara eventos relacionados con MAPS dentro de **Event Viewer**.

Debido a que la infraestructura del laboratorio utiliza una red **Host-Only**, las funcionalidades que requieren comunicación con los servicios en la nube de Microsoft pueden no completarse correctamente. Sin embargo, esto no afecta la aplicación de la Group Policy ni la configuración de Microsoft Defender sobre las estaciones de trabajo del dominio.

---

## Etapa 3 - Security Intelligence Updates

### Objetivo

Garantizar que Microsoft Defender Antivirus mantenga sus definiciones de seguridad actualizadas, permitiendo detectar amenazas conocidas mediante las firmas más recientes distribuidas por Microsoft.

Estas actualizaciones incorporan información sobre nuevas amenazas descubiertas por Microsoft y permiten que el antivirus mejore continuamente su capacidad de detección.

Dentro de esta etapa, se busca configurar y validar el comportamiento de las actualizaciones de inteligencia de seguridad, incluyendo su disponibilidad cuando el equipo se encuentra funcionando con batería.

---

### Decisiones de diseño

Durante esta etapa se evaluaron otras políticas disponibles dentro de **Security Intelligence Updates**.

Sin embargo, se decidió mantenerlas con su configuración predeterminada (`Not Configured`), ya que no son necesarias para el alcance definido para este laboratorio.

Esta decisión permite mantener una línea base sencilla y alineada con la infraestructura implementada.

---

### Implementación

Durante esta etapa se realizaron las siguientes tareas:

- Acceso a la sección **Security Intelligence Updates** dentro de la GPO **BL-Workstation-Security**.
- Habilitación de la política **Allow security intelligence updates when running on battery power**.
- Actualización de las políticas mediante `gpupdate /force`.
- Verificación de la correcta aplicación de la GPO sobre **CLIENT01**.

---

### Configuración aplicada

| Configuración | Estado | Justificación |
|-------------------------------|---------|--------------------------------------------------------------|
| Allow security intelligence updates when running on battery power | Enabled | Permite que las estaciones de trabajo continúen recibiendo actualizaciones de seguridad incluso cuando funcionan con batería, evitando períodos sin firmas actualizadas. |
---

### Validación

La implementación fue validada comprobando que la GPO continuara aplicándose correctamente sobre **CLIENT01** mediante `gpresult /r /scope computer`.

También se verificó el funcionamiento de Microsoft Defender mediante el registro **Microsoft-Windows-Windows Defender/Operational**, donde se observaron eventos asociados a la actualización de la configuración de Microsoft Defender.

---

### Resultado obtenido

Microsoft Defender quedó configurado para continuar recibiendo actualizaciones de inteligencia de seguridad incluso cuando las estaciones de trabajo funcionan con batería.

Además, se mantuvieron las restantes políticas con su configuración predeterminada al no existir requisitos que justificaran su modificación dentro del alcance de este laboratorio.

### Etapa 4 - Scheduled Scan

#### Objetivo

Configurar un análisis programado mediante Microsoft Defender Antivirus para garantizar que las estaciones de trabajo sean inspeccionadas periódicamente, incluso cuando no exista actividad del usuario.

El objetivo es complementar la protección en tiempo real con análisis automáticos que permitan detectar amenazas que puedan no haber sido identificadas durante la ejecución normal del sistema.

---

#### Implementación

Durante esta etapa se realizaron las siguientes tareas:

- Acceso a **Microsoft Defender Antivirus > Scan**.
- Configuración del tipo de análisis programado.
- Definición de la frecuencia de ejecución del análisis.
- Configuración de la actualización de las firmas antes del análisis.
- Habilitación de la ejecución automática del análisis cuando el equipo no hubiera estado disponible en el horario establecido.

---

#### Configuración aplicada

| Configuración | Estado | Justificación |
|-------------------------------|---------|--------------------------------------------------------------|
| Specify the scan type to use for a scheduled scan | Enabled (Quick Scan) | Realiza un análisis rápido de las áreas más críticas del sistema con un impacto reducido sobre el rendimiento. |
| Specify the day of the week to run a scheduled scan | Enabled | Establece una frecuencia fija para ejecutar análisis periódicos de forma automática. |
| Check for the latest virus and spyware security intelligence before running a scheduled scan | Enabled | Garantiza que el análisis utilice las definiciones de malware más recientes disponibles. |
| Turn on catch-up quick scan | Enabled | Ejecuta automáticamente el análisis si el equipo estaba apagado o no disponible durante el horario programado. |

---

#### Validación

La implementación fue validada comprobando que las políticas quedaran correctamente configuradas dentro de la GPO **BL-Workstation-Security** y que la política continuara aplicándose sobre **CLIENT01**.

Se verificó además que la GPO permaneciera aplicada correctamente mediante las herramientas de administración de Group Policy utilizadas durante el módulo.

---

#### Resultado obtenido

Las estaciones de trabajo del dominio cuentan ahora con una configuración centralizada para la ejecución de análisis programados mediante Microsoft Defender Antivirus.

Esta implementación complementa la protección en tiempo real al asegurar que los equipos sean revisados periódicamente utilizando las definiciones de malware más recientes disponibles.

## Implementación 04 - Windows Defender Firewall

### Objetivo

Implementar una línea base de configuración para Windows Defender Firewall mediante Group Policy, estableciendo una política común para todas las estaciones de trabajo del dominio y reduciendo la superficie de ataque frente a conexiones no autorizadas.

Esta implementación busca garantizar que los equipos cliente mantengan una configuración de firewall administrada centralmente desde Active Directory antes de aplicar políticas de seguridad más específicas.

---

### Riesgo mitigado

Mantener una configuración de firewall deshabilitada o administrada individualmente incrementa la superficie de ataque de los equipos y facilita accesos no autorizados a servicios expuestos.

Una línea base administrada desde Active Directory reduce este riesgo al establecer reglas comunes para todas las estaciones de trabajo, limitando las conexiones entrantes no solicitadas y asegurando que el firewall permanezca habilitado en todos los perfiles de red.

---

### Diseño de la implementación

Para esta implementación se reutilizó la Group Policy Object **BL-Workstation-Security**, creada previamente para administrar la línea base de seguridad de las estaciones de trabajo.

Esta decisión responde a una organización basada en objetivos administrativos, donde todas las configuraciones destinadas a proteger los equipos cliente se concentran dentro de una única GPO.

La política permanece vinculada únicamente a la Organizational Unit **Corporate\Workstations**, evitando afectar servidores y Controladores de Dominio, cuyos requerimientos de seguridad son diferentes a los equipos de usuario.

La configuración fue aplicada de forma uniforme sobre los perfiles **Domain**, **Private** y **Public**, garantizando un comportamiento consistente independientemente del tipo de red al que se conecte la estación de trabajo.

---

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Configuración de Windows Defender Firewall mediante la GPO **BL-Workstation-Security**.
- Configuración del **Domain Profile**.
- Configuración del **Private Profile**.
- Configuración del **Public Profile**.
- Habilitación del Firewall en los tres perfiles de red.
- Configuración del bloqueo predeterminado para conexiones entrantes.
- Configuración del permiso predeterminado para conexiones salientes.
- Deshabilitación de las reglas locales de Firewall.
- Deshabilitación de las reglas locales de Connection Security.
- Habilitación de las notificaciones cuando una aplicación sea bloqueada.
- Aplicación de la política sobre **CLIENT01** mediante `gpupdate /force`.

---

### Configuración aplicada

| Configuración | Valor configurado | Justificación |
|-------------------------------|----------------|--------------------------------------------------------------|
| Firewall State | On (recommended) | Mantiene el Firewall habilitado en todos los perfiles de red. |
| Inbound Connections | Block (default) | Reduce la superficie de ataque bloqueando conexiones entrantes no autorizadas. |
| Outbound Connections | Allow (default) | Mantiene la compatibilidad con servicios y aplicaciones corporativas. |
| Apply Local Firewall Rules | No | Garantiza que la configuración sea administrada únicamente mediante Group Policy. |
| Apply Local Connection Security Rules | No | Evita modificaciones locales sobre la política corporativa. |
| Display Notifications | Yes | Permite informar al usuario cuando una aplicación es bloqueada por el Firewall. |

---

### Validación

La implementación fue validada utilizando herramientas nativas de Windows.

#### Herramientas utilizadas

- `gpupdate /force`
- `gpresult /r /scope computer`
- Windows Defender Firewall with Advanced Security
- Windows Security

#### Validaciones realizadas

| Validación | Resultado |
|------------|-----------|
| Aplicación de la GPO **BL-Workstation-Security** | Correcta |
| Firewall habilitado en Domain Profile | Correcto |
| Firewall habilitado en Private Profile | Correcto |
| Firewall habilitado en Public Profile | Correcto |
| Bloqueo predeterminado de conexiones entrantes | Correcto |
| Permiso predeterminado de conexiones salientes | Correcto |

---

### Resultado obtenido

Se implementó una línea base de seguridad para Windows Defender Firewall administrada centralmente mediante Group Policy.

Las estaciones de trabajo del dominio disponen ahora de una configuración homogénea en los perfiles **Domain**, **Private** y **Public**, manteniendo el Firewall habilitado, bloqueando por defecto las conexiones entrantes no autorizadas y permitiendo las conexiones salientes necesarias para el funcionamiento normal del sistema.

---

### Evidencias

- Configuración final de Windows Defender Firewall mostrando los perfiles **Domain**, **Private** y **Public** con el firewall habilitado y la política predeterminada de bloqueo para conexiones entrantes.

![04-firewall-profiles-configuration](assets/04-firewall-profiles-configuration.png)

## Implementación 05 - Microsoft Defender SmartScreen

### Objetivo

Implementar una línea base de protección para Microsoft Defender SmartScreen mediante Group Policy, estableciendo una configuración común para todas las estaciones de trabajo del dominio que permita reducir el riesgo de ejecución de aplicaciones no confiables, descargas potencialmente peligrosas y acceso a sitios web utilizados para phishing o distribución de malware.

Antes de permitir que los usuarios interactúen con contenido proveniente de Internet, resulta importante incorporar mecanismos que evalúen la reputación de archivos, aplicaciones y sitios web. Microsoft Defender SmartScreen proporciona esta capa adicional de protección complementando las capacidades de Microsoft Defender Antivirus y fortaleciendo la postura de seguridad de las estaciones de trabajo del dominio.

---

### Riesgo mitigado

- **Ejecución de malware no detectado por firmas (Zero-Day):** Detiene binarios desconocidos que aún no poseen firma antivirus en las bases de datos locales por falta de reputación en la nube.
- **Omisión inadvertida por el usuario (*Bypass*):** Evita que los usuarios ignoren los carteles de advertencia de Windows ("*Ejecutar de todos modos*") al descargar programas no autorizados o sospechosos.
- **Ingeniería social y phishing:** Reduce el impacto de descargas maliciosas mediante técnicas de engaño al requerir un nivel explícito de confianza en los archivos descargados.

---

### Diseño de la implementación

Para esta directiva se reutilizó el objeto de directiva de grupo **BL-Workstation-Security**, concentrando el hardening de estaciones de trabajo en un único punto administrativo y manteniendo la vinculación exclusiva a la Organizational Unit **Corporate\Workstations**.

Se estableció el nivel de protección en modo estricto (**Warn and prevent bypass**) para forzar la intervención de TI ante ejecutables desconocidos.

---

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Edición de la GPO **BL-Workstation-Security** desde **GABRIEL-DC01**.
- Navegación al nodo de directivas de **Windows Defender SmartScreen > Explorer**.
- Habilitación de la directiva **Configure Windows Defender SmartScreen**.
- Selección del parámetro `Warn and prevent bypass`.
- Actualización de políticas en la estación de trabajo **CLIENT01** mediante `gpupdate /force`.

---

### Configuración aplicada

Ruta en GPO Editor: `Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Defender SmartScreen > Explorer`

| Directiva | Valor configurado | Justificación Técnica |
| :--- | :--- | :--- |
| **Configure Windows Defender SmartScreen** | `Enabled` | Habilita el control de reputación a nivel de Explorador de Windows. |
| **Pick one of the following settings** | `Warn and prevent bypass` | Muestra la advertencia ante archivos sin reputación y **elimina la opción del usuario para omitir el bloqueo**. |

---

### Validación

La verificación en la máquina cliente **CLIENT01** se llevó a cabo mediante:

1. **Sincronización de directivas:** Confirmación de actualización exitosa del equipo vía `gpupdate /force`.
2. **Resultant Set of Policy (RSoP):** Ejecución de `gpresult /r /scope computer` verificando la aplicación activa de **BL-Workstation-Security**.
3. **Inspección de Seguridad de Windows:** Verificación en la consola gráfica (`Windows Security > App & browser control > Reputation-based protection settings`) confirmando que la opción de comprobación de archivos y aplicaciones se encuentra activa y bloqueada para modificación manual por el usuario bajo la leyenda *"Managed by your administrator"*.

---

### Resultado obtenido

Se implementó con éxito la línea base de protección basada en reputación para Microsoft Defender SmartScreen.

Las estaciones de trabajo del dominio cuentan ahora con un control estricto que impide la ejecución de archivos ejecutables no verificados o provenientes de fuentes no confiables, eliminando la capacidad del usuario final de omitir la advertencia y fortaleciendo la resistencia frente a amenazas de ingeniería social.

## Implementación 06 - Windows Update

### Objetivo

Implementar una línea base de administración de Windows Update mediante Group Policy, estableciendo una configuración común para todas las estaciones de trabajo del dominio que garantice la instalación automática de actualizaciones de seguridad, minimizando al mismo tiempo el impacto sobre la disponibilidad y la experiencia del usuario.

---

### Riesgo mitigado

Mantener equipos sin actualizar incrementa el riesgo de explotación de vulnerabilidades conocidas, comprometiendo la seguridad de la infraestructura.

Además, permitir reinicios automáticos durante la jornada laboral puede afectar la continuidad del trabajo y provocar la pérdida de información no guardada.

---

### Diseño de la implementación

La configuración se incorporó a la GPO **BL-Workstation-Security**, reutilizando la política encargada de administrar la línea base de seguridad de las estaciones de trabajo.

La GPO continúa vinculada exclusivamente a la Organizational Unit **Corporate\Workstations**, evitando aplicar estas configuraciones sobre servidores o Controladores de Dominio.

---

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Edición de la GPO **BL-Workstation-Security**.
- Configuración de la instalación automática de actualizaciones.
- Configuración de la prevención de reinicios automáticos durante el horario laboral.
- Definición del rango de horas activas entre **08:00** y **18:00**.
- Actualización de las políticas en **CLIENT01** mediante `gpupdate /force`.

---

### Configuración aplicada

| Configuración | Estado | Justificación |
|---------------|--------|---------------|
| Configure Automatic Updates | Enabled | Descarga e instala automáticamente las actualizaciones del sistema. |
| Turn off auto-restart for updates during active hours | Enabled | Evita reinicios automáticos durante el horario de trabajo del usuario. |
| Specify active hours range for auto-restarts | Enabled (08:00 - 18:00) | Define el horario activo durante el cual Windows no reiniciará automáticamente el equipo. |

---

### Validación

La implementación fue validada mediante las siguientes herramientas:

- `gpupdate /force`
- `gpresult /r /scope computer`

Las comprobaciones confirmaron que la GPO **BL-Workstation-Security** continúa aplicándose correctamente sobre **CLIENT01** y que las políticas de Windows Update forman parte de la configuración del equipo.

---

### Resultado obtenido

Se implementó una línea base de administración de Windows Update para las estaciones de trabajo del dominio.

Las actualizaciones del sistema se descargarán e instalarán automáticamente, mientras que los reinicios necesarios se realizarán fuera del horario activo definido, equilibrando seguridad, disponibilidad y experiencia del usuario.

## Implementación 07 - PowerShell Security

### Objetivo

Implementar una línea base de seguridad para Windows PowerShell mediante Group Policy, estableciendo una configuración común para todas las estaciones de trabajo del dominio que permita aumentar la capacidad de auditoría y controlar la ejecución de scripts potencialmente inseguros.

---

### Riesgo mitigado

La ejecución de scripts sin control y la ausencia de registros dificultan la detección de actividades maliciosas y reducen la capacidad de investigar incidentes de seguridad.

Centralizar estas configuraciones mediante Group Policy permite establecer un comportamiento uniforme en todas las estaciones de trabajo y aumentar la visibilidad sobre el uso de PowerShell.

---

### Diseño de la implementación

La configuración se incorporó a la GPO **BL-Workstation-Security**, reutilizando la política encargada de administrar la línea base de seguridad de las estaciones de trabajo.

La GPO continúa vinculada exclusivamente a la Organizational Unit **Corporate\Workstations**, manteniendo una configuración homogénea para todos los equipos cliente del dominio.

---

### Implementación

Durante esta fase se realizaron las siguientes tareas:

- Edición de la GPO **BL-Workstation-Security**.
- Habilitación de **PowerShell Script Block Logging**.
- Habilitación de **Module Logging** para todos los módulos (`*`).
- Configuración de la política de ejecución de scripts.
- Actualización de las políticas en **CLIENT01** mediante `gpupdate /force`.

---

### Configuración aplicada

| Configuración | Estado | Justificación |
|---------------|--------|---------------|
| Turn on PowerShell Script Block Logging | Enabled | Registra el contenido de los scripts ejecutados para facilitar tareas de auditoría e investigación. |
| Turn on Module Logging | Enabled (`*`) | Registra la ejecución de todos los módulos de PowerShell utilizados en el sistema. |
| Turn on Script Execution | Enabled (`Allow only signed scripts`) | Restringe la ejecución de scripts a aquellos que cuentan con una firma digital válida. |
---

### Validación

La implementación fue validada utilizando las siguientes herramientas:

- `gpupdate /force`
- `gpresult /r /scope computer`
- Event Viewer (`Microsoft > Windows > PowerShell > Operational`)

Las comprobaciones confirmaron la correcta aplicación de la GPO **BL-Workstation-Security** y la generación de eventos asociados a la actividad de PowerShell.

---

### Resultado

Se implementó una línea base de seguridad para Windows PowerShell mediante Group Policy.

Las estaciones de trabajo del dominio disponen ahora de una configuración común que mejora la auditoría, incrementa la visibilidad sobre la ejecución de scripts y fortalece el control de PowerShell como parte de la línea base de seguridad.


### Evidencia de implementación de la línea base de seguridad

La siguiente captura presenta una vista general de la Group Policy Object **BL-Workstation-Security**, utilizada para centralizar la línea base de seguridad aplicada a las estaciones de trabajo del dominio.

En ella pueden observarse las principales configuraciones implementadas durante esta fase, incluyendo Microsoft Defender Antivirus, Windows Defender Firewall, Microsoft Defender SmartScreen, Windows Update y Windows PowerShell, administradas de forma unificada mediante Group Policy.

![05-security-baseline-gpo-overview](assets/05-security-baseline-gpo-overview.png)

## Implementación 08 - Endpoint Hardening

### Objetivo

Implementar una línea base de endurecimiento (Endpoint Hardening) para las estaciones de trabajo del dominio mediante Group Policy, aplicando restricciones que reduzcan la superficie de ataque y limiten la capacidad de los usuarios para ejecutar acciones que puedan comprometer la seguridad de los equipos o la información corporativa.

El objetivo es complementar la línea base de seguridad previamente implementada (Microsoft Defender, Firewall, SmartScreen, Windows Update y PowerShell) incorporando controles orientados al uso diario del sistema operativo por parte de los usuarios finales.

---

### Riesgo mitigado

Las estaciones de trabajo representan uno de los principales objetivos de los ataques contra una infraestructura corporativa.

Permitir que los usuarios ejecuten determinadas herramientas del sistema o utilicen dispositivos externos sin restricciones puede facilitar la introducción de malware, la fuga de información o modificaciones no autorizadas sobre la configuración del sistema.

La implementación de políticas de Endpoint Hardening reduce estos riesgos al limitar únicamente aquellas funcionalidades que no resultan necesarias para la operación cotidiana de los usuarios.

---

### Diseño de la implementación

Para esta fase se creó una nueva Group Policy Object denominada **BL-Endpoint-Hardening**, separando las políticas de endurecimiento del sistema de la GPO **BL-Workstation-Security**.

Esta separación responde a un criterio administrativo y organizativo, permitiendo gestionar de forma independiente las configuraciones relacionadas con los mecanismos de seguridad del sistema operativo y aquellas destinadas a restringir determinadas capacidades de los usuarios sobre las estaciones de trabajo.

La GPO fue vinculada a la Organizational Unit **Corporate\\Workstations**, aplicándose únicamente a los equipos cliente del dominio.

Durante esta implementación se incorporarán progresivamente distintas medidas de endurecimiento, agrupadas en las siguientes etapas:

- USB Restrictions
- Registry Editor
- Command Prompt
- Control Panel
- Microsoft Store
- Task Manager

---

## Etapa 1 - USB Restrictions

### Objetivo

Reducir el riesgo de introducción de malware y de fuga de información mediante dispositivos de almacenamiento USB conectados a las estaciones de trabajo del dominio.

---

### Configuración aplicada

Ruta en el Editor de Group Policy:

`Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access`

| Directiva | Estado | Justificación |
|-----------|--------|---------------|
| **Removable Disks: Deny execute access** | `Enabled` | Impide la ejecución de programas directamente desde dispositivos USB, reduciendo el riesgo de ejecución de malware. |
| **Removable Disks: Deny write access** | `Enabled` | Evita la copia de información corporativa hacia dispositivos de almacenamiento extraíbles, reduciendo el riesgo de fuga de datos. |

No se configuró la política **All Removable Storage classes: Deny all access**, ya que bloquear completamente todos los dispositivos extraíbles puede afectar la operación normal de los usuarios y resulta una medida más apropiada para entornos con requisitos de seguridad específicos.

---

### Validación

La implementación fue validada mediante:

- Actualización de políticas utilizando `gpupdate /force`.
- Verificación del procesamiento de la GPO mediante `gpresult /r /scope computer`.
- Confirmación de la aplicación de **BL-Endpoint-Hardening** sobre **CLIENT01**.

La configuración quedó aplicada correctamente, estableciendo restricciones sobre la ejecución y escritura en dispositivos de almacenamiento USB sin impedir completamente el uso de medios extraíbles autorizados.


## Etapa 2 - Registry Editor

### Objetivo

Impedir que los usuarios modifiquen manualmente la configuración del Registro de Windows, reduciendo el riesgo de cambios no autorizados sobre el sistema operativo y las configuraciones de seguridad.

---

### Configuración aplicada

Ruta en el Editor de Group Policy:

`User Configuration > Policies > Administrative Templates > System`

| Directiva | Estado | Justificación |
|-----------|---------|---------------|
| **Prevent access to registry editing tools** | `Enabled` | Impide que los usuarios ejecuten el Editor del Registro (`regedit.exe`), reduciendo el riesgo de modificaciones no autorizadas sobre la configuración del sistema. |
| **Disable regedit from running silently** | `Yes` | Evita la ejecución silenciosa de `regedit.exe`, bloqueando la importación automática de archivos `.reg` sin intervención del usuario. |

## Etapa 3 - Command Prompt

### Objetivo

Restringir el acceso al Símbolo del sistema (Command Prompt) para impedir la ejecución de comandos y scripts por parte de los usuarios, reduciendo el riesgo de modificaciones no autorizadas y limitando el uso de una herramienta frecuentemente utilizada durante ataques sobre estaciones de trabajo.

---

### Configuración aplicada

Ruta en el Editor de Group Policy:

`User Configuration > Policies > Administrative Templates > System`

| Directiva | Estado | Justificación |
|-----------|---------|---------------|
| **Prevent access to the command prompt** | `Enabled` | Impide que los usuarios ejecuten el Símbolo del sistema (`cmd.exe`), reduciendo la superficie de ataque del endpoint. |
| **Disable the command prompt script processing also** | `Yes` | Bloquea la ejecución de scripts por lotes (`.bat` y `.cmd`), evitando que puedan utilizarse para automatizar acciones o ejecutar código no autorizado. |

## Etapa 4 - Control Panel

### Objetivo

Restringir el acceso al Panel de control y a la aplicación Configuración de Windows para impedir que los usuarios modifiquen parámetros del sistema operativo sin autorización, manteniendo una configuración homogénea en todas las estaciones de trabajo del dominio.

---

### Configuración aplicada

Ruta en el Editor de Group Policy:

`User Configuration > Policies > Administrative Templates > Control Panel`

| Directiva | Estado | Justificación |
|-----------|---------|---------------|
| **Prohibit access to Control Panel and PC settings** | `Enabled` | Impide que los usuarios accedan al Panel de control y a la aplicación Configuración, reduciendo el riesgo de cambios no autorizados sobre la configuración del sistema y manteniendo una línea base de seguridad consistente. |

## Etapa 5 - Microsoft Store

### Objetivo
Deshabilitar el acceso a la aplicación Microsoft Store en las estaciones de trabajo, evitando que los usuarios finales descarguen e instalen software no auditado, juegos o aplicaciones fuera del catálogo corporativo.

### Configuración aplicada
Ruta en el Editor de Group Policy:

`Computer Configuration > Policies > Administrative Templates > Windows Components > Store`

| Directiva | Estado | Justificación |
| :--- | :--- | :--- |
| **Turn off the Store application** | `Enabled` | Inhabilita el uso de Microsoft Store a nivel de equipo, garantizando el control sobre el software ejecutado en las estaciones del dominio. |

## Etapa 6 - Task Manager

### Objetivo
Restringir la apertura del Administrador de Tareas (`taskmgr.exe`) en la sesión del usuario, impidiendo la finalización no autorizada de procesos del sistema, agentes de seguridad o servicios corporativos.

### Configuración aplicada
Ruta en el Editor de Group Policy:
`User Configuration > Policies > Administrative Templates > System > Ctrl+Alt+Del Options`

| Directiva | Estado | Justificación |
| :--- | :--- | :--- |
| **Remove Task Manager** | `Enabled` | Inhabilita la opción de abrir el Administrador de Tareas desde el menú Ctrl+Alt+Supr, la barra de tareas o mediante comandos, protegiendo los procesos del sistema. |

---

### Validación Final de la Implementación

El despliegue completo de la directiva **BL-Endpoint-Hardening** (Etapas 1 a 6) fue verificado en la estación **CLIENT01** aplicando la siguiente metodología:

1. **Sincronización de Directivas:**
   Se forzó la actualización de políticas de equipo y usuario mediante el comando:
   ```cmd
   gpupdate /force

### Evidencias
La siguiente captura muestra la configuración general de la GPO **BL-Endpoint-Hardening**, donde se observan las directivas de endurecimiento configuradas a nivel de equipo y usuario.

![06-endpoint-hardening-gpo-settings](assets/06-endpoint-hardening-gpo-settings.png)

## Implementación 09 - Enterprise Group Policy Administration

### Objetivo

Implementar mecanismos avanzados de administración de Group Policy que permitan controlar de forma más precisa la aplicación de directivas, facilitar su mantenimiento y mejorar la gestión del entorno Active Directory mediante buenas prácticas utilizadas en entornos empresariales.

Esta fase incorpora funcionalidades orientadas a la administración de las GPO más allá de su configuración básica, permitiendo definir qué usuarios o equipos reciben determinadas políticas, organizar plantillas administrativas reutilizables y simplificar la administración centralizada de las directivas del dominio.

---

### Diseño de la implementación

Para esta fase se utilizaron las capacidades avanzadas proporcionadas por Group Policy Management, implementando progresivamente mecanismos de administración que permiten controlar el alcance de las GPO y optimizar su gestión dentro del dominio.

Las funcionalidades implementadas se documentan en las siguientes etapas:

- Security Filtering
- WMI Filtering

---

## Etapa 1 - Security Filtering

### Objetivo

Restringir la aplicación de una Group Policy a un grupo de seguridad específico, garantizando que únicamente los usuarios autorizados reciban la configuración definida por la directiva.

---

### Configuración aplicada

Se creó la GPO **BL-IT-Desktop**, vinculándola exclusivamente a la Organizational Unit **Corporate\Users\IT**.

Posteriormente, se configuró **Security Filtering** utilizando el grupo de seguridad **GG-IT**, permitiendo que únicamente sus miembros procesen la directiva.

Como configuración de demostración se habilitó la política **Prohibit access to Control Panel**, validando que la GPO fuera aplicada únicamente a los usuarios pertenecientes al grupo autorizado.

### Evidencias
Configuración de Security Filtering en la GPO BL-IT-Desktop
![07-security-filtering-gg-it](assets/07-security-filtering-gg-it.png)

### Resultado obtenido

La implementación permite controlar de forma específica qué usuarios procesan una Group Policy Object mediante **Security Filtering**. En este caso, la GPO **BL-IT-Desktop** queda limitada a los miembros del grupo **GG-IT**, demostrando cómo restringir la aplicación de una política según la pertenencia a un grupo de seguridad.

## Implementación 09 - WMI Filtering

### Objetivo

Implementar un filtro WMI para aplicar Group Policy Objects de forma selectiva, permitiendo que determinadas configuraciones se apliquen únicamente a equipos que cumplan criterios específicos del sistema operativo.

---

### Configuración aplicada

Se creó un filtro WMI denominado **Windows 11 Workstations** con el objetivo de identificar estaciones de trabajo que ejecutan Windows 11.

Posteriormente, el filtro fue asociado a la GPO correspondiente para limitar la aplicación de sus configuraciones únicamente a los equipos compatibles.

**Consulta WMI utilizada:**

```sql
SELECT * FROM Win32_OperatingSystem
WHERE Version LIKE "10.0%"
AND ProductType = "1"
```

**Justificación**

- `Version LIKE "10.0%"` identifica sistemas Windows 10 y Windows 11, que comparten la versión principal del kernel.
- `ProductType = "1"` garantiza que la política solo se aplique a sistemas cliente (Workstations), excluyendo controladores de dominio y servidores.

---

### Resultado obtenido

La implementación permite realizar una aplicación más precisa de las Group Policy Objects, demostrando el uso de WMI Filtering para controlar el alcance de las políticas según las características del sistema operativo y evitando que configuraciones destinadas a estaciones de trabajo afecten a otros equipos de la infraestructura.

### Evidencias
![08-bl-endpoint-hardening-wmi-filter](assets/08-bl-endpoint-hardening-wmi-filter.png)

# Conclusión del módulo

Durante este módulo se diseñó e implementó una estrategia de administración de Group Policy orientada a entornos empresariales.

Se desarrolló una línea base de seguridad para estaciones de trabajo mediante múltiples Group Policy Objects, incorporando configuraciones de Microsoft Defender, Windows Firewall, Windows Update, SmartScreen, PowerShell Security y diversas medidas de Endpoint Hardening.

Asimismo, se aplicaron técnicas de administración de GPO como Security Filtering y WMI Filtering para controlar el alcance de las políticas, verificando cada implementación mediante herramientas nativas como `gpupdate`, `gpresult` y Group Policy Results Wizard.

Como resultado, la infraestructura cuenta con una configuración centralizada y consistente para la administración de políticas de grupo, estableciendo una base sólida para los módulos posteriores dedicados a recuperación, auditoría y hardening de Active Directory.