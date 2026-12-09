# Module 05 - Enterprise DNS Architecture

## Objetivo del módulo

Comprender el funcionamiento del servicio DNS dentro de una infraestructura Microsoft Enterprise e implementar una arquitectura de resolución de nombres integrada con Active Directory, aplicando buenas prácticas de administración, disponibilidad y mantenimiento.

Al finalizar este módulo será posible entender cómo Active Directory utiliza DNS para localizar servicios críticos, cómo se almacenan y replican las zonas integradas en el dominio y cuáles son las configuraciones fundamentales que permiten mantener una infraestructura estable y confiable.

Más allá de la implementación técnica, el objetivo principal es desarrollar el criterio necesario para comprender el funcionamiento interno de DNS y su impacto directo sobre todos los servicios del dominio.

---

## Contexto del módulo

Dentro de un entorno corporativo basado en Active Directory, prácticamente todas las operaciones dependen del correcto funcionamiento del servicio DNS. La autenticación de usuarios, la aplicación de Group Policy, la replicación entre controladores de dominio, la localización de servicios mediante registros SRV y la comunicación entre servidores utilizan DNS como mecanismo principal de resolución de nombres.

Por este motivo, DNS no debe entenderse únicamente como un servicio encargado de traducir nombres en direcciones IP. En una infraestructura empresarial representa uno de los componentes más críticos, ya que una configuración incorrecta puede provocar fallos de autenticación, problemas de replicación, errores de conectividad y una degradación general del funcionamiento del dominio.

Comprender cómo funciona DNS y cómo se integra con Active Directory constituye una habilidad esencial para cualquier administrador de infraestructura Windows, permitiendo diagnosticar incidentes, implementar nuevas configuraciones y mantener un entorno estable a largo plazo.

Este módulo desarrolla esos conocimientos mediante implementaciones prácticas que reflejan configuraciones utilizadas habitualmente en entornos corporativos reales.

---

## Alcance del módulo

Durante este módulo se implementarán y documentarán diferentes componentes relacionados con la arquitectura DNS del laboratorio, analizando tanto su funcionamiento como su integración con Active Directory.

Cada implementación estará orientada a comprender el propósito de la configuración realizada, su impacto dentro del entorno y las buenas prácticas asociadas a su administración.

Al finalizar este módulo se habrán desarrollado conocimientos prácticos sobre:

- Arquitectura del servicio DNS en entornos Microsoft.
- Integración entre DNS y Active Directory.
- Resolución de nombres dentro del dominio.
- Publicación y consulta de registros SRV.
- Descubrimiento de servicios mediante DC Locator.
- Redundancia y disponibilidad del servicio DNS.
- Validación del correcto funcionamiento del servicio DNS.
- Diagnóstico básico de problemas relacionados con la resolución de nombres y el descubrimiento de servicios.

Todas las implementaciones serán documentadas siguiendo un enfoque orientado a la comprensión de los conceptos, priorizando el análisis técnico y la justificación de cada configuración por encima de la simple ejecución de comandos.


# Implementation 01 — Active Directory-Integrated DNS Architecture

## Objetivo de la implementación

Comprender cómo Active Directory utiliza el servicio DNS como componente central para la resolución de nombres, la localización de servicios y la comunicación entre los distintos equipos del dominio.

Durante esta implementación se analizará la arquitectura DNS creada automáticamente junto con Active Directory, identificando los elementos fundamentales que permiten el correcto funcionamiento de la infraestructura.

---

## Diseño de la implementación

La implementación consistirá en analizar la arquitectura DNS generada automáticamente por Active Directory, verificando la integración entre ambos servicios e identificando los componentes que permiten la localización de controladores de dominio dentro de la infraestructura.

Durante el procedimiento se validará la existencia de la zona DNS del dominio, los registros generados automáticamente y la correcta integración del servicio DNS con Active Directory utilizando las herramientas administrativas incluidas en Windows Server.

---

## Riesgo mitigado

Comprender el funcionamiento de la arquitectura DNS integrada con Active Directory reduce significativamente el riesgo de implementar configuraciones incorrectas que puedan afectar la autenticación de usuarios, la replicación entre controladores de dominio, la aplicación de Group Policy o la disponibilidad general del dominio.

Además, proporciona las bases necesarias para diagnosticar incidentes relacionados con resolución de nombres antes de aplicar cambios sobre la infraestructura.

---

## Procedimiento realizado

Se realizó un análisis de la arquitectura DNS implementada automáticamente durante la promoción del Domain Controller, utilizando la consola **DNS Manager** para identificar la estructura de las zonas administradas por Active Directory.

Como primer paso se verificó la organización de las **Forward Lookup Zones**, identificando la existencia de dos zonas principales:

- **gabriel.local**, correspondiente a la zona DNS principal del dominio.
- **_msdcs.gabriel.local**, utilizada por Active Directory para publicar información crítica relacionada con los servicios del bosque.

