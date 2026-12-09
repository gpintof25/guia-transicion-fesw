# M4 — Documentación del software

[Volver al inicio](../README.md)

## Propósito y aplicabilidad

Este módulo busca facilitar la preparación de la
documentación necesaria para comprender, utilizar,
configurar o continuar desarrollando el software.

Utilízalo cuando necesites entregar instrucciones a
otras personas, facilitar la reutilización del
software o conservar el conocimiento adquirido
durante el proyecto.

## Información necesaria

- Destino previsto para el software.
- Características y funcionalidades del sistema.
- Tecnologías, dependencias y servicios utilizados.
- Documentación existente.
- Personas a quienes estará dirigida la documentación.

Si dispones de un inventario de recursos tecnológicos,
puedes utilizarlo para identificar los servicios y
dependencias que deben documentarse.

## Procedimiento

### Paso 1. Identificar las necesidades de documentación

Revisa la documentación elaborada durante Feria de
Software y determina qué información puede
aprovecharse, actualizarse o complementarse.

Identifica quiénes necesitarán consultar la
documentación y qué actividades deberán realizar.

| Actividad | Información necesaria |
| --- | --- |
| Comprender el software | Propósito, funcionalidades y estado actual. |
| Utilizar el software | Requisitos, instalación, acceso e instrucciones de uso. |
| Retomar su desarrollo | Tecnologías, dependencias, configuración, estructura y ejecución del código. |
| Administrar el software | Servicios utilizados, configuración, despliegue y actividades de administración. |

Un mismo proyecto puede requerir documentación
para distintas actividades y destinatarios.

No es necesario elaborar documentos independientes
si la información puede organizarse adecuadamente
en un mismo archivo.

### Paso 2. Preparar la información general

Independientemente del destinatario, procura
documentar los siguientes aspectos:

- Propósito del software y problemática que aborda.
- Principales funcionalidades disponibles.
- Estado actual del desarrollo.
- Limitaciones conocidas.
- Ubicación de los materiales y documentación
  complementaria.

Distingue las funcionalidades implementadas de
aquellas que quedaron pendientes de desarrollo.

### Paso 3. Preparar las instrucciones correspondientes

Selecciona las orientaciones que resulten pertinentes
según las actividades que deberán realizar los
destinatarios de la documentación.

#### Documentación para utilizar el software

Prepara instrucciones que permitan utilizar el
software sin depender de la asistencia del equipo
original.

Considera, según corresponda:

1. Indicar los dispositivos, sistemas operativos
   u otros requisitos necesarios.
2. Explicar cómo acceder, descargar o instalar
   el software.
3. Describir cómo configurar o iniciar su utilización.
4. Explicar las principales actividades que pueden
   realizarse mediante el software.
5. Indicar las restricciones y problemas conocidos.

Puedes incorporar ejemplos de utilización cuando
faciliten la comprensión de las instrucciones.

Si el software depende de servicios que dejarán de
estar disponibles, indica esta condición y las
limitaciones que genera.

#### Documentación para retomar el desarrollo

Prepara instrucciones que permitan a otra persona
comprender el proyecto y trabajar con su código fuente.

Considera, según corresponda:

1. Identificar las tecnologías utilizadas y sus
   versiones.
2. Describir la estructura general del código.
3. Indicar cómo obtener e instalar las dependencias.
4. Explicar cómo configurar el entorno de ejecución.
5. Identificar los servicios externos necesarios.
6. Proporcionar las instrucciones o comandos para
   ejecutar el software.
7. Explicar cómo ejecutar las pruebas existentes.
8. Registrar las funcionalidades pendientes y los
   problemas técnicos conocidos.

Si el software requiere variables de entorno,
documenta sus nombres, finalidad y formato esperado,
sin incluir credenciales reales.

Puedes utilizar un archivo `.env.example` u otro
mecanismo equivalente para proporcionar ejemplos
de configuración.

Si otras personas deberán administrar o desplegar
el software, complementa la documentación con las
instrucciones necesarias para realizar estas
actividades.

### Paso 4. Organizar la documentación

Selecciona un formato y una ubicación que faciliten
la consulta y actualización de la información.

Para proyectos que utilizan repositorios de código,
puedes incorporar un archivo `README.md` como punto
de entrada a la documentación.

Utiliza la
[plantilla de documentación](../recursos/plantillas/documentacion-readme.md)
como referencia y adapta sus apartados a las
características del software.

Si existen instrucciones extensas o dirigidas a
distintos destinatarios, puedes organizarlas en
archivos complementarios y enlazarlos desde el README.

Evita mantener instrucciones duplicadas en distintos
documentos, puesto que podrían quedar desactualizadas
o presentar inconsistencias.

### Paso 5. Comprobar las instrucciones

Revisa que las instrucciones correspondan al estado
actual del software y a los materiales disponibles.

Cuando sea posible, solicita a una persona que no
haya preparado la documentación que intente realizar
las actividades siguiendo únicamente las instrucciones.

Por ejemplo:

- Instalar o acceder al software.
- Utilizar una funcionalidad.
- Configurar un entorno de desarrollo.
- Ejecutar el código fuente.

Si no es posible contar con otra persona, intenta
reproducir las instrucciones desde un entorno limpio
o desde las condiciones iniciales descritas.

Registra y corrige las dificultades identificadas.

Si alguna actividad no puede comprobarse, deja
constancia de dicha limitación en la documentación.

## Comprobación

- [ ] Se identificaron los destinatarios y sus
      necesidades de documentación.
- [ ] Se revisó y actualizó la documentación existente.
- [ ] Se documentaron las características y limitaciones
      actuales del software.
- [ ] Se prepararon las instrucciones pertinentes para
      su utilización, desarrollo o administración.
- [ ] Se comprobó que la documentación no contenga
      credenciales reales ni información que no
      deba compartirse.
- [ ] Se verificaron las instrucciones o se registraron
      las limitaciones de su comprobación.
- [ ] Se organizó la documentación en una ubicación
      accesible para sus destinatarios.

## Recursos de apoyo

- [Plantilla de documentación](../recursos/plantillas/documentacion-readme.md).

## Módulos relacionados

- [M2 — Recursos tecnológicos](M2-recursos-tecnologicos.md).
- [M5 — Publicación](M5-publicacion.md).
- [M6 — Seguridad y accesos](M6-seguridad-accesos.md).

## Recursos complementarios

- [Software Deposit Guidance](https://softwaresaved.github.io/software-deposit-guidance/SoftwareDepositGuidance.html):
  orientaciones para preparar y describir materiales
  de software destinados a su conservación y reutilización.