# Module 04 — Core Services FSMO 

## Objetivo del módulo

Implementar, administrar y validar los cinco **Flexible Single Master Operations (FSMO) Roles** de Active Directory, comprendiendo la función específica de cada uno, su importancia dentro de la infraestructura y las buenas prácticas para su administración en entornos empresariales.

Durante este módulo se analizará el propósito de cada rol, los escenarios en los que interviene y el procedimiento para administrarlos de forma controlada, validando cada cambio realizado para garantizar la continuidad y consistencia de la infraestructura de Active Directory.

---

## Contexto del módulo

Active Directory funciona bajo un modelo de replicación **Multi-Master**, donde la mayoría de las operaciones pueden ejecutarse desde cualquier Domain Controller. Sin embargo, determinadas tareas críticas requieren un único responsable para evitar conflictos y garantizar la integridad de la información.

Estas responsabilidades son asumidas por los **Flexible Single Master Operations (FSMO) Roles**, un conjunto de cinco roles especializados que distribuyen operaciones críticas entre los controladores de dominio para asegurar el correcto funcionamiento del dominio y del bosque.

Una administración inadecuada de estos roles puede afectar procesos fundamentales como la modificación del esquema, la incorporación de nuevos dominios al bosque, la asignación de identificadores de seguridad (RID) y determinadas operaciones relacionadas con la autenticación y la administración del dominio.

Por este motivo, comprender la función de cada FSMO, conocer su ubicación dentro de la infraestructura y administrar correctamente su transferencia forman parte de las competencias esenciales de un administrador de Active Directory.

---

## Alcance del módulo

Durante este módulo se desarrollarán las siguientes implementaciones:

- Identificación de los cinco FSMO Roles dentro de la infraestructura.
- Administración del **Schema Master**.
- Administración del **Domain Naming Master**.
- Administración del **RID Master**.
- Administración del **PDC Emulator**.
- Administración del **Infrastructure Master**.
- Validación de cada transferencia realizada.
- Documentación técnica de todas las implementaciones siguiendo buenas prácticas de administración.

---

# Implementation 01 — Active Directory Multi-Master Model Fundamentals

## Objetivo de la Implementación

Validar el funcionamiento del modelo Multi-Master de Active Directory y comprender cómo la replicación permite mantener una copia de la información del dominio en cada Domain Controller.

## Contexto

Uno de los principios fundamentales de Active Directory es su capacidad para operar utilizando múltiples Domain Controllers sin depender de un único servidor para la administración diaria del dominio.

Antes de analizar los Flexible Single Master Operations (FSMO) Roles resulta necesario comprender cómo Active Directory distribuye la información entre los distintos Domain Controllers y por qué la mayoría de las operaciones administrativas pueden realizarse desde cualquiera de ellos.

Con el objetivo de comprender este comportamiento, durante esta implementación se realizó una revisión de la arquitectura Multi-Master utilizando la infraestructura existente del laboratorio como entorno de análisis.

---

## Riesgo mitigado

Asumir que existe un único Domain Controller responsable de administrar Active Directory puede conducir a decisiones incorrectas sobre la operación, la disponibilidad y la recuperación de la infraestructura.

Comprender el funcionamiento del modelo Multi-Master permite interpretar correctamente cómo se almacenan los datos del dominio, cómo se sincronizan los cambios entre los Domain Controllers y por qué la infraestructura puede continuar operando ante la indisponibilidad de uno de ellos.

---

## Diseño de la Implementación

La implementación fue diseñada como una revisión técnica de la arquitectura actual del laboratorio.

No se realizaron cambios sobre la infraestructura.

El objetivo consistió en validar, mediante pruebas controladas, el comportamiento del modelo Multi-Master implementado en el dominio.

Para ello se analizaron los siguientes aspectos:

- Capacidad de ambos Domain Controllers para administrar Active Directory.
- Replicación de objetos entre Domain Controllers.
- Disponibilidad de la infraestructura ante la ausencia de uno de los servidores.
- Relación entre el modelo Multi-Master y la replicación de Active Directory.

---

## Procedimiento realizado

La validación se realizó utilizando los dos Domain Controllers que conforman la infraestructura del laboratorio.

Durante las pruebas se creó un objeto de prueba en uno de los Domain Controllers y posteriormente se verificó su disponibilidad desde el segundo servidor una vez completado el proceso de replicación.

Adicionalmente, se analizó el comportamiento esperado de la infraestructura ante la indisponibilidad de uno de los Domain Controllers, comprobando que el restante continúa siendo capaz de administrar el dominio al disponer de una copia completa y escribible de la base de datos de Active Directory.