Durante el análisis se comprendió que ambas zonas cumplen funciones diferentes dentro de la infraestructura. Mientras la zona principal almacena los registros tradicionales del dominio, la zona **_msdcs** es utilizada por Active Directory para publicar información necesaria para la localización de servicios y la comunicación entre controladores de dominio.

Posteriormente se validó la resolución de nombres internos mediante el comando:

```powershell
Resolve-DnsName gabriel-dc01.gabriel.local
```

confirmando que el servicio DNS resolvía correctamente el nombre del controlador de dominio.

Finalmente se ejecutó la herramienta de diagnóstico:

```powershell
dcdiag /test:dns
```

con el objetivo de comprobar el estado de integración entre Active Directory y el servicio DNS.

Durante la revisión de la arquitectura también se identificó la existencia de registros de servicio (SRV) dentro de la estructura DNS del dominio, los cuales serán analizados en detalle en la siguiente implementación.

---

## Validación técnica

Para verificar el correcto funcionamiento de la implementación se utilizaron las siguientes herramientas:

- **DNS Manager**, para analizar la arquitectura DNS integrada con Active Directory.
- **Resolve-DnsName**, para validar la resolución de nombres internos del dominio.
- **DCDIAG (/test:dns)**, para comprobar el estado del servicio DNS y su integración con Active Directory.

Las validaciones confirmaron que la infraestructura DNS se encuentra correctamente integrada con el dominio y que los servicios críticos publicados por Active Directory están disponibles para los equipos del entorno.

---

## Evidencias

### Evidencia 01

Arquitectura DNS generada automáticamente por Active Directory, mostrando la zona principal del dominio (`gabriel.local`) y la zona especializada (`_msdcs.gabriel.local`) utilizada para la publicación de servicios del bosque.

![01-01-dns-forward-lookup-zone-architecture](assets/01-01-dns-forward-lookup-zone-architecture.png)

---

### Evidencia 02

Validación del servicio DNS mediante la herramienta **DCDIAG**, confirmando que Active Directory reconoce la infraestructura DNS como operativa y correctamente integrada con el dominio.

![01-02-dcdiag-dns-validation](assets/01-02-dcdiag-dns-validation.png)

---

## Conclusión de la implementación

Esta implementación permitió comprender que DNS constituye uno de los componentes fundamentales de Active Directory y que su función va mucho más allá de la simple resolución de nombres.

Antes de realizar configuraciones avanzadas sobre el servicio DNS, resultó indispensable comprender la arquitectura generada automáticamente por Active Directory, ya que todas las implementaciones posteriores se apoyarán sobre esta base.

A partir de esta implementación, el siguiente paso será analizar cómo Active Directory utiliza los registros **SRV (Service Records)** para descubrir automáticamente los servicios publicados por los controladores de dominio y comprender el proceso de localización utilizado durante la autenticación y la comunicación dentro del dominio.




# Implementation 02 — Active Directory Service Discovery with DNS SRV Records

## Objetivo de la implementación

Comprender cómo Active Directory utiliza los registros DNS de tipo SRV para publicar automáticamente los servicios disponibles en los controladores de dominio y cómo los equipos del dominio utilizan dicha información para localizar un Domain Controller sin necesidad de conocer previamente su nombre o dirección IP.

---

# Diseño de la implementación

Para comprender el proceso de descubrimiento de servicios de Active Directory se realizó una validación siguiendo el mismo flujo que utiliza un cliente durante el inicio de sesión.

La implementación se dividió en tres etapas:

- Verificar que Active Directory publica automáticamente los servicios mediante registros SRV.
- Analizar la información contenida en un registro SRV de LDAP.
- Validar cómo un cliente consulta esos registros para localizar un controlador de dominio.

Durante la implementación no se crearon registros manualmente. El objetivo fue comprender y validar el funcionamiento interno del mecanismo de Service Discovery utilizado por Active Directory.

---

# Procedimiento realizado

## Etapa 1 — Verificación de los registros SRV publicados por Active Directory

Se inspeccionó la zona DNS integrada:

```text
_msdcs.gabriel.local
```

Dentro de:

```text
dc
└── _tcp
```

se verificó que ambos controladores de dominio publicaban automáticamente los servicios LDAP y Kerberos mediante registros SRV.

Esta validación permitió comprobar que Active Directory no publica únicamente los nombres de los servidores, sino los servicios que cada controlador de dominio ofrece a los clientes.

---

## Etapa 2 — Análisis del registro SRV de LDAP

Se inspeccionó el registro:

```text
_ldap._tcp.dc._msdcs.gabriel.local
```

El registro contenía la siguiente información:

```text
Service:      _ldap
Protocol:     _tcp
Priority:     0
Weight:       100
Port number:  389
Host offering this service:
gabriel-dc01.gabriel.local
```

Durante el análisis se validó el propósito de cada uno de sus campos:

