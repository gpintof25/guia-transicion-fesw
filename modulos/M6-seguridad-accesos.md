# M6 — Seguridad de la información y gestión de accesos

[Volver al inicio](../README.md)

## Propósito y aplicabilidad

Este módulo busca orientar la revisión de información
sensible y la gestión de los accesos asociados al
software durante su transición.

Utilízalo cuando necesites compartir materiales,
modificar las responsabilidades de administración
de los recursos tecnológicos o retirar accesos que
ya no resulten necesarios.

## Información necesaria

- Materiales que se pretende compartir.
- Recursos tecnológicos asociados al proyecto.
- Cuentas, permisos y credenciales utilizados.
- Personas que asumirán responsabilidades posteriores.

Si dispones de un inventario de recursos tecnológicos,
puedes utilizarlo para identificar los servicios
cuyos accesos deben revisarse.

## Procedimiento

Realiza las actividades de revisión de información
sensible o gestión de accesos según las necesidades
del proyecto. No es necesario ejecutar ambos
procedimientos en todos los casos.

### A. Revisión de información sensible

#### Paso A.1. Identificar información que no debe compartirse

Antes de compartir materiales del proyecto, identifica
aquellos elementos que requieren restricciones de
acceso o que no deben quedar disponibles para terceros.

Considera, según corresponda:

- Contraseñas y credenciales de bases de datos.
- Claves de API y tokens de acceso.
- Claves privadas y certificados.
- Datos personales de usuarios.
- Información confidencial de la contraparte.
- Archivos sujetos a acuerdos de confidencialidad.

La información sensible puede encontrarse tanto
en el código fuente como en otros materiales
generados durante el proyecto.

#### Paso A.2. Revisar los materiales

Inspecciona los archivos que se pretende compartir,
prestando especial atención a:

| Elemento | Qué revisar |
| --- | --- |
| Archivos de configuración | Credenciales, tokens y cadenas de conexión. |
| Código fuente | Contraseñas, claves de API, tokens u otras credenciales incorporadas directamente en el código. |
| Archivos de entorno | Variables que contienen valores sensibles. |
| Documentación | Credenciales, información privada y ejemplos con datos reales. |
| Registros de ejecución (logs) | Datos personales, credenciales o información sensible registrada durante la ejecución del software. |
| Respaldos y archivos de prueba | Copias de bases de datos y conjuntos de datos reales. |
| Historial del repositorio | Información sensible presente en versiones anteriores. |

Puedes complementar la revisión manual mediante
herramientas de detección de secretos, como Gitleaks,
o mecanismos equivalentes disponibles en la
plataforma utilizada.

Estas herramientas facilitan la detección de posibles
credenciales expuestas, pero no sustituyen la revisión
de los materiales ni garantizan la ausencia de
información sensible.

#### Paso A.3. Retirar o sustituir la información sensible

Cuando identifiques información que no deba
compartirse, determina cómo retirarla sin afectar
innecesariamente la utilización del software.

Por ejemplo:

- Sustituye credenciales incorporadas en el código
  por variables de entorno.
- Excluye archivos que contengan configuraciones
  privadas.
- Utiliza datos ficticios en ejemplos y archivos
  de prueba.
- Retira documentos cuya distribución no esté
  autorizada.

En proyectos que utilizan variables de entorno,
puedes proporcionar un archivo `.env.example`
con los nombres de las variables y valores
ilustrativos.

Por ejemplo:

```env
DATABASE_URL=
API_KEY=
APP_ENV=development
```

Documenta cómo obtener y configurar los valores
necesarios, sin incluir credenciales reales.

Si utilizas Git, incorpora los archivos privados
al archivo `.gitignore`, cuando corresponda.

Ten presente que `.gitignore` no elimina archivos
que ya se encuentran registrados en el repositorio
ni información presente en su historial.

#### Paso A.4. Gestionar posibles exposiciones

Si identificas credenciales que estuvieron
disponibles para personas no autorizadas, no basta
con eliminarlas de los archivos.

En estos casos:

1. Identifica el servicio y la credencial afectados.
2. Revoca o sustituye la credencial mediante los
   mecanismos del proveedor.
3. Actualiza las configuraciones que dependan de ella.
4. Revisa si existen indicios de utilización no
   autorizada.
5. Comprueba que la credencial anterior haya
   dejado de ser válida.

Si la información sensible permanece en el historial
del repositorio, evalúa su eliminación o la preparación
de una copia limpia de los materiales que se pretende
compartir.

La eliminación de información del historial no
garantiza que desaparezca de todas las copias
existentes del repositorio.

Si la exposición involucra datos personales o
información confidencial, informa a los responsables
correspondientes y revisa las orientaciones del
módulo M8.

#### Paso A.5. Comprobar los materiales preparados

Revisa nuevamente los materiales en su versión
definitiva antes de compartirlos.

Comprueba que las modificaciones realizadas no
impidan utilizar el software siguiendo las
instrucciones proporcionadas.