No fue necesario realizar modificaciones permanentes sobre la infraestructura para completar esta implementación.

---

## Validación técnica

Durante esta implementación se verificó el siguiente comportamiento de la infraestructura:

### Escritura distribuida

Se comprobó que los objetos del dominio pueden ser administrados desde cualquiera de los Domain Controllers sin depender de un único servidor para realizar operaciones administrativas habituales.

---

### Replicación entre Domain Controllers

La creación de un objeto de prueba en un Domain Controller fue replicada correctamente al segundo servidor, confirmando el funcionamiento del mecanismo de replicación de Active Directory.

---

### Disponibilidad de la infraestructura

Se analizó el comportamiento esperado ante la indisponibilidad de uno de los Domain Controllers.

Al disponer de una copia completa y escribible de Active Directory, cualquiera de los servidores puede continuar realizando tareas administrativas habituales como:

- Creación de usuarios.
- Administración de Organizational Units.
- Administración de grupos.
- Restablecimiento de contraseñas.
- Incorporación de equipos al dominio.

---

### Arquitectura observada

A partir de las validaciones realizadas se confirmó que la infraestructura implementada en el laboratorio responde al modelo Multi-Master utilizado por Active Directory.

Cada Domain Controller mantiene una copia local de la base de datos del dominio y los cambios realizados sobre uno de ellos son sincronizados mediante el mecanismo de replicación.

Como consecuencia, ninguno de los servidores actúa como Domain Controller principal para las tareas administrativas habituales.

---

## Evidencias
- Las siguientes evidencias demuestran que ambos Domain Controllers mantienen una copia consistente de los objetos del dominio.
La presencia de la misma información en DC01 y DC02 confirma el correcto funcionamiento del modelo Multi-Master y del proceso de replicación de Active Directory.


![01-01-multi-master-object-validation-dc01](assets/01-01-multi-master-object-validation-dc01.png)

![01-02-multi-master-object-validation-dc02](assets/01-02-multi-master-object-validation-dc02.png)

---

## Resultado Obtenido

Las pruebas realizadas confirmaron que la infraestructura implementada utiliza correctamente el modelo Multi-Master de Active Directory.

Se verificó que ambos Domain Controllers mantienen una copia completa y escribible del dominio, permitiendo administrar la infraestructura desde cualquiera de ellos y manteniendo la consistencia de la información mediante el proceso de replicación.

Esta arquitectura es la base sobre la cual Active Directory proporciona alta disponibilidad y tolerancia ante la indisponibilidad de un Domain Controller.

---

## Conclusión de la implementación

La revisión de la arquitectura permitió comprender que Active Directory no depende de un único servidor para la administración diaria del dominio.

El modelo Multi-Master distribuye la capacidad de escritura entre todos los Domain Controllers, mientras que la replicación mantiene sincronizada la información de la infraestructura.

Comprender este comportamiento resulta fundamental para interpretar, en la siguiente implementación, por qué determinadas operaciones representan una excepción a este modelo y requieren un único propietario dentro del dominio mediante los Flexible Single Master Operations (FSMO) Roles.


# Implementation 02 — Understanding Flexible Single Master Operations (FSMO)

## Objetivo de la Implementación

Comprender por qué Active Directory requiere la existencia de los Flexible Single Master Operations (FSMO) Roles y cómo estos permiten preservar la consistencia del directorio en una arquitectura Multi-Master.

## Contexto

En la implementación anterior se validó que Active Directory utiliza una arquitectura Multi-Master, permitiendo que todos los Domain Controllers mantengan una copia completa y escribible de la base de datos del dominio.

Este modelo proporciona alta disponibilidad y elimina la dependencia de un único servidor para la mayoría de las tareas administrativas. Sin embargo, existen determinadas operaciones cuya ejecución simultánea sobre distintos Domain Controllers podría generar inconsistencias que comprometerían la integridad del directorio.

Para resolver este problema, Microsoft incorporó el mecanismo denominado **Flexible Single Master Operations (FSMO)**, mediante el cual ciertas responsabilidades críticas son asignadas temporalmente a un único Domain Controller.

Comprender el motivo de esta decisión constituye un paso fundamental antes de comenzar la administración de los FSMO Roles.

---

## Riesgo mitigado

Asumir que todas las operaciones de Active Directory pueden ejecutarse simultáneamente desde cualquier Domain Controller puede conducir a una comprensión incorrecta de la arquitectura del servicio.