| Campo | Función |
|--------|---------|
| Service | Servicio publicado por el controlador de dominio. |
| Protocol | Protocolo utilizado por dicho servicio. |
| Priority | Orden de preferencia cuando existen varios servidores disponibles. |
| Weight | Distribución de carga entre servidores con la misma prioridad. |
| Port | Puerto utilizado por el servicio. |
| Host offering this service | Nombre del servidor que ofrece el servicio. |

El análisis permitió comprobar que el registro SRV no devuelve una dirección IP, sino el nombre completo (FQDN) del controlador de dominio encargado de proporcionar el servicio.

---

## Etapa 3 — Validación del descubrimiento del servicio desde un cliente

Desde un equipo del dominio se ejecutó la siguiente consulta DNS:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.gabriel.local
```

La consulta devolvió ambos controladores de dominio junto con los parámetros publicados por los registros SRV:

- Priority
- Weight
- Port
- Target (Host)

La salida también permitió comprobar que los nombres obtenidos podían resolverse posteriormente a sus respectivas direcciones IP.

Con esta validación se confirmó que un cliente no necesita conocer previamente ningún Domain Controller.

Únicamente consulta el servicio requerido y DNS devuelve automáticamente los servidores capaces de proporcionarlo.

---

# Validación técnica

La implementación quedó validada mediante tres comprobaciones.

### Validación 1

Se comprobó que Active Directory publica automáticamente registros SRV para los servicios LDAP y Kerberos dentro de la zona `_msdcs`.

### Validación 2

Se verificó que un registro SRV contiene toda la información necesaria para localizar un servicio:

- Servicio
- Protocolo
- Prioridad
- Peso
- Puerto
- Host de destino

### Validación 3

Se confirmó que un cliente puede consultar dichos registros mediante DNS y obtener automáticamente los controladores de dominio disponibles junto con la información necesaria para iniciar la comunicación.

El flujo validado durante la implementación fue el siguiente:

### Flujo validado durante la implementación

1. El cliente realiza una consulta DNS de tipo SRV para localizar el servicio LDAP del dominio.
2. DNS responde con los registros SRV publicados por los controladores de dominio que ofrecen dicho servicio.
3. El cliente obtiene el FQDN de los controladores de dominio disponibles.
4. El FQDN se resuelve mediante un registro DNS de tipo A para obtener la dirección IP correspondiente.
5. Con la dirección IP obtenida, el cliente puede iniciar la comunicación con el servicio LDAP utilizando TCP 389.

---

# Evidencias

## Evidencia 01 — Publicación automática de registros SRV

![02-01-ad-service-srv-record-publication](assets/02-01-ad-service-srv-record-publication.png)

La imagen muestra la zona `_msdcs.gabriel.local`, donde Active Directory publica automáticamente los registros SRV correspondientes a los servicios LDAP y Kerberos para ambos controladores de dominio.

Esta evidencia demuestra que Active Directory organiza el descubrimiento de servicios mediante DNS sin necesidad de configuraciones manuales.

---

## Evidencia 02 — Propiedades del registro SRV de LDAP

![02-02-ldap-srv-record-properties](assets/02-02-ldap-srv-record-properties.png)

La imagen muestra las propiedades completas del registro `_ldap`, incluyendo los campos Service, Protocol, Priority, Weight, Port y Host offering this service.

Esta evidencia permite comprender la información que un cliente utilizará posteriormente para localizar el servicio LDAP.

---

## Evidencia 03 — Validación del Service Discovery mediante DNS

![02-03-ldap-srv-service-discovery-validation](assets/02-03-ldap-srv-service-discovery-validation.png)

La imagen muestra el resultado de la consulta:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.gabriel.local
```

La consulta confirma que un cliente puede descubrir automáticamente los controladores de dominio disponibles junto con su prioridad, peso, puerto y nombre del servidor.

El mensaje inicial mostrado por `nslookup` no afectó la resolución del registro SRV, ya que la consulta devolvió correctamente la información publicada por Active Directory.


---

# Conclusión de la implementación

Los registros SRV constituyen el mecanismo que permite desacoplar a los clientes de un controlador de dominio específico.

En lugar de conocer previamente qué servidor debe utilizarse, los equipos consultan DNS para descubrir dinámicamente qué controladores ofrecen servicios como LDAP o Kerberos.

Comprender este mecanismo resulta fundamental para diagnosticar problemas relacionados con el inicio de sesión, la autenticación o el descubrimiento de controladores de dominio, ya que permite identificar rápidamente si el problema se encuentra en la publicación de los servicios, en la resolución DNS o en el propio proceso de autenticación.


# Implementation 03 — Domain Controller DNS Registration and Dynamic Updates

## Objetivo de la implementación

Comprender cómo los Domain Controllers publican y mantienen automáticamente la información DNS necesaria para que Active Directory pueda funcionar correctamente.

Esta implementación analiza el proceso mediante el cual un Domain Controller registra información dentro de DNS utilizando mecanismos como Netlogon y Dynamic DNS Updates.

La pregunta principal que responde esta implementación es:

> ¿Cómo llegan a existir dentro de DNS los registros que posteriormente utilizan los clientes para descubrir servicios de Active Directory?

