# M8 — Gestión de datos

[Volver al inicio](../README.md)

## Propósito y aplicabilidad

Este módulo busca orientar al equipo en la gestión
de los datos asociados al software y al desarrollo
del proyecto, considerando su conservación,
transferencia o eliminación.

Utilízalo cuando necesites determinar qué hacer con
la información almacenada por el software o con los
conjuntos de datos utilizados o generados durante
el proyecto.

## Información necesaria

- Datos almacenados y conjuntos de datos existentes.
- Recursos y ubicaciones donde se almacenan.
- Finalidad para la cual fueron recopilados o generados.
- Personas u organizaciones vinculadas a los datos.
- Acuerdos y restricciones de utilización existentes.

Si dispones de un inventario de recursos tecnológicos,
puedes utilizarlo para identificar las ubicaciones
donde se almacenan los datos.

## Procedimiento

### Paso 1. Identificar los datos existentes

Identifica los datos asociados al proyecto, incluyendo
aquellos que no se utilizan actualmente, pero que
continúan almacenados.

Considera, según corresponda:

| Tipo de datos | Ejemplos |
| --- | --- |
| Datos almacenados por el software | Registros de usuarios, formularios, archivos y transacciones. |
| Conjuntos de datos | Datos utilizados para entrenamiento, análisis, experimentación o pruebas. |
| Registros de ejecución | Archivos de registro (logs) e información generada durante el funcionamiento del software. |
| Respaldos | Copias de bases de datos, archivos y conjuntos de datos. |

Revisa las distintas ubicaciones donde podrían
encontrarse estos datos, tales como:

- Bases de datos.
- Servicios de almacenamiento.
- Repositorios de código.
- Equipos personales de los integrantes.
- Carpetas y documentos compartidos.
- Servicios externos utilizados por el software.

Utiliza el
[registro de gestión de datos](../recursos/plantillas/registro-datos.md)
para organizar la información identificada.

No es necesario registrar individualmente cada dato.
Puedes agruparlos según su finalidad, ubicación y
condiciones de tratamiento.

### Paso 2. Revisar las condiciones de tratamiento

Para cada grupo de datos identificado, revisa:

- Su origen y finalidad.
- La presencia de datos personales o sensibles.
- Las autorizaciones bajo las cuales fueron
  recopilados o proporcionados.
- Los acuerdos de confidencialidad existentes.
- Las condiciones de conservación, utilización
  y distribución.
- Las personas u organizaciones responsables
  de su tratamiento.

Ten presente que disponer de acceso a los datos no
implica necesariamente estar autorizado para
conservarlos, transferirlos o publicarlos.

Por ejemplo, un conjunto de datos proporcionado por
una contraparte para entrenar un modelo podría
estar autorizado únicamente para su utilización
durante el proyecto académico.

Si existen dudas respecto de las condiciones de
tratamiento, consulta con los responsables
correspondientes antes de realizar acciones sobre
los datos.

### Paso 3. Determinar qué hacer con los datos

Considerando el destino previsto para el software
y las condiciones identificadas, determina qué
acción corresponde realizar.

| Acción | Cuándo considerarla |
| --- | --- |
| Conservar | Los datos siguen siendo necesarios y existen condiciones que permiten justificar su conservación. |
| Transferir | Otra persona u organización autorizada deberá recibir los datos o asumir su gestión. |
| Eliminar | Los datos ya no son necesarios o corresponde eliminarlos según las condiciones aplicables. |
| Por definir | Se requiere información adicional para determinar la acción. |

Un mismo conjunto de datos puede requerir más de
una acción. Por ejemplo, transferir los datos a
la contraparte y posteriormente eliminar las
copias conservadas por el equipo.

Registra en la columna «Acción prevista» del
registro las acciones correspondientes.

Utiliza la columna «Observaciones» para indicar
las restricciones, condiciones o actividades
pendientes.

Si todavía no es posible determinar qué hacer
con los datos, identifica quién revisará la
situación y establece un plazo para resolverla.

### Paso 4. Realizar las acciones correspondientes

Consulta las siguientes orientaciones según las
acciones previstas para los datos identificados.

#### Conservar datos