Determinadas operaciones requieren un único propietario para garantizar la consistencia del directorio, evitar conflictos de replicación y preservar la integridad de la información almacenada en Active Directory.

Comprender este principio permite interpretar correctamente el funcionamiento interno del dominio y justifica la existencia de los FSMO Roles.

---

## Diseño de la Implementación

La implementación fue diseñada como un análisis de arquitectura orientado a comprender las limitaciones del modelo Multi-Master.

No se realizaron modificaciones sobre la infraestructura ni cambios en la ubicación de los FSMO Roles.

El análisis se desarrolló utilizando la infraestructura existente del laboratorio, planteando distintos escenarios conceptuales que permitieron comprender por qué determinadas operaciones no pueden ejecutarse simultáneamente desde varios Domain Controllers.

Durante la implementación se analizaron los siguientes aspectos:

- Limitaciones del modelo Multi-Master.
- Riesgos asociados a operaciones críticas ejecutadas de forma simultánea.
- Motivos por los cuales Microsoft introduce los FSMO Roles.
- Relación entre los FSMO Roles y la consistencia del directorio.

---

## Procedimiento realizado

Se realizó una revisión apoyada sobre la arquitectura implementada en el laboratorio.

A partir del funcionamiento observado durante la implementación anterior, se analizaron distintos escenarios donde múltiples Domain Controllers podrían intentar realizar operaciones críticas de manera simultánea.

Entre los escenarios evaluados se consideraron modificaciones sobre el esquema de Active Directory, asignación de identificadores únicos y otras operaciones que requieren mantener un estado consistente en toda la infraestructura.

El análisis permitió comprender que, aunque Active Directory utiliza un modelo Multi-Master para la mayoría de las operaciones, determinadas responsabilidades deben permanecer centralizadas para evitar conflictos que no pueden resolverse únicamente mediante replicación.

No se realizaron cambios sobre la infraestructura durante esta implementación.


---

## Validación técnica
La validación se realizó mediante el análisis de la infraestructura existente y la identificación de los propietarios actuales de los FSMO Roles.

Asimismo, se comparó el comportamiento del modelo Multi-Master con distintos escenarios donde operaciones críticas podrían ejecutarse simultáneamente, permitiendo justificar técnicamente la necesidad de un único propietario para determinadas responsabilidades.

Las herramientas utilizadas durante esta implementación fueron:

- Active Directory Users and Computers.
- Active Directory Domains and Trusts.
- PowerShell.
- Active Directory PowerShell Module.

Durante esta implementación se validaron los siguientes conceptos utilizando la infraestructura del laboratorio como referencia.

### Modelo Multi-Master

Se confirmó que todos los Domain Controllers mantienen una copia completa y escribible de la base de datos de Active Directory, permitiendo realizar la mayoría de las operaciones administrativas desde cualquiera de ellos.

---

### Limitaciones del modelo

Se identificó que determinadas operaciones críticas no pueden ejecutarse simultáneamente sobre múltiples Domain Controllers sin comprometer la consistencia del directorio.

Estas operaciones requieren un mecanismo adicional que impida la aparición de conflictos imposibles de resolver mediante replicación.

---

### Flexible Single Master Operations

Se analizó el propósito de los FSMO Roles como mecanismo utilizado por Microsoft para centralizar exclusivamente aquellas operaciones que requieren un único propietario dentro del dominio o del Forest.

De esta forma, Active Directory mantiene las ventajas del modelo Multi-Master sin comprometer la integridad de la información durante operaciones críticas.

---

### Arquitectura observada

La infraestructura implementada en el laboratorio continúa operando bajo un modelo Multi-Master.

La existencia de los FSMO Roles no modifica esta arquitectura, sino que introduce excepciones específicas para un conjunto reducido de operaciones cuya naturaleza requiere un único responsable.


---

## Evidencias
Current FSMO Role Distribution: Se identificó la distribución actual de los cinco FSMO Roles mediante la herramienta netdom. La evidencia confirma que todas las operaciones críticas del dominio se encuentran asignadas a GABRIEL-DC01, estableciendo la línea base que será utilizada en las siguientes implementaciones dedicadas a la administración y transferencia de estos roles.

![02-current-fsmo-role-distribution](assets/02-current-fsmo-role-distribution.png)


---

## Resultado Obtenido

El análisis permitió comprender que los FSMO Roles no representan una excepción dentro de Active Directory.

Su existencia responde a la necesidad de proteger determinadas operaciones críticas cuya ejecución simultánea podría comprometer la integridad del directorio.

