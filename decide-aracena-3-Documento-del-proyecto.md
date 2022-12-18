<html>
<body>

# Decide-part-aracena 3

* Grupo 3
* Curso escolar: 2021/2022
* Asignatura: Evolución y gestión de la configuración.

## Miembros del equipo:

| Miembro | Implicación |
| ------------- | ------------- |
| [Ramiro Fernández, Marina](https://github.com/marinaramirofde) | xxx |
| [Suárez David, Rubén](https://github.com/rubsuadav) | 10 |
| [Cerrato Sánchez, Luis ](https://github.com/xxxx) | xxx |
| [xxxxx, xxxx](https://github.com/xxxx) | xxx |
| [xxxxx, xxxx](https://github.com/xxxx) | xxx |

## Enlaces de interés:
* Repositorio de código: https://github.com/decide-part-aracena/decide-part-aracena
* Sistema desplegado: http://decide.ddns.net/
* Vídeo de las funcionalidades: --------------------------------------

## Indicadores del proyecto:
Miembro del equipo | Horas | Commits | LoC | Test |        Issues        |     Incremento
-- | -- | -- | -- | -- | -- | --
Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve
Cerrato Sánchez, Luis | 25 | 17 | 147 | 4 | 3 | Frontend de votación con varias preguntas
Suárez David, Rubén | 33 | 22 | 293 | 10 | 6 | Frontend de administración de censos
Ramiro Fernández, Marina| 52 | 43 | 485 | 6 + 1 | 11 (#8, #70, #75, #82, #124, #127, #133, #139, #140, #146, #150)  | Importación de censo a partir de Excel
TOTAL | tHH | tXX | tYY | tZZ | tII | Descripción breve

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
  * Horas: número de horas empleadas en el proyecto.
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos.
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
  * Test: solo contar los test realizados por el equipo nuevos.
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto.

### Resumen por cada integrante del equipo:

* Marina Ramiro Fernández:

* Rubén Suárez David: A pesar de que ha realizado una tarea bastante absequible ha realizado la documentación de gestión de ramas y además se ha puesto a ayudar a los demás miembros del equipo decide part aracena 1,2 y 3 echando horas en reuniones individuales de cada uno o por subgrupo.

* Luis Cerrato Sánchez: Ha implemenetado el frontend de cabina de votación con varias preguntas, con los tests correspondientes, así como la documentación referente a la gestión de equipos. Ha asistido a varias reuniones de trabajo, así como la reuniones de release.
* Juanjo ?
* Ernesto ?

## Integración con otros equipos
## Resumen ejecutivo (800 palabras aproximadamente) - Marina
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

## Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

El Proyecto Decide Part Aracena ha seguido de manera exhaustiva el proceso de integración continua de tal manera que durante este proceso de integración continua se han utilizado herramientas propias para la monitorización y controlación de dichas tareas de integración. Las herramientas utilizadas en la asignatura de evaluación y gestión de la configuración aplicadas a nuestro proyecto son:

GitHub: Mediante esta herramienta hemos creado las issues del proyecto enlazándolas en el Project del repositorio, con estas herramientas además hemos creado el repositorio donde se encuentra nuestro proyecto realizado y actualizándolo a medida que avanzábamos en el desarrollo del proyecto. Además, en el github dentro de las issues se incluían etiquetas personalizadas referentes a la integración continua. Por ejemplo:
 
-	bug: etiqueta personalizada que indica que la issue posee un bug que se debe de solucionar, dicha etiqueta es útil puesto que en algunas tareas más complejas (de integración, sobre todo), existe un riesgo muy alto de que ocurra algún bug durante la ejecución de dicha tarea o si es una integrada algúnn bug a la hora de fusionarla las tareas correspondientes a la misma integración.

-	CI/CD: etiqueta creada por github que indica que dicha tarea sigue el ciclo de vida de la integración continua.

-	docmuentation: etiqueta de github que indica que la tarea a realizar es de documentación, esta etiqueta suele asociarse a las tareas de documentación (gestión de ramas, gestión de incidencias, plantilla de commits, etc)

-	duplicate: etiqueta de github que indica que la issue está duplicada o que en esa issue hay código duplicado que se debe de refactorizar.

-	enhancement: etiqueta de github que indica que la tarea se ha creado nueva en función de las que había antes definidas previamente en las issues y en el Project board.

-	epic: etiqueta de github que indica que la issue que se debe de realizar debe de ser épica y que requiere de especial atención para su realización.

-	good first issue: etiqueta de github que indica que la issue es muy buena.

-	help wanted: etiqueta de github que indica que la issue que se debe de desarrollar necesita ayuda y que debe de ser realizada con precaución; se suelen asignar varios integrantes del grupo para la realización de dichas issues que contengan esa etiqueta de ayuda.

-	invalid: etiqueta de github que indica que la issue creada es inválida y no se llevará a cabo durante el proyecto. En nuestro proyecto, esta etiqueta no se aplica debido que no tenemos tareas inválidas porque todas están terminadas o etiquetadas como bugs en las diferentes issues.

-	wonfix: etiqueta de github que indica que la tarea contiene un bug que impide la realización completa de la issue asociada a la tarea que contiene dicha etiqueta wonfix.

-	módulos: etiqueta personalizada que indica el módulo de la funcionalidad que se está realizando en el caso que sea una tarea de funcionalidad. En nuestro proyecto distinguimos las siguientes etiquetas customizadas:

    o	[Autenticación](https://github.com/decide-part-aracena/decide-part-aracena/labels/Autenticación) <br>
    o	[Censo](https://github.com/decide-part-aracena/decide-part-aracena/labels/Censo) <br>
    o	[question](https://github.com/decide-part-aracena/decide-part-aracena/labels/question) <br>
    o	[Visualización](https://github.com/decide-part-aracena/decide-part-aracena/labels/Visualización) <br>
    o	[Voting](https://github.com/decide-part-aracena/decide-part-aracena/labels/Voting)

Codacy: Mediante esta herramienta, los miembros del equipo de decide part aracena hemos controlado la calidad del software que hemos implementado y testeado de manera exhaustiva realizando testing de 2 tipos; unitarios y de vistas. 
Para los primeros se han utilizado 2 técnicas de testeo vistas durante la asignatura de evaluación y gestión de la configuración, las cuales son:
-	Cobertura CRUD: Se ha hecho testing unitario por cada subtarea crud que contiene dicha funcionalidad; dichas subtareas son: <br>
                       - Actualizado de la feature <br>
                       - Borrado de la feature <br>
                       - Listado de la feature <br>
                       - Visualización de la feature <br>
                       - Creado de la feature

-	Wire Pair: Técnica que consiste en probar todas las combinaciones posibles que tiene dicha feature; en nuestro caso, se han probado para los crear positivos, negativos, actualizados positivos y negativos y peticiones gets positivas y negativas siendo las negativas que contienen en la etapa de assert errores HTTP 404 NOT FOUND o 403 movido permanentemente.

Para el segundo tipo de testing se ha utilizado una herramienta de automatización de las pruebas denominada selenium IDE que consiste en una simulación de un usuario probando la aplicación desde el frontend al backend de manera automática sin escribir apenas código, solo configurando el driver de selenium para que pille el host de la aplicación al automatizar dichas pruebas de vista.

Esta herramienta tenía la función de darnos una medición de las métricas de calidad de software y de las buenas prácticas; por ejemplo, la calidad del código ofreciéndonos un nivel C del proyecto; la cobertura de dicho proyecto ofreciéndonos un 87% largo indicándonos con esto que tenemos muchas pruebas que cubren buena parte de la funcionalidad realizada a lo largo del cuatrimestre.

Github Actions: Mediante esta herramienta hemos asegurado el correcto funcionamiento del código elaborando para ello 2 workflows (flujos de trabajo).
<p>El primer workflow llamado django.yml consistía en que cada vez que se hacía una pull request a la rama develop, una pull request a la rama máster o se hacía un push a nuestras ramas de trabajo locales creadas con nuestros uvus para la realización de nuestras features asignadas como issues en el project board etiquetadas con las etiquetas mencionadas anteriormente en la sesión de github, se ejecutaba un análisis del código verificando el correcto funcionamiento de los tests implementados, la instalación de los requerimientos establecidos en el documento de requirements.txt ubicado en la raíz del repositorio, la cobertura del codacy ofrecida una vez ejecutados todos los tests del proyecto, , creando la base de datos de postgres vacía usando la imagen de postgres cuya versión es la 10.8 agregando los puertos y las variables de acceso a dicha base de datos; las cuáles son: <br>
                                      - POSTGRES_USER <br>
                                      -	POSTGRES_PASSWORD <br>
                                      -	POSTGRES_DB <br>
cuyos valores son decide, decide, decide en ambos casos. Finalmente se aplican las migraciones a la base de datos de postgres creada anteriormente con las credenciales mencionadas en el párrafo anterior.</p>
<p>El segundo workflow llamado vpsdeploy.yml estaba creado en la rama develop y en la rama máster y consistía en que cuando se hiciera un push a una de esas 2 ramas indicadas anteriormente se desplegaba a docker una versión actualizada de la imagen de decide de manera automática para evitar tener que crearla x veces cada vez que implementábamos una nueva funcionalidad. A continuación, procederemos a detallar un poco el funcionamiento de este workflow:
 Dicho workflow se dispara cuando se ejecuta un trabajo (job); dicho job se llama Continuous Deployment VPS y contiene estos pasos que debe de realizar (steps): <br>
           -	les asigna un nombre a los pasos (SSH) <br>
           -	crea un host cuyo valor se ubica en la variable de entorno llamada secrets.VPS_SSH_HOST <br>
           -	crea un nombre de usuario cuyo valor se ubica en la variable de entorno llamada secrets.VPS_SSH_USER <br>
           -	crea una clave cuyo valor se ubica en la variable de entorno llamada secrets.VPS_SSH_KEY <br>
           -	crea un puerto cuyo valor se ubica en la variable de entorno llamada secrets.VPS_SSH_PORT <br>
           -	finalmente ejecuta un script cuyos pasos del script son: <br>
                    -	borra el directorio de trabajo si no está creado llamado decide-part-aracena/ <br>
                    -	se clona el repo del proyecto ubicado en el github cuya URL de clonación es https://github.com/decide-part-aracena/decide-part-aracena.git <br>
                    -	cambia al directorio que inicialmente borramos en el paso 1. <br>
                    -	cambia a la rama develop del proyecto clonado recientemente en el paso 2.
	            -   guarda las configuraciones de los 3 archivos de Docker en el directorio creado anteriormente; dichas configuraciones son: <br>
                         -	docker_settings.py <br>
                         -	secrets_settings.py <br>
                         -	.env .env <br>

                    -	Apaga el contenedor de Docker si está inicializado <br>
                    -	Activar el contenedor de Docker construyendo previamente la imagen Docker del decide creada a partir de la clonación del repositorio de Github descrito en el paso 2. <br>
                    -	Imprime por consola los logs de la aplicación pudiéndose ver las peticiones HTTP de tipo GET y POST que se hacen a la aplicación.</p>

## Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

## Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## Conclusiones y trabajo futuro - Marina
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega

</body>
</html>