1. Determina qué información resulta necesario
   conservar y por cuánto tiempo.
2. Selecciona un formato que permita recuperar
   y utilizar posteriormente los datos.
3. Genera una copia o respaldo, si corresponde.
4. Selecciona una ubicación de almacenamiento
   adecuada a las características de la información.
5. Restringe el acceso a las personas autorizadas.
6. Comprueba que los datos puedan recuperarse
   y utilizarse.
7. Identifica quién será responsable de su
   conservación y revisión posterior.

Si los datos se conservarán para su reutilización,
documenta su origen, estructura, formato,
limitaciones y condiciones de utilización.

Evita conservar información personal o sensible
únicamente porque podría resultar útil en el futuro.

#### Transferir datos

1. Identifica a la persona u organización que
   recibirá los datos.
2. Comprueba que la transferencia se encuentre
   autorizada.
3. Acuerda qué información será entregada y
   bajo qué condiciones.
4. Prepara los datos en un formato que permita
   su utilización por el destinatario.
5. Utiliza un mecanismo de transferencia adecuado
   a la sensibilidad de la información.
6. Comprueba que el destinatario haya recibido
   los datos y pueda acceder a ellos.
7. Determina qué hacer con las copias que
   permanezcan bajo el control del equipo.

Si la transferencia incluye credenciales o
permisos de acceso, consulta el módulo M6.

Si los datos se compartirán públicamente,
comprueba previamente que su distribución se
encuentre autorizada y que no se exponga
información que deba permanecer protegida.

#### Eliminar datos

1. Identifica los datos que corresponde eliminar
   y las ubicaciones donde se encuentran.
2. Comprueba si existen obligaciones de conservación
   o actividades que dependan de ellos.
3. Realiza previamente las actividades de conservación
   o transferencia que correspondan.
4. Elimina los datos mediante los mecanismos
   disponibles en los recursos utilizados.
5. Revisa las copias adicionales, exportaciones
   y respaldos asociados.
6. Comprueba que los datos ya no se encuentren
   disponibles en las ubicaciones gestionadas
   por el equipo.

Ten presente que eliminar registros desde el
software no implica necesariamente eliminarlos
de los respaldos, archivos exportados u otros
servicios de almacenamiento.

Si no es posible eliminar inmediatamente alguna
copia, registra esta condición, restringe su
acceso y revisa los mecanismos y plazos de
eliminación correspondientes.

### Paso 5. Actualizar el registro

Una vez realizadas las actividades, actualiza
el registro de gestión de datos.

Indica las acciones realizadas, las ubicaciones
de los datos conservados y las condiciones
pendientes de resolución.

Evita incorporar al registro los propios datos
personales, credenciales u otra información
que deba permanecer protegida.

## Comprobación

- [ ] Se identificaron los datos y sus ubicaciones.
- [ ] Se revisaron las condiciones de tratamiento.
- [ ] Se determinó qué datos conservar, transferir
      o eliminar.
- [ ] Se realizaron las acciones correspondientes.
- [ ] Se comprobó la recuperación de los datos
      conservados, cuando correspondía.
- [ ] Se comprobó la recepción de los datos
      transferidos, cuando correspondía.
- [ ] Se revisaron las copias y respaldos asociados
      a los datos que debían eliminarse.
- [ ] Se actualizaron los registros y se identificaron
      las condiciones pendientes.

## Recursos de apoyo

- [Registro de gestión de datos](../recursos/plantillas/registro-datos.md).

## Módulos relacionados

- [M1 — Planificación](M1-planificacion.md).
- [M2 — Recursos tecnológicos](M2-recursos-tecnologicos.md).
- [M5 — Publicación](M5-publicacion.md).
- [M6 — Seguridad y accesos](M6-seguridad-accesos.md).
- [M7 — Licenciamiento](M7-licenciamiento.md).

## Recursos complementarios

- Ley N.º 19.628 sobre Protección de la Vida Privada
  y sus modificaciones: normativa chilena asociada
  al tratamiento de datos personales.
- [Software Deposit Guidance](https://softwaresaved.github.io/software-deposit-guidance/SoftwareDepositGuidance.html):
  orientaciones para la selección y conservación
  de materiales asociados al software.