De esta forma, Active Directory conserva los beneficios del modelo Multi-Master para la mayoría de las operaciones, mientras que reserva un conjunto reducido de responsabilidades a un único propietario cuando la consistencia de la información así lo requiere.

---

## Conclusión de la implementación

Comprender la existencia de los FSMO Roles resulta más importante que memorizar sus nombres o funciones.

Antes de administrar estos roles es necesario entender el problema que resuelven y el motivo por el cual Microsoft decidió introducir excepciones dentro de una arquitectura diseñada para funcionar bajo un modelo Multi-Master.

Esta implementación establece la base conceptual necesaria para comenzar, en la siguiente etapa del módulo, la administración individual de cada uno de los FSMO Roles, comprendiendo su función, su impacto sobre la infraestructura y las buenas prácticas recomendadas para su administración en entornos empresariales.


# Implementation 03 — FSMO Roles Administration

## Objetivo de la Implementación

Comprender la función de cada uno de los Flexible Single Master Operations (FSMO) Roles desde una perspectiva de arquitectura y administrativa, analizando qué responsabilidad protege cada uno, qué riesgos evita dentro de Active Directory y cómo debe administrarse correctamente en una infraestructura empresarial.

A lo largo de esta implementación se estudiará cada FSMO Role de forma individual, utilizando el laboratorio como entorno de referencia para identificar su propietario actual, comprender su funcionamiento dentro del dominio y aplicar las buenas prácticas recomendadas para su administración.

El objetivo no consiste únicamente en aprender a consultar o transferir estos roles, sino en comprender el motivo por el cual existen y el impacto que tienen sobre la integridad, la disponibilidad y la consistencia de Active Directory.


# Implementation 03.01 — Schema Master Transfer

## Objetivo de la Implementación

Validar el procedimiento de transferencia del rol **Schema Master (FSMO)** entre controladores de dominio, verificando previamente la salud de la replicación de Active Directory y confirmando posteriormente la correcta asignación del rol.

---

## Contexto

El **Schema Master** es el único controlador de dominio autorizado para procesar modificaciones sobre el esquema de Active Directory.

Cualquier cambio relacionado con la estructura del directorio, como la incorporación de nuevos atributos o clases, requiere que este rol esté disponible y operativo.

Debido a su criticidad, antes de realizar la transferencia fue necesario verificar que la infraestructura presentara un estado de replicación completamente saludable.

---

## Estado Inicial

Antes de comenzar la implementación se verificó que:

- La replicación entre ambos Domain Controllers se encontraba operativa.
- No existían errores de replicación pendientes.
- El rol **Schema Master** pertenecía a **GABRIEL-DC01**.

Estado inicial de los FSMO:

| FSMO Role | Owner |
|-----------|-------|
| Schema Master | GABRIEL-DC01 |
| Domain Naming Master | GABRIEL-DC01 |
| RID Master | GABRIEL-DC01 |
| PDC Emulator | GABRIEL-DC01 |
| Infrastructure Master | GABRIEL-DC01 |

---

## Procedimiento realizado

La transferencia se realizó desde PowerShell utilizando el módulo Active Directory.

```powershell
Move-ADDirectoryServerOperationMasterRole `
-Identity GABRIEL-DC02 `
-OperationMasterRole SchemaMaster
```

Una vez confirmada la operación, Active Directory transfirió el rol al controlador de dominio **GABRIEL-DC02**.

---

## Validación técnica

Se verificó el estado general de la replicación mediante:

```powershell
repadmin /replsummary
```

Resultado esperado:

- Replicación exitosa entre ambos Domain Controllers.
- Sin errores de replicación.

Posteriormente se verificó el propietario de todos los FSMO:

```cmd
netdom query fsmo
```

Resultado esperado:

```text
Schema master
GABRIEL-DC02.gabriel.local
```

Finalmente se confirmó el propietario del rol mediante:

```powershell
Get-ADForest | Select SchemaMaster
```

Resultado esperado:

```text
SchemaMaster
------------
GABRIEL-DC02.gabriel.local
```

---

## Restauración del laboratorio

Una vez finalizadas las validaciones, el rol **Schema Master** fue transferido nuevamente a **GABRIEL-DC01** para restablecer el estado base del laboratorio y mantener una infraestructura consistente para las siguientes implementaciones de FSMO.

---

## Resultado obtenido

La transferencia del rol **Schema Master** se realizó correctamente entre ambos controladores de dominio.

La replicación permaneció operativa durante todo el proceso y las validaciones confirmaron que el cambio fue propagado correctamente dentro del bosque de Active Directory.