---

## Diseño de la implementación

En la Implementation 02 — Active Directory Service Discovery with DNS SRV Records se analizó cómo los clientes consultan DNS para localizar servicios disponibles en los Domain Controllers.

En esta implementación se analiza el proceso anterior:

```
¿Cómo fueron publicados esos registros dentro de DNS?
```

El objetivo es comprender el flujo interno de publicación:

```
Domain Controller

        ↓

Netlogon Service

        ↓

Identificación de registros necesarios

        ↓

Dynamic DNS Update

        ↓

DNS Server

        ↓

Registros DNS publicados
```

No se busca repetir la validación de registros SRV realizada anteriormente.

El objetivo es comprender cómo Active Directory genera y mantiene la información que posteriormente será utilizada durante el proceso de Service Discovery.

---

## Componentes involucrados

Esta implementación analiza el proceso mediante el cual los Domain Controllers publican automáticamente información dentro de DNS para que los clientes puedan localizar los servicios de Active Directory.

Los principales componentes involucrados son:

- **Dynamic DNS Registration:** mecanismo utilizado por los Domain Controllers para registrar y actualizar automáticamente información dentro de DNS.

- **Netlogon:** servicio de Windows encargado de participar en la publicación de registros necesarios para el descubrimiento de servicios de Active Directory.

- **DNS Dynamic Updates:** mecanismo que permite crear o actualizar registros DNS sin intervención manual.

- **Registros A y SRV:** registros utilizados por Active Directory para publicar tanto la ubicación de los servidores como los servicios disponibles dentro del dominio.


---

## Implementación

## Etapa 1 — Análisis de los registros identificados por el Domain Controller

Se analizó el archivo:

```
C:\Windows\System32\Config\netlogon.dns
```

Este archivo fue utilizado como referencia para comprender qué registros DNS identifica el Domain Controller como necesarios para su funcionamiento.

Durante el análisis se observaron registros relacionados con:

- LDAP.
- Kerberos.
- Global Catalog.
- Resolución del propio Domain Controller.
- Servicios relacionados con Active Directory.

El archivo `netlogon.dns` no representa una zona DNS ni es consultado directamente por los clientes.

Su utilidad principal es servir como referencia durante tareas de diagnóstico y comprensión del proceso de registro.

---

## Etapa 2 — Análisis del flujo de registro DNS

Se analizó el mecanismo mediante el cual un Domain Controller participa en la publicación automática de información DNS.

El flujo conceptual observado fue:

```
Domain Controller inicia

        ↓

Netlogon identifica registros necesarios

        ↓

Dynamic DNS Update

        ↓

DNS Server procesa la actualización

        ↓

Registros DNS publicados
```

Este proceso permite que Active Directory mantenga la información necesaria sin depender de la creación manual de registros.

---

## Etapa 3 — Relación con Service Discovery

Se relacionó el proceso de registro DNS con la implementación anterior.

### Implementation 02 — Service Discovery

```
Cliente

↓ 

Consulta DNS

↓

Obtiene registros SRV

↓

Localiza servicios AD
```

### Implementation 03 — DNS Registration

```
Domain Controller

↓

Publica información DNS

↓

Servicios disponibles para consultas
```

La diferencia principal es:

- Service Discovery explica cómo los clientes consumen información DNS.
- DNS Registration explica cómo esa información es generada y mantenida.

---

# Riesgo mitigado

Una publicación incorrecta o incompleta de registros DNS puede impedir que los equipos del dominio localicen correctamente los servicios de Active Directory.

Comprender este proceso permite identificar si un problema de autenticación o localización de Domain Controllers está relacionado con:

- Registros DNS ausentes.
- Fallos en actualizaciones dinámicas.
- Problemas de publicación de servicios.

---

# Validación técnica

La implementación quedó validada mediante el análisis del mecanismo de publicación DNS utilizado por Active Directory.

Se confirmó que:

- Los Domain Controllers necesitan publicar información DNS para poder ser localizados.
- Netlogon participa en el proceso de registro de información utilizada por Active Directory.
- DNS Dynamic Updates permiten mantener registros automáticamente.
- Los registros utilizados durante Service Discovery dependen de una publicación previa dentro de DNS.


---

# Conclusión de la implementación

Los registros DNS utilizados por Active Directory no aparecen como configuraciones aisladas creadas manualmente.

Los Domain Controllers utilizan mecanismos internos como Netlogon y DNS Dynamic Updates para registrar y mantener la información necesaria para que servicios como LDAP, Kerberos y Global Catalog puedan ser descubiertos.

Comprender la diferencia entre publicación y descubrimiento permite diagnosticar problemas reales de Active Directory separando:

```
Problemas de registro DNS

        vs

Problemas posteriores de autenticación o comunicación
```

Esta implementación completa la segunda parte del flujo de Active Directory DNS:

```
Implementation 02

Cliente descubre servicios mediante DNS

            ↓

Implementation 03

Domain Controller publica esos servicios dentro de DNS
```


