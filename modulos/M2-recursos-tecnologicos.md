# M2 — Gestión de recursos tecnológicos

[Volver al inicio](../README.md)

## Propósito y aplicabilidad

Este módulo busca ayudar al equipo a identificar los
recursos tecnológicos utilizados por el software y
determinar qué hacer con ellos según el destino previsto
para el proyecto.

Utilízalo cuando necesites mantener, modificar,
transferir o desactivar servicios, herramientas o
infraestructura asociados al software.

## Información necesaria

- Destino previsto para el software.
- Servicios y herramientas utilizados por el proyecto.
- Cuentas desde las cuales se administran los recursos.
- Información sobre el despliegue y las dependencias
  del software.

## Procedimiento

### Paso 1. Identificar los recursos existentes

Identifica los recursos tecnológicos utilizados durante
el desarrollo y la operación del software, incluyendo
aquellos que actualmente no se utilizan, pero que
continúan asociados al proyecto.

Considera, según corresponda:

- Repositorios de código fuente.
- Servidores y plataformas de despliegue.
- Bases de datos.
- Servicios de almacenamiento.
- Dominios y servicios DNS.
- Servicios externos y APIs.
- Herramientas de integración y despliegue continuo.
- Servicios de monitoreo.
- Cuentas, suscripciones y otros recursos asociados.

Para identificarlos, puedes revisar los archivos de
configuración del software, los paneles de administración
de los proveedores, las suscripciones vigentes y la
documentación existente.

Consulta también con los integrantes del equipo que
hayan configurado o administrado estos recursos.

Registra la información obtenida en el
[inventario de recursos tecnológicos](../recursos/plantillas/inventario-recursos.md).

No almacenes contraseñas, tokens ni otras credenciales
en el inventario.

### Paso 2. Determinar qué hacer con cada recurso

Revisa los recursos identificados y determina cuáles
serán necesarios después de finalizar Feria de Software.

Para cada recurso, considera:

- ¿Es necesario para utilizar o desarrollar el software?
- ¿Existen otros recursos que dependen de él?
- ¿Contiene información que debe conservarse?
- ¿Quién podrá administrarlo posteriormente?
- ¿Su utilización genera costos o depende de beneficios
  temporales?

A partir de estas condiciones, selecciona la acción
correspondiente:

| Acción | Cuándo considerarla |
| --- | --- |
| Mantener | El recurso sigue siendo necesario y sus condiciones actuales son adecuadas. |
| Adecuar | El recurso sigue siendo necesario, pero requiere cambios de configuración, capacidad o proveedor. |
| Transferir | Otra persona u organización deberá asumir su administración. |
| Desactivar | El recurso ya no será necesario para el destino previsto. |
| Por definir | Se requiere información adicional antes de tomar una decisión. |

Registra en la columna «Acción prevista» del inventario
la acción que corresponda a cada recurso. Utiliza la
columna «Observaciones» para indicar las condiciones,
restricciones o actividades pendientes.

Si todavía no es posible determinar qué hacer con un
recurso, selecciona la opción «Por definir», identifica
quién revisará la situación y establece un plazo para
resolverla.

### Paso 3. Realizar las acciones correspondientes

Consulta las siguientes orientaciones según la acción
prevista para cada recurso en el inventario. No es
necesario realizar todas las actividades descritas.

#### Mantener o adecuar recursos

1. Identifica las condiciones necesarias para que el
   recurso continúe cumpliendo su función.
2. Revisa si su configuración, capacidad y modalidad
   de contratación son adecuadas para el uso previsto.
3. Comprueba que existan personas con los permisos
   necesarios para administrarlo.
4. Revisa sus costos y la vigencia de los beneficios
   asociados, utilizando el módulo M3.
5. Si se requieren modificaciones, identifica las
   dependencias afectadas y respalda la información
   necesaria antes de realizarlas.
6. Comprueba que el software funcione correctamente
   después de los cambios.

Si el software continuará prestando servicios a
usuarios, establece las condiciones de disponibilidad
esperadas e identifica mecanismos básicos para
comprobar su funcionamiento y detectar errores.

No es necesario mantener recursos permanentemente
activos cuando el uso previsto del software no lo
requiera.

#### Transferir recursos

1. Identifica a la persona u organización que asumirá
   la administración del recurso.
2. Consulta los mecanismos de transferencia disponibles
   en el proveedor.
3. Determina si es posible transferir el recurso
   existente o si será necesario migrarlo a otra cuenta.
4. Acuerda las condiciones de entrega, incluyendo los
   costos y responsabilidades asociados.
5. Prepara la información necesaria para su
   administración y gestiona los accesos correspondientes.
6. Comprueba que el nuevo responsable pueda acceder
   y administrar el recurso antes de retirar los
   accesos anteriores.

Si el recurso contiene datos, revisa previamente las
orientaciones del módulo M8.

#### Desactivar recursos

1. Identifica las dependencias y servicios que podrían
   verse afectados por la desactivación.
2. Comprueba si existen datos, configuraciones o
   materiales que deban conservarse.
3. Realiza los respaldos necesarios y verifica que
   puedan recuperarse antes de eliminar recursos.
4. Informa a las personas que podrían verse afectadas,
   cuando corresponda.
5. Desactiva o elimina el recurso mediante los
   mecanismos proporcionados por el proveedor.
6. Revisa las suscripciones, renovaciones automáticas
   y otros cobros asociados.
7. Comprueba que no permanezcan recursos dependientes
   o servicios activos innecesariamente.

Ten presente que detener un servicio no implica
necesariamente cancelar sus costos. Algunos proveedores
pueden continuar cobrando por almacenamiento, direcciones
reservadas u otros recursos asociados.

### Paso 4. Actualizar el inventario

Una vez realizadas las actividades, actualiza el estado
de los recursos y registra las acciones ejecutadas.

Conserva el inventario como referencia para futuras
actividades de administración, transferencia o cierre
del software.

## Comprobación

- [ ] Se identificaron los recursos tecnológicos
      asociados al proyecto.
- [ ] Se identificaron las cuentas y responsables
      correspondientes.
- [ ] Se determinó qué hacer con cada recurso o se
      registraron las decisiones pendientes.
- [ ] Se revisaron las dependencias antes de modificar,
      transferir o desactivar recursos.
- [ ] Se comprobó el estado resultante de los recursos.
- [ ] Se revisaron los costos asociados cuando
      correspondía.
- [ ] Se actualizó el inventario.

## Recursos de apoyo

- [Inventario de recursos tecnológicos](../recursos/plantillas/inventario-recursos.md).

## Módulos relacionados

- [M1 — Planificación](M1-planificacion.md).
- [M3 — Costos y financiamiento](M3-costos-financiamiento.md).
- [M4 — Documentación](M4-documentacion.md).
- [M6 — Seguridad y accesos](M6-seguridad-accesos.md).
- [M8 — Gestión de datos](M8-gestion-datos.md).