Tras finalizar las pruebas, el rol fue restaurado a su propietario original para preservar el estado inicial del laboratorio.

---

## Evidencias


![03-01-replication-validation](assets/03-01-replication-validation.png)

![03-01-schema-master-transfer-to-dc02](assets/03-01-schema-master-transfer-to-dc02.png)

![03-01-schema-master-validation](assets/03-01-schema-master-validation.png)

---

## Conclusión de la implementación

La implementación permitió validar el procedimiento completo de transferencia del **Schema Master**, verificando tanto la correcta asignación del rol como la estabilidad de la replicación entre los controladores de dominio.

Con el laboratorio nuevamente en su estado base, la infraestructura quedó preparada para continuar con la siguiente implementación correspondiente al **Domain Naming Master**.

# Implementation 03.02 — Domain Naming Master Transfer

## Objetivo de la Implementación

Validar el procedimiento de transferencia del rol **Domain Naming Master (FSMO)** entre controladores de dominio, verificando previamente la salud de la replicación de Active Directory y confirmando posteriormente la correcta asignación del rol dentro del bosque.

---

## Contexto

El **Domain Naming Master** es el único controlador de dominio autorizado para procesar modificaciones relacionadas con la estructura del bosque de Active Directory.

Este rol participa en operaciones administrativas como la creación o eliminación de dominios dentro del bosque, garantizando que dichos cambios se realicen de forma controlada y consistente en toda la infraestructura.

Debido a su importancia dentro de la arquitectura de Active Directory, antes de realizar la transferencia fue necesario verificar que la replicación funcionara correctamente y que ambos controladores de dominio se encontraran operativos.

---

## Estado Inicial

Antes de comenzar la implementación se verificó que:

- La replicación entre ambos Domain Controllers se encontraba operativa.
- No existían errores de replicación pendientes.
- El rol **Domain Naming Master** pertenecía a **GABRIEL-DC01**.

Estado inicial de los FSMO:

| FSMO Role             | Owner        |
| --------------------- | ------------ |
| Schema Master         | GABRIEL-DC01 |
| Domain Naming Master  | GABRIEL-DC01 |
| RID Master            | GABRIEL-DC01 |
| PDC Emulator          | GABRIEL-DC01 |
| Infrastructure Master | GABRIEL-DC01 |

---

## Procedimiento realizado

La transferencia se realizó desde PowerShell utilizando el módulo Active Directory.

```powershell
Move-ADDirectoryServerOperationMasterRole `
-Identity GABRIEL-DC02 `
-OperationMasterRole DomainNamingMaster
```

Una vez confirmada la operación, Active Directory transfirió el rol **Domain Naming Master** al controlador de dominio **GABRIEL-DC02**.

---

## Validación técnica

Se verificó el estado general de la replicación mediante:

```powershell
repadmin /replsummary
```

Resultado esperado:

- Replicación exitosa entre ambos Domain Controllers.
- Sin errores de replicación.

Posteriormente se verificó el propietario de todos los FSMO:

```cmd
netdom query fsmo
```

Resultado esperado:

```text
Schema master               gabriel-dc01.gabriel.local
Domain naming master        GABRIEL-DC02.gabriel.local
PDC                         gabriel-dc01.gabriel.local
RID pool manager            gabriel-dc01.gabriel.local
Infrastructure master       gabriel-dc01.gabriel.local
```

La validación confirmó que únicamente el rol **Domain Naming Master** fue transferido a **GABRIEL-DC02**, mientras que el resto de los roles FSMO permanecieron asignados a **GABRIEL-DC01**.

Finalmente se confirmó el propietario del rol mediante:

```powershell
Get-ADForest | Select DomainNamingMaster
```

Resultado esperado:

```text
DomainNamingMaster
------------------
GABRIEL-DC02.gabriel.local
```

Las validaciones realizadas confirmaron que la transferencia del rol fue completada correctamente y que el cambio fue reconocido dentro del bosque de Active Directory.

---

## Restauración del laboratorio

Una vez finalizadas las validaciones, el rol **Domain Naming Master** fue transferido nuevamente a **GABRIEL-DC01** para restablecer el estado base del laboratorio y mantener una infraestructura consistente para las siguientes implementaciones de FSMO.

---

## Resultado obtenido

La transferencia del rol **Domain Naming Master** se realizó correctamente entre ambos controladores de dominio.

La replicación permaneció operativa durante todo el proceso y las validaciones confirmaron que el cambio fue propagado correctamente dentro del bosque de Active Directory.

Tras finalizar las pruebas, el rol fue restaurado a su propietario original para preservar el estado inicial del laboratorio.