# Implementation 04 — Domain Controller Discovery Process

## Objetivo de la implementación

Comprender cómo un cliente de Active Directory descubre un Domain Controller disponible dentro de la infraestructura del dominio.

Durante esta implementación se analizará el proceso de descubrimiento realizado por DC Locator y su integración con Active Directory Sites and Services y DNS para localizar automáticamente un controlador de dominio.

El objetivo es demostrar cómo un cliente determina su ubicación lógica dentro de la infraestructura y utiliza dicha información para encontrar un Domain Controller adecuado antes de iniciar procesos como la autenticación mediante Kerberos.

> **¿Cómo descubre un cliente de Active Directory qué Domain Controller debe utilizar antes de autenticarse en el dominio?**

## Arquitectura y flujo de funcionamiento

Cuando un cliente necesita comunicarse con Active Directory, primero debe localizar un Domain Controller disponible. Este proceso no depende de una configuración manual, sino que se realiza dinámicamente mediante la información de red del cliente y los servicios publicados en DNS.

El flujo general es el siguiente:

```text
Cliente

↓

Obtiene su dirección IP

↓

Determina el Site al que pertenece
mediante la asociación Subnet → Site

↓

DC Locator inicia el proceso de descubrimiento

↓

Consulta los registros DNS SRV
específicos del Site

↓

DNS responde con los Domain Controllers
que ofrecen el servicio solicitado

↓

El cliente selecciona un Domain Controller
disponible dentro de su Site

↓

Comienza la comunicación con Active Directory
```

En esta primera etapa se analizará el comportamiento normal del proceso, donde el cliente dispone de un Domain Controller dentro de su mismo Site.


## Diseño de la implementación

Para comprender el proceso de descubrimiento de un Domain Controller, la implementación se dividió en etapas que permiten validar cada una de las decisiones que toma un cliente antes de iniciar la autenticación.

En esta primera etapa se analizará el comportamiento normal del proceso cuando existe un Domain Controller disponible dentro del mismo Site que el cliente.

El objetivo es demostrar que el cliente:

- Determina correctamente el Site al que pertenece.
- Inicia el proceso DC Locator.
- Consulta los registros DNS SRV específicos de su Site.
- Descubre un Domain Controller disponible para los servicios solicitados.

Las siguientes etapas de la implementación analizarán escenarios donde el cliente no dispone de un Domain Controller local y Active Directory debe seleccionar una alternativa.

## Implementación

### Etapa 1 — Descubrimiento de un Domain Controller dentro del mismo Site

El primer escenario consistió en validar el funcionamiento normal del proceso de descubrimiento de un Domain Controller cuando el cliente y el controlador pertenecen al mismo Active Directory Site.

#### Determinación del Site del cliente

Se verificó que el cliente identificara correctamente el Site asociado a su dirección IP utilizando la información de Subnets configurada en Active Directory.

Validación realizada:

```powershell
nltest /dsgetsite
```

Resultado obtenido:

```text
HQ-BuenosAires
```

Con esta validación se confirmó que el cliente pudo determinar correctamente su ubicación lógica dentro de la infraestructura.

---

#### Descubrimiento del Domain Controller

Una vez identificado el Site, se validó el proceso DC Locator para comprobar que el cliente pudiera localizar un Domain Controller disponible dentro del dominio.

Validación realizada:

```powershell
nltest /dsgetdc:gabriel.local
```

Resultado obtenido:

```text
DC: \\gabriel-dc01.gabriel.local
Address: \\192.168.10.10

Nombre de sitio DC: HQ-BuenosAires

```

Esta validación confirmó que DC Locator seleccionó correctamente un Domain Controller perteneciente al mismo Site que el cliente.

---

#### Publicación de servicios mediante DNS SRV

Finalmente se verificó que el Domain Controller publicara correctamente los servicios necesarios mediante registros DNS SRV específicos del Site.

Se realizaron consultas para los servicios LDAP y Kerberos.

Consulta LDAP:

```powershell
Resolve-DnsName -Type SRV "_ldap._tcp.HQ-BuenosAires._sites.dc._msdcs.gabriel.local"
```

Resultado:

```text
gabriel-dc01.gabriel.local
Puerto: 389
```

Consulta Kerberos:

```powershell
Resolve-DnsName -Type SRV "_kerberos._tcp.HQ-BuenosAires._sites.dc._msdcs.gabriel.local"
```

Resultado:

```text
gabriel-dc01.gabriel.local
Puerto: 88
```

Estas validaciones demostraron que el cliente pudo localizar los servicios publicados por el Domain Controller mediante DNS antes de iniciar el proceso de autenticación.

### Etapa 2 — Domain Controller Re-evaluation After Infrastructure Change

Una vez validado el comportamiento normal del proceso de descubrimiento, se modificó una única condición de la infraestructura para analizar cómo responde DC Locator cuando el Domain Controller preferido deja de estar disponible.

