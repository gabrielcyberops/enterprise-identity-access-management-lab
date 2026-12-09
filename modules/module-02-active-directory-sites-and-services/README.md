# Module 02 - Active Directory Sites & Services

## Objetivo del módulo

Diseñar una topología lógica de Active Directory orientada a múltiples Sites para optimizar la replicación entre Controladores de Dominio distribuidos geográficamente.

El objetivo de este módulo es comprender cómo Active Directory administra la replicación, el tráfico entre sedes y la localización de servicios mediante Sites, Subnets y Site Links, estableciendo una infraestructura preparada para escenarios de crecimiento y administración distribuida.

---

## Contexto del módulo

La organización ha iniciado un proceso de expansión incorporando una nueva sede operativa.

Mantener todos los Controladores de Dominio dentro de un único Site provoca que Active Directory replique información sin considerar la ubicación física de los servidores ni las características de los enlaces de comunicación entre oficinas.

En organizaciones con múltiples sucursales esto puede generar un uso ineficiente del ancho de banda, aumentar los tiempos de convergencia de la replicación y dificultar la administración de la infraestructura.

Para resolver este escenario se implementará una arquitectura Multi-Site utilizando Active Directory Sites & Services.

---

## Arquitectura Propuesta

La infraestructura evolucionará desde un único Site lógico hacia una arquitectura distribuida compuesta por una sede central y una sucursal.

Cada ubicación será representada mediante un Site independiente dentro de Active Directory.

Cada Site dispondrá de su propio Domain Controller y las redes de la organización serán asociadas mediante objetos Subnet para permitir que clientes y servidores localicen automáticamente el Controlador de Dominio más cercano.

La comunicación entre ambos Sites será administrada mediante Site Links, permitiendo controlar el costo, la frecuencia y la programación de la replicación.

---

## Decisiones de Diseño

La arquitectura será implementada utilizando los siguientes componentes de Active Directory:

- Active Directory Sites
- Active Directory Subnets
- Site Links
- Replication Cost
- Replication Schedule
- Replication Topology
- Knowledge Consistency Checker (KCC)
- Intersite Topology Generator (ISTG)
- Bridgehead Servers

Cada uno de estos componentes representa una función específica dentro del proceso de autenticación, localización de servicios y replicación entre diferentes ubicaciones de la organización.

---

## Objetivos Técnicos

Al finalizar este módulo la infraestructura deberá ser capaz de:

- Representar múltiples ubicaciones físicas mediante Active Directory Sites.
- Asociar correctamente las Subnets de la organización a cada Site.
- Comprender la diferencia entre la topología física de red y la topología lógica de Active Directory.
- Configurar enlaces de replicación entre Sites.
- Analizar el impacto del Replication Cost sobre las rutas de replicación.
- Comprender el funcionamiento del Replication Schedule.
- Comprender el funcionamiento del Knowledge Consistency Checker (KCC).
- Comprender el rol del Intersite Topology Generator (ISTG).
- Comprender el funcionamiento de los Bridgehead Servers.
- Validar la replicación entre Domain Controllers ubicados en distintos Sites.
- Preparar la infraestructura para escenarios de crecimiento, escalabilidad y administración distribuida.

---

## Arquitectura de Implementación

Para el desarrollo del laboratorio se utilizará la siguiente arquitectura lógica.

### Sites

| Site | Función | Domain Controller |
|------|---------|-------------------|
| HQ-BuenosAires | Sede Central | GABRIEL-DC01 |
| Branch-Mendoza | Sucursal | GABRIEL-DC02 |


![01-sites-topology](assets/01-sites-topology.png)

> Topología lógica de Active Directory con dos Sites, cada uno asociado a su correspondiente Domain Controller.

### Subnets

| Subnet | Site Asociado |
|---------|---------------|
| 192.168.10.0/24 | HQ-BuenosAires |
| 192.168.20.0/24 | Branch-Mendoza |

![02-subnets-configuration](assets/02-subnets-configuration.png)

> Asociación de las subredes lógicas con sus respectivos Active Directory Sites.

### Site Link

La comunicación entre ambos Sites se administra mediante un Site Link de Active Directory.

Durante el laboratorio se analizaron los siguientes componentes:

- Replication Cost
- Replication Schedule
- Replication Topology
- Bridgehead Servers
- Knowledge Consistency Checker (KCC)
- Intersite Topology Generator (ISTG)

---

## Estrategia de Implementación

La implementación fue realizada de manera progresiva siguiendo una metodología orientada al análisis, diseño e implementación.

### Fase 1

Descubrimiento de la infraestructura existente.

### Fase 2

Diseño de la arquitectura Multi-Site.

### Fase 3

Creación del Site correspondiente a la sucursal.

### Fase 4

Creación y asociación de las Subnets.

### Fase 5

Reubicación lógica del segundo Domain Controller.

### Fase 6

Análisis del funcionamiento de los Site Links.

### Fase 7

Análisis de Replication Cost y Replication Schedule.

### Fase 8

Análisis del funcionamiento del KCC e ISTG.

### Fase 9

Validación de la topología de replicación.

---

## Implementación

Durante este módulo se llevaron a cabo las siguientes tareas:

- Análisis de la infraestructura inicial de Active Directory.
- Renombrado del Site principal a `HQ-BuenosAires`.
- Creación del Site `Branch-Mendoza`.
- Creación de las Subnets correspondientes a cada Site.
- Asociación de cada Subnet con su ubicación lógica.
- Reubicación de `GABRIEL-DC02` al Site `Branch-Mendoza`.
- Revisión del Site Link predeterminado (`DEFAULTIPSITELINK`).
- Análisis de Replication Cost.
- Análisis de Replication Schedule.
- Estudio del funcionamiento del Knowledge Consistency Checker (KCC).
- Estudio del rol del Intersite Topology Generator (ISTG).
- Validación de la replicación mediante herramientas nativas de Windows Server.

---

## Validación

La infraestructura fue validada utilizando herramientas nativas de Windows Server.

### Herramientas utilizadas

- `repadmin`
- `dcdiag`
- `nltest`
- `nslookup`

### Validaciones realizadas

| Validación | Resultado |
|------------|-----------|
| Creación de Sites | Correcto |
| Asociación de Subnets | Correcto |
| Reubicación lógica de DC02 | Correcto |
| Topología de replicación | Correcta |
| Conectividad entre Domain Controllers | Correcta |
| Resolución DNS | Correcta |
| Replicación entre Sites | Correcta |


---

## Resultado Obtenido

La infraestructura evolucionó desde un único Site hacia una arquitectura Multi-Site compuesta por una sede central y una sucursal.

Cada Site dispone de su correspondiente representación lógica dentro de Active Directory y se encuentra asociado a su respectiva Subnet.

La topología quedó preparada para administrar la autenticación y la replicación entre distintas ubicaciones utilizando los mecanismos nativos de Active Directory.

---

## Conclusión

La implementación de Active Directory Sites & Services permitió organizar la infraestructura utilizando una topología lógica basada en múltiples ubicaciones.

Aunque el laboratorio utiliza una única red física, la arquitectura implementada representa un escenario empresarial donde Active Directory puede administrar de forma eficiente la autenticación, la localización de servicios y la replicación entre sedes.

Este módulo establece la base necesaria para continuar con la administración avanzada de Active Directory en los siguientes módulos del laboratorio.