---

## Evidencias

![03-02-domain-naming-master-transfer-to-dc02](assets/03-02-domain-naming-master-transfer-to-dc02.png)

![03-02-domain-naming-master-validation](assets/03-02-domain-naming-master-validation.png)


## Conclusión de la implementación

La implementación permitió validar el procedimiento completo de transferencia del **Domain Naming Master**, verificando tanto la correcta asignación del rol como la estabilidad de la replicación entre los controladores de dominio.

La prueba permitió comprender el funcionamiento de un rol FSMO con alcance a nivel de bosque y la importancia de administrar correctamente los cambios estructurales dentro de Active Directory.

Con el laboratorio nuevamente en su estado base, la infraestructura quedó preparada para continuar con la siguiente implementación correspondiente al **PDC Emulator**.

# Implementation 03.03 — PDC Emulator 

## Objetivo de la Implementación

Validar el funcionamiento del rol **PDC Emulator (FSMO)** dentro del dominio, verificando tanto su correcta asignación como una de sus funciones críticas: actuar como referencia principal para la sincronización horaria entre los Domain Controllers.

---

## Contexto

El **PDC Emulator** es el rol FSMO con mayor impacto operativo dentro de un dominio de Active Directory.

Además de participar en operaciones como la validación de cambios recientes de contraseña, el procesamiento de bloqueos de cuentas y determinadas tareas administrativas, este rol actúa como la principal referencia de tiempo del dominio.

Mantener una sincronización horaria consistente es fundamental para garantizar el correcto funcionamiento de protocolos como **Kerberos**, evitando problemas de autenticación y asegurando la estabilidad de la infraestructura.

Por este motivo, además de verificar el propietario del rol, resulta importante validar que el controlador de dominio que lo posee continúe desempeñando correctamente esta función.

---

## Estado Inicial

Antes de comenzar la implementación se verificó que:

- El rol **PDC Emulator** pertenecía a **GABRIEL-DC01**.
- La infraestructura mantenía una jerarquía de sincronización horaria correcta entre ambos Domain Controllers.

Estado inicial de los FSMO:

| FSMO Role | Owner |
|-----------|-------|
| Schema Master | GABRIEL-DC01 |
| Domain Naming Master | GABRIEL-DC01 |
| RID Master | GABRIEL-DC01 |
| PDC Emulator | GABRIEL-DC01 |
| Infrastructure Master | GABRIEL-DC01 |

---

## Procedimiento realizado

La transferencia del rol se realizó mediante PowerShell utilizando el módulo **Active Directory**.

```powershell
Move-ADDirectoryServerOperationMasterRole `
-Identity GABRIEL-DC02 `
-OperationMasterRole PDCEmulator
```

Una vez completada la operación, el rol fue restaurado a **GABRIEL-DC01** para preservar el estado base del laboratorio y continuar con las siguientes implementaciones de FSMO.

---

## Validación técnica

La validación se centró en comprobar no solo el propietario del rol, sino también una de sus funciones principales dentro del dominio.

Inicialmente se confirmó el propietario del **PDC Emulator** mediante:

```powershell
Get-ADDomain | Select-Object PDCEmulator
```

Resultado esperado:

```text
PDCEmulator
-----------
gabriel-dc01.gabriel.local
```

Posteriormente se verificó la jerarquía de sincronización horaria utilizando:

```cmd
w32tm /monitor
```

La salida confirmó que **gabriel-dc01** actuaba como **PDC Emulator** y como referencia principal de tiempo para el resto de los Domain Controllers del dominio.

Asimismo, se comprobó que **GABRIEL-DC02** sincronizaba correctamente su hora utilizando como origen al PDC Emulator, validando así el correcto funcionamiento del servicio de tiempo dentro de la infraestructura.

---

## Resultado obtenido

Las validaciones realizadas confirmaron que el rol **PDC Emulator** se encontraba correctamente asignado y desempeñando una de sus funciones operativas más importantes: mantener la jerarquía de sincronización horaria del dominio.

La infraestructura continuó operando de forma consistente y los Domain Controllers mantuvieron una sincronización correcta, lo necesario para el adecuado funcionamiento de Active Directory y de mecanismos de autenticación como Kerberos.

---

## Evidencias

![03-03-pdc-emulator-time-source-validation](assets/03-03-pdc-emulator-time-source-validation.png)

![03-03-pdc-emulator-role-validation](assets/03-03-pdc-emulator-role-validation.png)


---

## Conclusión de la implementación