No compartas materiales mientras existan dudas
sin resolver respecto de la información que contienen.

### B. Gestión de accesos

#### Paso B.1. Identificar los accesos existentes

Identifica las cuentas, permisos y credenciales
que permiten administrar o utilizar los recursos
tecnológicos del proyecto.

Considera, entre otros:

- Accesos a repositorios de código.
- Cuentas de proveedores de infraestructura.
- Paneles de administración.
- Accesos a bases de datos y almacenamiento.
- Cuentas de servicios externos.
- Credenciales utilizadas por el propio software.
- Accesos de aplicaciones y procesos automatizados.

Identifica quién dispone de cada acceso y qué
permisos tiene asociados.

Puedes utilizar el
[registro de accesos](../recursos/plantillas/registro-accesos.md)
para organizar esta información.

No registres contraseñas, tokens ni valores de
credenciales en este documento.

#### Paso B.2. Determinar qué accesos serán necesarios

Revisa los accesos identificados considerando
las actividades y responsabilidades posteriores
a Feria de Software.

Para cada acceso, determina la acción correspondiente:

| Acción | Cuándo considerarla |
| --- | --- |
| Mantener | El acceso continúa siendo necesario y sus permisos son adecuados. |
| Modificar | Se requiere cambiar los permisos o las condiciones de acceso. |
| Habilitar | Una persona o servicio necesita un acceso que actualmente no posee. |
| Revocar | El acceso ya no resulta necesario. |
| Por definir | Se requiere información adicional para determinar la acción. |

Procura que cada persona o servicio disponga
únicamente de los permisos necesarios para
realizar sus actividades.

Registra en la columna «Acción prevista» del
registro la acción correspondiente.

Si seleccionas la opción «Por definir», registra
en la columna «Observaciones» las condiciones
pendientes, quién revisará la situación y cuándo
se espera resolverla.

#### Paso B.3. Realizar las acciones correspondientes

Consulta las orientaciones que correspondan
a los accesos identificados.

**Mantener o modificar accesos**

- Comprueba que los responsables puedan acceder
  a los recursos necesarios.
- Revisa y reduce los permisos que excedan sus
  responsabilidades.
- Habilita mecanismos de autenticación multifactor
  cuando estén disponibles y resulten pertinentes.

**Habilitar accesos**

- Identifica los permisos que necesita el nuevo
  responsable.
- Utiliza los mecanismos de invitación, creación
  de cuentas o asignación de roles del proveedor.
- Evita compartir contraseñas de cuentas personales.
- Comprueba que el nuevo responsable pueda realizar
  las actividades correspondientes.

**Revocar accesos**

- Identifica los accesos que dejarán de ser necesarios.
- Comprueba que su revocación no afecte a servicios,
  procesos automatizados o responsables que deban
  continuar utilizando el recurso.
- Retira los permisos o revoca las credenciales
  mediante los mecanismos del proveedor.
- Sustituye las credenciales compartidas cuando
  sea necesario para impedir accesos posteriores
  no autorizados.

Si se pretende transferir un recurso, comprueba
que el nuevo responsable pueda administrarlo
antes de retirar los accesos anteriores.

Si se pretende desactivar un recurso, realiza
primero las actividades de respaldo o conservación
que correspondan.

#### Paso B.4. Actualizar el registro de accesos

Registra las acciones realizadas y comprueba
que los accesos restantes correspondan a las
responsabilidades previstas.

Conserva el registro en una ubicación de acceso
restringido y actualízalo cuando cambien las
condiciones de administración del software.

## Comprobación

### Revisión de información sensible

- [ ] Se identificó la información que no debe
      compartirse.
- [ ] Se revisaron los materiales y, cuando
      correspondía, el historial del repositorio.
- [ ] Se retiró o sustituyó la información sensible.
- [ ] Se gestionaron las credenciales que pudieron
      haber quedado expuestas.
- [ ] Se comprobó la versión definitiva de los
      materiales antes de compartirlos.

### Gestión de accesos

- [ ] Se identificaron los accesos existentes.
- [ ] Se revisaron los permisos asociados.
- [ ] Se determinó qué accesos deben mantenerse,
      modificarse, habilitarse o revocarse.
- [ ] Se realizaron las acciones correspondientes.
- [ ] Se comprobó que los responsables mantengan
      los accesos necesarios.
- [ ] Se actualizó el registro de accesos.

## Recursos de apoyo

- [Registro de accesos](../recursos/plantillas/registro-accesos.md).

## Módulos relacionados

- [M2 — Recursos tecnológicos](M2-recursos-tecnologicos.md).
- [M4 — Documentación](M4-documentacion.md).
- [M5 — Publicación](M5-publicacion.md).
- [M8 — Gestión de datos](M8-gestion-datos.md).

## Recursos complementarios

- [OWASP — Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html):
  orientaciones sobre la gestión de secretos.
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html):
  orientaciones sobre permisos y autorización.
- [Gitleaks](https://github.com/gitleaks/gitleaks):
  herramienta de detección de secretos en archivos
  y repositorios.