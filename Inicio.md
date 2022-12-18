# ¡ Bienvenid@ a la wiki del grupo decide-part-aracena!

***
## GESTIÓN DE RAMAS
**1. RESUMEN EJECUTIVO**

El proyecto decide-part-aracena consta de una estructuración basada en la anidación de las ramas, en la siguiente sección explicaremos la estructuración de las ramas.
Por último, en la sección 4 explicaremos el procedimiento de subir el contenido de nuestras ramas a develop, y como los miembros del equipo 
se deben traer los cambios de develop.

**2. ESTRUCTURACIÓN DE LAS RAMAS**

Tal como dijimos en la sección 1 de la anidación de las ramas procedemos a explicar el procedimiento de dicha anidación.
En primer lugar tenemos la rama principal llamada main de la que subyace la rama llamada develop y dentro de la develop tenemos una rama por cada integrate del proyecto 
nombrada con el uvus de cada miembro. Por lo tanto, tenemos un total de 17 ramas en el proyecto debido a que somos un grupo de 15 personas.

**3. CONTENIDO DE CADA RAMA**

En esta sección se detalla el contenido que tiene cada rama:

- **Main**: Aquí se incluirá todo el contenido de develop una vez hecha la revisión del código de dicha rama y realizada la release correspondiente.
- **Develop**: Aquí se irá incluyendo el contenido de cada rama de trabajo una vez hecho el trabajo de cada miembro del equipo. La manera de subir el contenido a la rama
develop se explica en la sección 4 de dicho documento.
- **Rama de trabajo por cada miembro del equipo:** El contenido de estas ramas se basa en las features que realiza cada integrante del equipo de proyecto.

**4. PROCEDIMIENTO ACTUALIZADO RAMA DEVELOP Y PROCEDIMIENTO ACTUALIZADO RAMA DE TRABAJO LOCAL CON DEVELOP**

En esta sección se explica el procedimiento de "llenado" de la rama develop habiendo subido previamente el código de la feature a las ramas de trabajo y 
el procemiento contrario; es decir, el procedimiento de "llenado" de las ramas de trabajo de cada miembro del equipo.

**4.1- Procedimiento de llenado de la rama develop estando las de trabajo actualizadas y funcionando a la perfección:**

Para llenar la rama develop con todo el contenido de las ramas de trabajo se usará el procedimiento de las pull request de cada rama de trabajo a develop,
previamente a la realización de dicha pr (pull request) debes de comprobar que lo que hay en tu rama de trabajo funciona perfectammente, una vez echo la revisión
creas dicha pr desde github y una vez que la hayas creado debes de notificar a otro miembro de tu equipo de trabajo para que dicho miembro te la acepte. A parte de
esto, dichas pr tienen que ser revisadas.

**4.2- Procedimiento de llenado de las ramas de trabajo estando la de develop actualizada y funcionando a la perfección:**

Para llenar las ramas de trabajo con todo el contenido de la rama develop se usará el procedimiento del merge, para aplicar dicho procedimiento nos iremos a la terminal ejecutando el comando git merge develop antes de ejecutar dicho comando, el personal del equipo de trabajo decidirá o no que su merge pueda
ser fast forward o no fastforward. Si el usuario elige el fast forward, el comando de la terminal varía a git merge --no-commit develop.

***
## GESTIÓN DE INCIDENCIAS
1. RESUMEN EJECUTIVO

El equipo ha decidido el siguiente método para gestionar las incidencias, ya sea para describir la petición para añadir un incremento o la solucionar un problema.

2. SISTEMA DE GESTIÓN

Utilizamos github como herramienta para gestionar tanto el proyecto como las incidencias que lo componen para así tenerlos vinculados al repositorio. Las incidencias se crean desde el menú Issues donde, a continuación, detallamos los campos a completar.

3. CONTENIDO DE LA INCIDENCIA

Título: descripción clara y concisa sobre la información de la incidencia.

Identificador: número generado de forma ordinal por github. Usado para vincular commits a una incidencia determinada.

Comentario: descripción más detallada de la incidencia.

Asignación: miembros del equipo encargados de gestionar la incidencia.

Etiquetas: El equipo decidió crear etiquetas personalizadas para agrupar las incidencias en función del subsistema al que se le va a hacer un incremento. Por ejemplo:

* Autenticación.
* Censo.
* Visualización.
* Voting.

Además, se añadieron las siguientes:

* Epic: indica que la incidencia se ha dividido en otras para facilitar su desarrollo.
* documentation: gestión de documentos del proyecto.
* CI/CD: incidencias relacionadas con la adaptación del proyecto a la Integración contínua.

Por otro lado, utilizamos algunas de las que github añade por defecto:

* bug: fallo de programación en el software.
* duplicate: ya hay otra incidencia similar.
* enhancement: solicitud de mejora en el software.
* good first issue: idonea para un desarrollador del equipo junior.
* help wanted: petición de ayuda.
* invalid: la incidencia carece de sentido.
* question: pregunta a responder por el equipo de desarrollo.
* wontix: comportamiento defectuoso / no existe solución posible.

Proyecto (y estado): vinculamos la incidencia al proyecto correspondiente y le asignamos un estado.

Estados: - Todo: incidencia por hacer. - In Progress: se ha comenzado a trabajar en ella. - Review: esperando a ser revisada. - Testing: desarrollo de las pruebas. - Done: considerada como hecha.

Milestone: hito para agrupar las diferentes incidencias que deben estar listas para una fecha de entrega determinada.

Desarrollo: rama y pull request asociada a la incidencia.







***
## FORMATO DE COMMITS.
 Los commits se realizarán siguiendo este formato:

       <tipo> #<incidenciaId>: <descripcion>
 --------------------------------------------------
 El tipo debe ser una de las siguientes opciones:

   * feat : Cuando se introduce una funcionalidad

   * feature : Una variante de feat

   * fix : Cuando se realiza un bug fix

   * docs : Cuando se introduce, modifica o elimina algun documento

   * test : Cuando se introduce, refactoriza o modifican tests

   * refactor : Cuando se refactoriza código en producción

 IncidenciaId debe ser la incidencia asociada a la issue realizada

Descripcion debe ser una descripcion breve de lo realizado 

***
## GESTIONADO DE VERSIONES.
 Las versiones de la aplicación se realizarán de la siguiente forma:

              MAYOR.MENOR.PARCHE
 --------------------------------------------------
  * La versión MAYOR será incrementada cuando se realice un cambio que la vuelva incompatible con la API.

  * La versión MENOR será incrementada cuando se añada una  o mas funcionalidades compatible con versiones anteriores.

  * La versión PARCHE se incrementara cuando se reparen errores y siga siendo compatible con versiones anteriores.

 Adicionalmente se podrá hacer uso de etiquetas para prelanzamientos:
 * alpha : En el caso en el que se hayan agregado nuevas características pero no sea considerada una versión estable.
 * beta : Esta etapa sigue a la anterior, y es en la que se eliminan errores activamente.
 * release : Etapa en donde se han quitado todos los errores importantes. En esta etapa no se añadiría ninguna etiqueta.