La implementación permitió comprender que el **PDC Emulator** no solo representa un rol FSMO dentro de Active Directory, sino que desempeña funciones críticas para la operación diaria del dominio.

Además de validar la correcta asignación del rol, la implementación confirmó que el controlador de dominio responsable mantenía una sincronización horaria adecuada para el resto de la infraestructura, reforzando la importancia del PDC Emulator como componente fundamental para la estabilidad del dominio y el correcto funcionamiento de servicios como Kerberos.

Con el laboratorio nuevamente en su estado base, la infraestructura quedó preparada para continuar con la siguiente implementación correspondiente al **RID Master**.


# Implementation 03.04 — RID Master

## Objetivo de la Implementación

Comprender la función del rol **RID Master (Relative Identifier Master)** dentro de Active Directory, verificando cómo se relaciona con la asignación de identificadores de seguridad (SID) utilizados por los objetos del dominio.

---

## Contexto

Cada objeto de seguridad creado en Active Directory, como usuarios, grupos o equipos, recibe un **Security Identifier (SID)** único que lo identifica dentro del dominio.

El SID está compuesto por dos partes:

- **Domain SID:** identifica de forma única al dominio.
- **Relative Identifier (RID):** identifica de forma única al objeto dentro de ese dominio.

El rol **RID Master** es el responsable de administrar la asignación de bloques de RID a los Domain Controllers. Cada controlador de dominio utiliza posteriormente esos bloques para generar los SID de los nuevos objetos de seguridad, garantizando que no existan identificadores duplicados dentro del dominio.

Aunque este rol no participa directamente en la autenticación de usuarios ni en el procesamiento diario de solicitudes, es fundamental para mantener la integridad de la infraestructura, ya que sin una asignación correcta de RID no sería posible crear nuevos objetos de seguridad con identificadores únicos.


---

## Validación técnica

Para comprender cómo interviene el RID Master en la generación de identificadores de seguridad, se realizaron dos verificaciones.

En primer lugar, se inspeccionó el SID de un usuario existente dentro del dominio.

```powershell
Get-ADUser -Filter 'Name -eq "Matthew Anderson"' -Properties SID |
Select-Object Name,SamAccountName,SID
```

La salida permitió comprobar que el SID del usuario estaba compuesto por el **Domain SID** del dominio y un **Relative Identifier (RID)** asignado al objeto.

Posteriormente, se consultaron los SID de todos los usuarios del dominio.

```powershell
Get-ADUser -Filter * -Properties SID |
Select-Object Name,SID
```

La información obtenida mostró que todos los objetos compartían el mismo **Domain SID**, mientras que únicamente variaba el último componente del SID, correspondiente al **RID** de cada objeto.

Esta validación permite comprender cómo Active Directory genera identificadores únicos para cada objeto de seguridad del dominio y cuál es la importancia del RID Master dentro de ese proceso.


---

## Evidencias

![03-04-rid-master-domain-state-validation](assets/03-04-rid-master-domain-state-validation.png)

![03-04-rid-master-object-sid-validation](assets/03-04-rid-master-object-sid-validation.png)

![03-04-rid-master-domain-object-sid-validation](assets/03-04-rid-master-domain-object-sid-validation.png)

---
## Resultado obtenido

Las verificaciones realizadas confirmaron que el dominio mantiene una estructura consistente de identificadores de seguridad.

Todos los objetos de seguridad comparten el mismo **Domain SID**, mientras que cada usuario posee un **RID** diferente, permitiendo que cada SID sea único dentro del dominio.

Si bien el RID Master no asigna directamente un RID cada vez que se crea un objeto, este rol administra los bloques de RID que posteriormente utilizan los Domain Controllers para construir los SID de nuevos usuarios, grupos y equipos.

---

## Conclusión de la implementación

Esta implementación permitió comprender que el **RID Master** cumple una función esencial para la identidad de los objetos de Active Directory.

Más allá de ser uno de los cinco roles FSMO, su responsabilidad consiste en garantizar que los Domain Controllers dispongan de identificadores relativos (RID) suficientes para generar **SID únicos**, evitando conflictos entre objetos de seguridad dentro del dominio.

La validación realizada permitió relacionar el **Domain SID** con los **RID** asignados a distintos usuarios, proporcionando una visión más completa del mecanismo utilizado por Active Directory para identificar de forma única cada objeto de seguridad de la infraestructura.


# Implementation 03.05 — Infrastructure Master

## Objetivo de la Implementación

Completar la administración de los cinco roles FSMO mediante la transferencia del rol **Infrastructure Master**, comprendiendo su función dentro de Active Directory y validando su comportamiento en la arquitectura implementada en este laboratorio.

