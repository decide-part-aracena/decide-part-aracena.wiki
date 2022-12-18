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
Ramiro Fernández, Marina| 42 | 43 | 485 | 6 + 1 | 11 (#8, #70, #75, #82, #124, #127, #133, #139, #140, #146, #150)  | Importación de censo a partir de Excel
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

* Luis Cerrato Sánchez: Ha implemenetado el frontend de votación con varias preguntas, con los tests correspondientes, así como la documentación referente a la gestión de equipos. Ha asistido a varias reuniones de trabajo, así como la reuniones de release.
* Juanjo ?
* Ernesto ?

## Integración con otros equipos
* [Decide-part-aracena-1](https://github.com/decide-part-aracena/decide-part-aracena): la integración ha consistido en desarrollar el frontend de la votación con varias preguntas, dicha creación ha sido creada por un Alejandro Carrasco Núñez, del grupo decide aracena 1, estableciendo una comuncación con dicho compañero para la resolución de dudas acerca del desarrollo de su funcionalidad. Esta implementación ha tenido lugar en el módulo de Voting.
* [Decide-part-aracena-2](https://github.com/decide-part-aracena/decide-part-aracena): la integración ha consistido enla adapatación de la visualización de los resultados de la votación con varias preguntas por parte de Manuel Rodríguez Sánchez, de decide aracena 2. Esta implementación ha tenido lugar en el módulo de visualización.

## Resumen ejecutivo (800 palabras aproximadamente) - Marina
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

## Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

El Proyecto Decide Part Aracena ha seguido de manera exhaustiva el proceso de integración continua de tal manera que durante este proceso de integración continua se han utilizado herramientas propias para la monitorización y controlación de dichas tareas de integración. Las herramientas utilizadas en la asignatura de evaluación y gestión de la configuración aplicadas a nuestro proyecto son:

<p align="justify">## Github: Mediante esta herramienta hemos creado las issues del proyecto enlazándolas en el Project del repositorio, con esta herramientas además hemos creado el repositorio donde se encuentra nuestro proyecto realizado y actualizándolo a medida que avanzábamos en el desarrollo del proyecto.
<br>
## Codacy: Mediante esta herramienta, los miembros del equipo de decide part aracena hemos controlado la calidad del software que hemos implementado, esta herramienta tenía la función de darnos una medición de las métricas de calidad de software y de las buenas prácticas; por ejemplo la calidad del código ofreciéndonos un nivel C del proyecto; la cobertura de dicho proyecto ofreciéndonos un 87% largo indicándonos con esto que tenemos muchas pruebas que cubren buena parte de la funcionalidad realizada a lo largo del cuatrimestre.
<br>
## Github Actions**: Mediante esta herramienta hemos asegurado el correcto funcionamiento del código elaborando para ello 2 workflows (flujos de trabajo); uno de los workflows consistía en que cada vez que se hacía una pull request a la rama develop o máster o un push a nuestras ramas de trabajo se ejecutaba un análisis del código verificando el correcto funcionamiento de los tests implementados entre otras coas; el segundo workflow estaba creado en la rama develop y máster y consistía en que cuando se hiciera un push a una de esas 2 ramas se desplegaba a docker una versión actualizada de la imagen de decide de manera automática para evitar tener que crearla x veces cada vez que implementábamos una nueva funcionalidad.</p>

## Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

## Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## Conclusiones y trabajo futuro - Marina
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega

</body>
</html>