El objetivo de esta etapa fue comprobar si el cliente era capaz de localizar automáticamente otro Domain Controller sin modificar su configuración de red, su pertenencia al dominio ni la topología de Active Directory.

Para ello se apagó únicamente **GABRIEL-DC01**, manteniendo operativo **GABRIEL-DC02**. Antes de iniciar una nueva búsqueda se eliminaron los tickets Kerberos almacenados en caché y se forzó una nueva ejecución del proceso DC Locator para evitar reutilizar información previamente obtenida.

Validaciones realizadas:

```powershell
klist purge
```

```powershell
nltest /dsgetdc:gabriel.local /force
```

```powershell
nltest /dsgetdc:gabriel.local
```

```powershell
Resolve-DnsName -Type SRV "_ldap._tcp.HQ-BuenosAires._sites.dc._msdcs.gabriel.local"
```

Resultados observados:

- El cliente continuó perteneciendo al Site **HQ-BuenosAires**.
- DC Locator dejó de seleccionar **GABRIEL-DC01** y localizó automáticamente **GABRIEL-DC02**, perteneciente al Site **Branch-Mendoza**.
- La consulta DNS SRV del Site continuó devolviendo el registro correspondiente a **GABRIEL-DC01**, demostrando que la información publicada por DNS y la decisión final tomada por DC Locator forman parte de procesos diferentes.
- Se verificó adicionalmente que **GABRIEL-DC02** mantenía publicados correctamente los recursos **SYSVOL** y **NETLOGON**, y que el estado de SYSVOL era correcto mediante `dcdiag`, confirmando que el controlador podía continuar prestando servicios al dominio.

Esta etapa permitió observar que la indisponibilidad del Domain Controller preferido no modifica el Site al que pertenece el cliente. En cambio, provoca que DC Locator vuelva a evaluar la infraestructura disponible y seleccione otro Domain Controller capaz de atender la solicitud de autenticación.


## Validación técnica

Las validaciones realizadas permitieron confirmar el comportamiento esperado del proceso DC Locator frente a un cambio en la disponibilidad de la infraestructura.

- `nltest /dsgetdc` confirmó que el cliente seleccionó automáticamente un Domain Controller diferente cuando el controlador preferido dejó de estar disponible.
- El resultado obtenido demostró que el cliente mantuvo su pertenencia al Site **HQ-BuenosAires**, independientemente del Domain Controller utilizado.
- La consulta DNS SRV mostró que la información publicada por DNS y la decisión final tomada por DC Locator corresponden a procesos distintos.
- La verificación de **SYSVOL** y **NETLOGON** en **GABRIEL-DC02** confirmó que el controlador alternativo se encontraba operativo y podía continuar prestando servicios al dominio.

En conjunto, estas validaciones demostraron que la continuidad del proceso de autenticación no depende de un único Domain Controller, sino de la capacidad de DC Locator para localizar automáticamente un controlador disponible dentro de la infraestructura.

## Evidencias

### Reevaluación del Domain Controller

La siguiente captura muestra el resultado obtenido al forzar una nueva ejecución de DC Locator luego de que el Domain Controller preferido dejara de estar disponible.

![04-01-dc-locator-domain-controller-reevaluation](assets/04-01-dc-locator-domain-controller-reevaluation.png)

Puede observarse que el cliente continúa perteneciendo al Site **HQ-BuenosAires**, mientras que el controlador seleccionado pasa a ser **GABRIEL-DC02**, perteneciente al Site **Branch-Mendoza**, demostrando que DC Locator reevaluó la infraestructura y seleccionó automáticamente un controlador alternativo.


## Conclusión de la implementación

Esta implementación permitió comprobar que el proceso DC Locator no depende de un Domain Controller específico, sino que evalúa dinámicamente la infraestructura disponible cada vez que un cliente necesita localizar un controlador de dominio.

Cuando el Domain Controller preferido dejó de estar disponible, el cliente conservó su pertenencia al mismo Active Directory Site y DC Locator seleccionó automáticamente otro Domain Controller operativo para continuar prestando el servicio.

Con esta implementación quedó demostrado que la alta disponibilidad en Active Directory no depende únicamente de la existencia de múltiples Domain Controllers, sino también del mecanismo utilizado por los clientes para descubrir y seleccionar automáticamente el controlador más adecuado según el estado de la infraestructura.


# Implementation 05 — DNS Availability and Active Directory Service Discovery


## Objetivo de la implementación

En las implementaciones anteriores se analizó cómo Active Directory publica información dentro de DNS y cómo los clientes utilizan dicha información mediante el proceso **DC Locator** para localizar los servicios del dominio.

El objetivo de esta implementación es analizar el comportamiento de Active Directory cuando uno de los servidores DNS utilizados por los clientes deja de estar disponible, manteniendo operativo el resto de los servicios del Domain Controller.

A diferencia de una falla completa de un controlador de dominio, donde múltiples servicios de Active Directory dejan de estar disponibles simultáneamente, en esta implementación se modifica únicamente la disponibilidad del servicio **DNS Server** para observar el impacto sobre el proceso de resolución y descubrimiento de servicios del dominio.

