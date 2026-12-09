# M5 — Preparación y publicación de materiales

[Volver al inicio](../README.md)

## Propósito y aplicabilidad

Este módulo busca orientar la preparación y publicación
de los materiales necesarios para que otras personas
puedan utilizar, estudiar o retomar el software
desarrollado durante el proyecto.

Utilízalo cuando el equipo desee compartir el software
o parte de sus materiales, sin que ello implique
necesariamente asumir su operación o mantenimiento
posterior.

## Información necesaria

- Materiales generados durante el proyecto.
- Estado actual del software.
- Personas a quienes se desea facilitar su utilización
  o reutilización.
- Condiciones y restricciones de publicación.

## Procedimiento

### Paso 1. Determinar qué materiales compartir

Identifica qué se pretende facilitar mediante la
publicación de los materiales.

| Propósito | Materiales que pueden compartirse |
| --- | --- |
| Facilitar la utilización del software | Instaladores, ejecutables, paquetes e instrucciones de uso. |
| Facilitar su reutilización o desarrollo | Código fuente, archivos de configuración, dependencias y documentación técnica. |
| Compartir componentes específicos | Bibliotecas, módulos, modelos, conjuntos de datos u otros artefactos. |
| Conservar los resultados del proyecto | Código fuente, documentación, versiones finales y otros materiales relevantes. |

Selecciona los materiales necesarios para alcanzar
el propósito definido.

No es necesario publicar todos los archivos generados
durante el proyecto. Algunos pueden contener información
privada, depender de servicios externos o estar sujetos
a restricciones de utilización.

### Paso 2. Preparar y organizar los materiales

Reúne los materiales seleccionados y revisa que
correspondan a la versión del software que se desea
compartir.

Considera las siguientes actividades:

1. Identificar la versión que se publicará.
2. Organizar los archivos de manera comprensible.
3. Retirar archivos temporales, duplicados o elementos
   innecesarios para el propósito de la publicación.
4. Identificar las dependencias y recursos externos
   necesarios.
5. Preparar las instrucciones correspondientes,
   utilizando el módulo M4.
6. Indicar las funcionalidades disponibles y las
   limitaciones conocidas.

Si utilizas un repositorio de código, puedes identificar
la versión publicada mediante una etiqueta (tag) o una
versión de distribución (release).

Si algunos recursos tecnológicos dejarán de estar
disponibles, documenta esta condición e indica qué
necesitará otra persona para sustituirlos o configurarlos.

### Paso 3. Revisar las condiciones de publicación

Antes de compartir los materiales, realiza las
siguientes revisiones:

- Comprueba que no contengan credenciales, información
  privada u otros elementos que no deban compartirse,
  utilizando el módulo M6.
- Verifica que el equipo esté autorizado para compartir
  los materiales y define sus condiciones de utilización,
  utilizando el módulo M7.
- Si se pretende compartir conjuntos de datos, revisa
  las condiciones para su publicación mediante el
  módulo M8.

Si existen restricciones que impiden compartir algún
material, evalúa la posibilidad de excluirlo, sustituirlo
o restringir su acceso.

No publiques materiales cuya autorización de publicación
todavía no haya sido resuelta.

### Paso 4. Seleccionar el medio de publicación

Selecciona un medio que permita a los destinatarios
acceder a los materiales según el propósito definido.

| Medio | Utilización habitual |
| --- | --- |
| Repositorio de código | Compartir código fuente, documentación e historial de desarrollo. |
| Plataforma de distribución | Compartir aplicaciones, instaladores o paquetes de software. |
| Repositorio de preservación | Conservar versiones específicas de los materiales y facilitar su consulta posterior. |
| Almacenamiento compartido | Entregar archivos a personas o grupos determinados. |

Al seleccionar el medio, considera:

- Quiénes podrán acceder a los materiales.
- Qué tipos de archivos pueden compartirse.
- Si existen costos o restricciones de almacenamiento.
- Si será necesario mantener una cuenta o servicio.
- Si permite identificar y recuperar la versión publicada.

La publicación no tiene que ser necesariamente pública.
Puedes compartir los materiales con destinatarios
específicos cuando existan restricciones de acceso.

### Paso 5. Publicar y comprobar los materiales

Una vez preparados los materiales y resueltas las
condiciones de publicación:

1. Carga los archivos en el medio seleccionado.
2. Configura los permisos de acceso correspondientes.
3. Incorpora la documentación y las condiciones de uso.
4. Identifica la versión o fecha de publicación.
5. Comprueba que los destinatarios puedan acceder a los
   materiales y obtener los archivos necesarios.

Si la publicación es pública, puedes comprobar su
disponibilidad desde una sesión sin autenticar.

Si el acceso es restringido, verifica los permisos
mediante una cuenta autorizada distinta de la utilizada
para administrar los materiales.

Registra la ubicación de los materiales publicados
y conserva esta información junto con la documentación
del proyecto.

Indica si el equipo realizará actividades posteriores
de soporte, mantenimiento o actualización. No establezcas
compromisos que el equipo no haya acordado asumir.

## Comprobación

- [ ] Se definió el propósito de la publicación.
- [ ] Se seleccionaron y organizaron los materiales.
- [ ] Se identificó la versión que se desea compartir.
- [ ] Se prepararon las instrucciones necesarias.
- [ ] Se revisó la presencia de información sensible.
- [ ] Se verificaron las autorizaciones y condiciones
      de utilización.
- [ ] Se configuraron los permisos de acceso.
- [ ] Se comprobó la disponibilidad de los materiales.
- [ ] Se registró la ubicación de los materiales
      publicados.

## Módulos relacionados

- [M2 — Recursos tecnológicos](M2-recursos-tecnologicos.md).
- [M4 — Documentación](M4-documentacion.md).
- [M6 — Seguridad y accesos](M6-seguridad-accesos.md).
- [M7 — Licenciamiento](M7-licenciamiento.md).
- [M8 — Gestión de datos](M8-gestion-datos.md).

## Recursos complementarios

- [Software Deposit Guidance](https://softwaresaved.github.io/software-deposit-guidance/SoftwareDepositGuidance.html):
  orientaciones para la selección, preparación y
  conservación de materiales de software.