---

## Contexto

A diferencia de los demás roles FSMO, el **Infrastructure Master** adquiere mayor relevancia en entornos compuestos por múltiples dominios dentro de un mismo bosque.

Su responsabilidad consiste en mantener actualizadas las referencias a objetos pertenecientes a otros dominios cuando sus atributos cambian, garantizando la consistencia de la información entre dominios.

Durante la fase de análisis se validó que el laboratorio está compuesto por un único dominio (`gabriel.local`) con dos Domain Controllers configurados como **Global Catalog**.

Debido a esta arquitectura, no existen referencias entre dominios que deban sincronizarse, por lo que la actividad del Infrastructure Master es mínima.

Aun así, comprender su función y saber administrar este rol continúa siendo una tarea importante para cualquier administrador de Active Directory, especialmente en escenarios de migración, mantenimiento o infraestructuras con múltiples dominios.

---

## Procedimiento realizado

Se realizó la transferencia controlada del rol **Infrastructure Master** al controlador de dominio designado, verificando posteriormente que el nuevo propietario del rol fuera el esperado.

Al tratarse de un laboratorio con un único dominio, la implementación se enfocó en la correcta administración del rol y en comprender el contexto en el que realmente resulta necesario, evitando generar escenarios que no aportarían valor técnico al proyecto.

La transferencia fue realizada mediante PowerShell utilizando el módulo **Active Directory**:

```powershell
Move-ADDirectoryServerOperationMasterRole `
-Identity GABRIEL-DC02 `
-OperationMasterRole InfrastructureMaster
```

Una vez completada la operación, el cambio fue validado dentro de la infraestructura para confirmar que el rol había sido asignado correctamente.

---

## Validación técnica

La validación se realizó verificando tanto la asignación del rol FSMO como las características actuales de la arquitectura del dominio.

Inicialmente se confirmó el propietario del **Infrastructure Master** mediante:

```powershell
Get-ADDomain | Select InfrastructureMaster
```

Resultado esperado:

```text
InfrastructureMaster
--------------------
GABRIEL-DC02.gabriel.local
```

Posteriormente se verificó la distribución completa de los FSMO Roles utilizando:

```cmd
netdom query fsmo
```

La validación confirmó que el rol **Infrastructure Master** fue transferido correctamente al controlador de dominio seleccionado, mientras que el resto de los FSMO Roles mantuvieron su asignación original.

---

### Validación de arquitectura Global Catalog

Debido a que el laboratorio cuenta con un único dominio y ambos Domain Controllers se encuentran configurados como **Global Catalog**, se analizó el impacto de esta configuración sobre el comportamiento del Infrastructure Master.

En una infraestructura con múltiples dominios, este rol mantiene actualizadas referencias hacia objetos pertenecientes a otros dominios cuando sus atributos cambian.

Sin embargo, en un entorno compuesto por un único dominio donde todos los Domain Controllers funcionan como Global Catalog, la actividad del Infrastructure Master es prácticamente inexistente, ya que no existen referencias externas entre dominios que deban mantenerse sincronizadas.

Esta validación permitió confirmar que el comportamiento observado corresponde con la arquitectura implementada en el laboratorio.


---

## Resultado obtenido

La transferencia del rol **Infrastructure Master** se completó correctamente y la infraestructura continuó operando con normalidad después del cambio.

La validación permitió confirmar no solamente la correcta asignación del rol, sino también comprender que su comportamiento depende directamente del diseño del bosque de Active Directory.

En el laboratorio implementado, al existir un único dominio con Domain Controllers configurados como Global Catalog, el rol mantiene una actividad limitada.

Sin embargo, en entornos con múltiples dominios su función resulta fundamental para conservar la consistencia de las referencias entre objetos dentro del bosque.

Una vez finalizadas las pruebas, el rol fue restaurado al propietario original del laboratorio para mantener la configuración base de la infraestructura y continuar con las siguientes etapas del proyecto.

---

## Conclusión del módulo

La implementación permitió completar la administración práctica de los cinco roles FSMO y comprender que cada uno posee una responsabilidad específica dentro de Active Directory.

A lo largo de este módulo se analizaron los principios del modelo Multi-Master, la necesidad de los Flexible Single Master Operations (FSMO) Roles y los procedimientos recomendados para su administración y validación en un entorno controlado.

Con la finalización de esta implementación queda completada la administración de los FSMO Roles del laboratorio, estableciendo una base sólida para continuar con el siguiente bloque dedicado a otros servicios fundamentales de Active Directory.