La finalidad es demostrar la dependencia existente entre Active Directory y DNS, y validar cómo una arquitectura con múltiples servidores DNS permite mantener disponible la información necesaria para que los clientes continúen localizando los servicios del dominio.


---

## Arquitectura y flujo de funcionamiento

Cuando un equipo necesita utilizar un servicio de Active Directory, no conoce previamente qué **Domain Controller** debe contactar. En su lugar, inicia una consulta al servidor DNS configurado en su interfaz de red para obtener la información publicada por el dominio.

El servidor DNS responde utilizando los registros **SRV** registrados automáticamente por Active Directory. A partir de esa información, el proceso **DC Locator** identifica un **Domain Controller** que pueda proporcionar el servicio solicitado y el cliente establece la comunicación con dicho servidor para continuar con operaciones como la autenticación, la aplicación de directivas o el acceso a otros servicios del dominio.

De forma simplificada, el flujo puede representarse de la siguiente manera:

```text
Cliente de dominio
        │
        │ Consulta DNS
        ▼
Servidor DNS
        │
        │ Registros SRV de Active Directory
        ▼
DC Locator
        │
        │ Selección del Domain Controller
        ▼
Servicios de Active Directory
```

La disponibilidad de este proceso depende de que el cliente pueda consultar un servidor DNS que contenga la información publicada por Active Directory. Cuando la infraestructura dispone de múltiples servidores DNS, el cliente puede continuar obteniendo los registros necesarios para localizar los servicios del dominio incluso si uno de ellos deja de estar disponible.

---

## Diseño de la implementación

La implementación se desarrollará sobre una infraestructura donde el cliente tenga configurados dos servidores DNS pertenecientes al dominio.

En una primera etapa se validará el funcionamiento normal del entorno, verificando que el cliente puede resolver el nombre del dominio, consultar los registros **SRV** publicados por Active Directory y localizar correctamente un **Domain Controller** mediante el proceso **DC Locator**.

Posteriormente se provocará una interrupción controlada sobre el servidor DNS utilizado inicialmente por el cliente. Este cambio permitirá observar cómo se modifica el proceso de resolución y determinar si el cliente continúa siendo capaz de descubrir los servicios del dominio utilizando el servidor DNS restante.

Finalmente, se validará el comportamiento de Active Directory después del cambio, comprobando si el cliente mantiene la capacidad de localizar un **Domain Controller** y diferenciando claramente un problema relacionado con la disponibilidad del servicio DNS de una falla en los propios servicios de Active Directory.

El objetivo de este escenario no será demostrar un fallo de la infraestructura, sino analizar los mecanismos que permiten mantener la disponibilidad del proceso de descubrimiento de servicios cuando existe redundancia en los servidores DNS del dominio.

---

# Implementación

## Etapa 1 — Validación del funcionamiento normal de la infraestructura

Antes de introducir cualquier modificación en la infraestructura, es necesario establecer una línea base que represente el funcionamiento normal del cliente dentro del dominio. Esta referencia permitirá comparar posteriormente el comportamiento del proceso de descubrimiento de servicios una vez que uno de los servidores DNS deje de estar disponible.

Durante esta etapa no se realizan cambios sobre la infraestructura. El objetivo consiste únicamente en verificar que el cliente dispone de una configuración DNS correcta, que puede consultar la información publicada por Active Directory y que el proceso **DC Locator** localiza un **Domain Controller** sin inconvenientes.

Para ello se validarán los siguientes aspectos:

- Configuración de los servidores DNS del cliente.
- Resolución del nombre del dominio.
- Consulta de los registros **SRV** publicados por Active Directory.
- Localización de un **Domain Controller** mediante **DC Locator**.

Estas comprobaciones constituyen la línea base de la implementación y servirán como punto de comparación para analizar el impacto producido por la indisponibilidad controlada del servicio DNS en las etapas siguientes.




## Evidencias

Evidencia 05-01. Configuración DNS del cliente de dominio con ambos servidores DNS configurados antes de iniciar la implementación.

![05-01-client-dns-configuration](assets/05-01-client-dns-configuration.png)

Evidencia 05-02. Validación del funcionamiento normal del proceso DC Locator antes de modificar la disponibilidad del servicio DNS.

![05-02-baseline-dc-locator](assets/05-02-baseline-dc-locator.png)



## Etapa 2 — Modificación controlada de la disponibilidad del servicio DNS

Una vez establecida la línea base del funcionamiento normal de la infraestructura, el siguiente paso consiste en modificar de forma controlada la disponibilidad del servicio DNS para analizar cómo afecta este cambio al proceso de descubrimiento de servicios de Active Directory.

Es importante destacar que el objetivo de esta etapa no es provocar una interrupción del dominio ni generar una falla sobre Active Directory. Para aislar el comportamiento que se desea estudiar, únicamente se modifica la disponibilidad del servicio **DNS Server** en uno de los Domain Controllers de la infraestructura.

Durante esta etapa no se realizan cambios sobre los servicios de Active Directory, la replicación del dominio ni la configuración del cliente. De esta manera, cualquier diferencia observada en las validaciones posteriores podrá atribuirse exclusivamente a la indisponibilidad del servidor DNS utilizado inicialmente.

Con este cambio, el escenario queda preparado para analizar si el cliente es capaz de continuar obteniendo la información necesaria para localizar los servicios del dominio utilizando el servidor DNS restante.



## Evidencias 

Evidencia 05-03. Detención controlada del servicio DNS Server en uno de los Domain Controllers para simular la indisponibilidad de un servidor DNS dentro de la infraestructura.

![05-03-dns-service-unavailable](assets/05-03-dns-service-unavailable.png)


## Etapa 3 — Validación del comportamiento posterior al cambio

Una vez modificada la disponibilidad del servicio DNS, se vuelven a realizar las validaciones utilizadas durante la base inicial para analizar el comportamiento del cliente bajo las nuevas condiciones de la infraestructura.

El objetivo de esta etapa no es comprobar nuevamente el funcionamiento de DNS de forma aislada, sino verificar si el proceso completo de descubrimiento de servicios de Active Directory continúa operativo cuando uno de los servidores DNS deja de estar disponible.

Durante esta etapa se analiza si el cliente puede continuar:

- resolviendo el dominio;
- obteniendo la información publicada por Active Directory;
- localizando un Domain Controller mediante el proceso DC Locator.

La comparación entre el estado inicial y el estado posterior permite determinar si la redundancia implementada en los servidores DNS mantiene disponible el proceso de descubrimiento de servicios del dominio.

---

## Resolución del dominio después de la modificación del servicio DNS

La primera validación consiste en comprobar si el cliente continúa pudiendo resolver el nombre del dominio después de que uno de los servidores DNS deja de estar disponible.

Para esta prueba se utiliza una consulta DNS sobre el dominio:

```powershell
nslookup gabriel.local
```

El objetivo de esta validación es confirmar desde qué servidor DNS está obteniendo respuesta el cliente y verificar que la resolución del dominio continúa funcionando utilizando el servidor DNS disponible.

El resultado esperado es que el cliente pueda obtener la información del dominio sin depender exclusivamente del servidor DNS que fue retirado del escenario.

### Evidencia


> Evidencia de la resolución del dominio desde el cliente después de modificar la disponibilidad de uno de los servidores DNS, mostrando que la infraestructura continúa respondiendo utilizando el servicio DNS disponible.

![05-04-dns-resolution-after-change](assets/05-04-dns-resolution-after-change.png)

---

## Localización del Domain Controller después de la modificación del servicio DNS

Después de comprobar que la resolución DNS continúa funcionando, se valida nuevamente el proceso de descubrimiento de servicios mediante DC Locator.

Para esta prueba se utiliza:

```powershell
nltest /dsgetdc:gabriel.local
```

Esta validación permite comprobar que el cliente continúa obteniendo la información necesaria para localizar un Domain Controller dentro del dominio.

El objetivo no es demostrar que el Domain Controller seleccionado debe cambiar, sino confirmar que el proceso de descubrimiento continúa operativo aun cuando uno de los servidores DNS dejó de estar disponible.

En este escenario es esperado que el resultado pueda mantenerse igual al estado inicial, ya que el cliente sigue utilizando un Domain Controller válido dentro del mismo sitio y la información necesaria continúa disponible mediante DNS.


---

# Conclusión del módulo

Durante este módulo se analizó el rol que cumple DNS dentro de una infraestructura Active Directory empresarial, no solamente como un servicio de resolución de nombres, sino como un componente fundamental para el descubrimiento y disponibilidad de los servicios del dominio.

A través de las distintas implementaciones se pudo comprender cómo Active Directory utiliza DNS para publicar información mediante registros específicos, cómo los clientes consultan esos registros para localizar servicios y cómo el proceso **DC Locator** utiliza esa información para encontrar un **Domain Controller** adecuado según el contexto de la solicitud.

También se validó la importancia de una arquitectura DNS correctamente diseñada, observando que la disponibilidad de los servicios de identidad depende de que los clientes puedan acceder a la información necesaria para descubrir los componentes del dominio. La implementación de redundancia en los servidores DNS permite mantener este proceso operativo incluso ante la indisponibilidad controlada de uno de los servidores de resolución.

Como resultado, este módulo permitió comprender la relación completa entre:

```text
DNS
 ↓
Registros de Active Directory
 ↓
Descubrimiento de servicios
 ↓
DC Locator
 ↓
Domain Controller
 ↓
Servicios principales de Active Directory
```

Esta relación demuestra que DNS no es un servicio independiente dentro de Active Directory, sino una pieza esencial de la arquitectura de identidad empresarial y un factor determinante para garantizar la disponibilidad y continuidad operativa del entorno.