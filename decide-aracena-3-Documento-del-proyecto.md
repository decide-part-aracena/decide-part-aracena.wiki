<html>
<body>

# Decide-part-aracena 3

* Grupo 3
* Curso escolar: 2021/2022
* Asignatura: Evolución y gestión de la configuración.

## Miembros del equipo:

| Miembro | Implicación |
| ------------- | ------------- |
| [Ramiro Fernández, Marina](https://github.com/marinaramirofde) | 9 |
| [Suárez David, Rubén](https://github.com/rubsuadav) | 9.5 |
| [Cerrato Sánchez, Luis ](https://github.com/xxxx) | 8|
| [Álvarez Campanón, Juan José](https://github.com/juaalvcam) | 8.5|
| [Gutiérrez Contreras, Ernesto](https://github.com/erngutcon) | 8 |

## Enlaces de interés:
* Repositorio de código: https://github.com/decide-part-aracena/decide-part-aracena
* Sistema desplegado: http://decide.ddns.net/
* Vídeo de las funcionalidades: https://hdvirtual.us.es/discovirt/index.php/s/jawGK3P2HiMmQ2f

## Indicadores del proyecto:
Miembro del equipo | Horas | Commits | LoC | Test |        Issues        |     Incremento
-- | -- | -- | -- | -- | -- | --
Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve
Cerrato Sánchez, Luis | 45 | 17 | 147 | 4 | 3 | Frontend de votación con varias preguntas
Suárez David, Rubén | 60 | 22 | 293 | 10 | 6 | Frontend de administración de censos
Gutiérrez Contreras, Ernesto| 40 | 34 | 266| 9| 4 | Exportación de censos
Álvarez Campanón, Juan José| 52 | 15| 381| 8| 3 | Ordenación y paginación de censos.
Ramiro Fernández, Marina| 68 | 43 | 485 | 6 + 1 | 11 (#8, #70, #75, #82, #124, #127, #133, #139, #140, #146, #150)  | Importación de censo a partir de Excel
TOTAL | 165 | 121| 1572| 35| 25| -

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
  * Horas: número de horas empleadas en el proyecto.
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos.
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
  * Test: solo contar los test realizados por el equipo nuevos.
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto.

### Resumen por cada integrante del equipo:

* Marina Ramiro Fernández:
Encargada de la realización de la task “Importación de censo a partir de Excel”. Con 43 commits que demuestran la evolución de la tarea poco a poco, así como los bugs encontrados en el camino señalados como incidencias en las Issues correspondientes (#124, #127, #133, #140, #146). La únicas issues señaladas como wontfix son:
#127: Error al comprobar mediante los test que se importan datos duplicados.
#75: Crear página de error. 
Se ha desarrollado un sistema que muestra el error en rojo en la vista. Sin embargo, la primera idea fue crear páginas personalizadas de error. También se ha descartado el desplegable para la elección de formato para nuevas modalidades de importación.
La funcionalidad ha sido concluida correctamente sin errores de integración con el módulo User, Census y Voting. Mantiene la coherencia entre las vistas asociadas a esos módulos así como de las claves primarias que participan. Podemos detallar que se ha cerrado cumpliendo los siguientes requisitos:
No se podrá realizar una importación sin incluir un archivo excel.
No se incluirán los datos de archivos con errores: 
Celdas vacías
Sin cabecera
Sin columnas referidas a voting y voter
Los datos importados no se importarán si ya están en la bbdd.
Si el votante no está registrado en bbdd se le creará un usuario cuyo id será el especificado en el archivo excel y con un nombre creado aleatoriamente.
Si el votante está registrado en bbdd su voto se incluirá como un nuevo par (voting-voter) sin necesidad de crearle un nuevo usuario.
Para intentos incorrectos de importación aparecerá un mensaje de error descriptivo.
Para que la votación se agregue al census el voting_id debe pertenecer a una votación ya creada previamente y cumpliendo con los estados impuestos para poder realizar votaciones.
Se han realizado 6 test unitarios, el +1 se refiere al test de la issue #127 wontfix.
A medida que se ha ido avanzando en la funcionalidad han ido apareciendo nuevos requisitos para que cumpliera con las expectativas de una importación coherente, intuitiva y de calidad.


* Rubén Suárez David: Ha implementado la funcionalidad del frontend de administración de censos.
A pesar de que ha realizado una tarea bastante absequible ha realizado la documentación de gestión de ramas y además se ha puesto a ayudar a los demás miembros del equipo decide part aracena 1,2 y 3 echando horas en reuniones individuales de cada uno o por subgrupo.

* Luis Cerrato Sánchez: Ha implemenetado el frontend de cabina de votación con varias preguntas, con los tests correspondientes, así como la documentación referente a la gestión de equipos. Ha asistido a varias reuniones de trabajo, así como la reuniones de release.
* Juanjo: Ha implementado la paginación de la página principal de censos en grupos de cinco. Implementación de sistemas de búsqueda e implementación de ordenación ascendente por votante y votación. Todo con sus respectivos test.

* Ernesto: Ha implementado la exportación del censo incluyendo la exportación a distintos tipos de archivos (pdf, ods, xls,...), con sus tests correspondientes. También ha realizado su parte de la documentación asignada. 

## Integración con otros equipos

Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

[Decide-part-aracena-1](https://github.com/decide-part-aracena/decide-part-aracena): : la integración ha consistido en desarrollar el frontend de la votación con varias preguntas, dicha creación ha sido creada por un Alejandro Carrasco Núñez, del grupo decide aracena 1, estableciendo una comuncación con dicho compañero para la resolución de dudas acerca del desarrollo de su funcionalidad. Esta implementación ha tenido lugar en el módulo de Voting.

[Decide-part-aracena-2](https://github.com/decide-part-aracena/decide-part-aracena): la integración ha consistido enla adapatación de la visualización de los resultados de la votación con varias preguntas por parte de Manuel Rodríguez Sánchez, de decide aracena 2. Esta implementación ha tenido lugar en el módulo de visualización.

## Resumen ejecutivo
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

A continuación, describiremos con mayor detalle el proceso de desarrollo de las distintas funcionalidades, el sistema que conforman y el entorno donde hemos trabajado. Además, añadiremos un ejercicio de propuesta de cambio.
Partimos de que cada integrante ha realizado un incremento diferente para el Decide original del que hicimos fork. Nuestro equipo (decide-part-aracena-3) se ha centrado en el módulo de censo, creando 5 tareas individuales: <br>

FRONTEND DE CABINA DE VOTACIÓN CON VARIAS PREGUNTAS <br>

Se ha implementado el frontend de la cabina de votación para votaciones con varias preguntas. Al acceder a la cabina de votación, primero se inicia sesión con el usuario a votar, y después  se pueden escoger diferentes opciones para las preguntas previamente creadas. <br>

FRONTEND DE ADMINISTRACIÓN DE CENSO (CRUD) <br>

Se ha implementado un CRUD de los datos de censo. La funcionalidad se centra en la creación de censo, su listado y la eliminación o actualización del par votación-votante. En la vista se muestran los datos mediante una tabla cuya cabecera es una tabla que pone voter_id y voting_id
El tratamiento que podemos tener con esos datos se mejora con la siguiente funcionalidad: <br>

PAGINACIÓN Y FILTRADOS  <br>

Como mejora en la vista del crud de censo, se ha añadido un sistema de paginación para no sobrecargar la tabla con todos los pares registrados. Por otro lado, se ha implementado como funcionalidad una ordenación ascendente para voting o voter. Además, consta de un buscador que permite filtrar por id, tanto de la votación como del votante. <br>

IMPORTACIÓN DE CENSO A PARTIR DE EXCEL <br>

Mediante la implementación de esta funcionalidad y aportando una vista nueva para ello, es posible añadir nuevos datos de censo desde cualquier archivo excel que cumpla con ciertos requisitos impuestos (descritos en el resumen bajo los indicadores del proyecto). No solo añade pares de votación-votante si no que si el votante es un nuevo usuario lo registra.  <br>

EXPORTACIÓN DE CENSO <br>

Se ha implementado un desplegable que permite exportar los datos del censo en diferentes formatos. Dentro de la exportación, podemos encontrar diversos métodos para exportar a distintos archivos (pdf, csv, ods, html…). 

## Descripción del sistema

Para la ejecución de este proyecto al ser un sistema donde se requiere el uso de interfaces de usuario, hemos seguido el patrón arquitectónico MVC. Dicho patrón es utilizado para separar el código por sus distintas responsabilidades, manteniendo distintas capas que se encargan de hacer una tarea muy concreta, lo que ofrece beneficios diversos. 
La principal virtud de este es la separación del código en tres capas diferentes, Modelo Vistas y Controladores (MVC). Esto define una mejor estructura del programa e influye positivamente en la calidad, reusabilidad y mantenimiento del código.
Modelos -> Es la capa donde se trabaja con los datos, por tanto, contendrá mecanismos para acceder a la información y también para actualizar su estado. Los datos los hemos alojado en la base de datos Postgres.
Vistas -> Contienen el código de nuestra aplicación que va a producir la visualización de las interfaces de usuario, o sea, el código que nos permitirá renderizar los estados de nuestra aplicación en HTML. En las vistas nada más tenemos los códigos HTML y JSON que nos permite mostrar la salida. Las vistas requerirán los datos a los modelos y con ellas se generará la salida.
Controladores -> Es la capa que sirve de enlace entre las vistas y los modelos, respondiendo a los mecanismos que puedan requerirse para implementar las necesidades de nuestra aplicación. En nuestro proyecto los controladores serían los ficheros views,py.
Por este motivo el patrón utilizado se refina un poco y lo componen las siglas MTV.
El flujo de trabajo sería:
1.       El usuario realiza una solicitud a nuestro sitio web.
2.       El controlador se comunica tanto con modelos como con vistas.
3.       En ocasiones las vistas pueden solicitar más información a los modelos.
4.       Las vistas envían al usuario la salida.

Como framework que utiliza este patrón arquitectónico en el que nos hemos basado, hemos usado django.
Django es un framework web de alto nivel, escrito en Python, que permite el desarrollo rápido de sitios web seguros y mantenibles. Es gratis y de código abierto.
Antes de instalar Django, instalaremos una herramienta extremadamente útil que ayudará a mantener tu entorno de desarrollo ordenado en tu pc, dicha herramienta son los entornos virtuales.
Creamos un entorno virtual que aísla la configuración de Python/Django para cada proyecto.
Deberemos conocer el directorio donde vamos a crear el entorno virtual, una vez ahí haremos este comando, para crearlo:
$ python3 -m venv myvenv
El comando anterior creará un directorio llamado myvenv que contiene nuestro entorno virtual. Una vez que lo tengamos  debemos activarlo e instalar los requerimientos de nuestro proyecto con el comando:
(myvenv) ~$ pip install -r requirements.txt
 Los requerimientos son:
Django==2.0
pycryptodome==3.6.6
djangorestframework==3.7.7
django-cors-headers==2.1.0
requests==2.18.4
django-filter==1.1.0
psycopg2==2.8.4
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
pandas==1.5.1
django-import-export
selenium
django-allauth
WeasyPrint

A parte tendremos que hacer las migraciones pertinentes con los comandos
(myvenv) ~$ python manage.py makemigrations
(myvenv) ~$ python manage.py migrate
Una vez hecho esto también nos haría falta en PostgreSQL crear usuario y base de datos, que lo haríamos con los siguientes comandos.
(myvenv) ~$ sudo su - postgres
 ~$ psql -c “create user decide with password ‘decide’”
 ~$ psql -c “create database decide owner decide”.
Las principales virtudes de Django son:
Un mapeador objeto-relacional.
Aplicaciones "enchufables" que pueden instalarse en cualquier página gestionada con Django.
Una API de base de datos robusta.
Un sistema incorporado de "vistas genéricas" que ahorra tener que escribir la lógica de ciertas tareas comunes.
Un sistema extensible de plantillas basado en etiquetas, con herencia de plantillas.
Un despachador de URLs basado en expresiones regulares.
Un sistema "middleware" para desarrollar características adicionales; por ejemplo, la distribución principal de Django incluye componentes middleware que proporcionan cacheo, compresión de la salida, normalización de URLs, protección CSRF y soporte de sesiones.
Soporte de internacionalización, incluyendo traducciones incorporadas de la interfaz de administración.
Documentación incorporada accesible a través de la aplicación administrativa (incluyendo documentación generada automáticamente de los modelos y las bibliotecas de plantillas añadidas por las aplicaciones).
Como hemos dicho antes Django implementa el patrón MVC, pero hay quien prefiere adherirse al MTV: modelo, template, vista.
Primero, debemos aclarar que al momento de diseñar Django, no se buscó apegarse a nada en particular, sino desarrollar una herramienta que funcione lo mejor posible.
Si bien es cierto que se asemeja mucho a la implementación del patrón MVC, para Django la Vista describe “qué” datos serán presentados y no “cómo” se verán los mismos. Aquí es donde entran en juego los templates, que describen “cómo los datos son presentados”.
Se dice que el “controller” de un MVC clásico está representado por el propio framework. Es decir, el sistema envía una petición a la vista correspondiente, de acuerdo a la configuración de URL de Django (archivo de configuración).
 
Nuestro proyecto está estructurado con una carpeta “Decide” que contiene la aplicación en sí. En ella se alojan los diferentes módulos de la aplicación los cuales son:
authenticacion
base
booth
census
decide
gateway
graphic
mixnet
postproc
images
store
test-scripts
users
visualizer
voting
Otros archivos .py como lo son ejemplos de settings y el manage
Los subgrupos se han repartido los tres módulos principales de forma que nosotros nos hemos encargado del de census, este como el resto sigue la misma estructuración:
Una carpeta templates con los html de las vistas.
Models.py donde se crea el modelo
Forms.py para crear el formulario del modelo
Tests.py aloja todos las pruebas unitarias realizadas
Test_selenium.py contiene las pruebas de vistas usando Selenium
Urls.py que contiene los enlaces referenciado
Views.py donde se definen los lads funciones a utilizar


De forma base Decide es un software de voto electrónico secreto y seguro. Siendo software libre, su repositorio público en github nos permite hacer fork sobre él y realizar una serie de incrementos con motivo de pasar la asignatura fomentar el mismo crecimiento de este tipo de filosofía software.  
En cuanto al apartado funcional, hemos mejorado el Decide base con los incrementos que se detallan a continuación:

Importación de censos a partir de Excel:
Esta funcionalidad nos permite poder  importar los censos mediante archivos .xlsx (formato típico de excel). Utiliza un sistema de filtrado donde hemos tenido que utilizar la librería pandas para tratar los datos convirtiéndolos en dataframes

Fronted de cabina de votación con varias preguntas:

Al acceder a la cabina de votación, por medio del listado de votaciones o por la vista principal de la aplicación, primero se inicia sesión con el usuario a votar, y después  se pueden escoger diferentes opciones para las preguntas previamente creadas y pulsar el botón de enviar para que se envíen los votos.

Fronted de la administración de censo:

Esta funcionalidad nos permite poder listar todos censos creados en la base de datos que tenemos en local, mostrar detalles de cada censo que tenemos en el listado anterior, actualizar los censos al darle al ver los detalles para cambiar los parámetros que consideremos oportunos, crear censos para que en listado se vayan agregando de manera concurrente y borrar censos cuando queremos que ya uno no aparezca en el listado anterior.

Paginación y filtrados:
La vista CRUD del censo tiene ahora un sistema de paginación donde muestra en grupos de cinco, dicha paginación crece dinámicamente. Además el sistema de búsqueda muestra en el momento los censos que contienen el número que se teclee. Finalmente también podemos acceder a una lista ordenada ascendentemente de los votantes o las votaciones.

Exportación de censo:

Esta funcionalidad nos permite poder exportar el listado de censos que tenemos en base de datos a los siguientes formatos csv, xls, yaml, json. Para el formato de json y pdf se abre una nueva ventana en el navegador de manera que en cada una aparecen los datos acorde a los formatos especificados, para los otros 2 se descarga un documento de manera que contiene los datos del listado de censos.

## Visión global del proceso de desarrollo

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

## Entorno de desarrollo

En este documento se explicará el entorno de desarrollo utilizado por parte de los miembros del equipo y las distintas opciones que se han usado.
La primera de ellas es el uso de una máquina virtual Ubuntu, versión 20.04 ó 22.04. Dichas máquinas virtuales eran creadas desde VirtualBox, aplicación la cual sirve para hacer máquinas virtuales con instalaciones de sistemas operativos. Esto quiere decir que, si tienes un ordenador con Windows, GNU/Linux o incluso macOS, puedes crear una máquina virtual con cualquier otro sistema operativo para utilizarlo dentro del que estés usando. Para el uso de estas, previamente tenías que descargar el ISO de Ubuntu e inicializarla desde la aplicación añadiéndole la configuración a tu gusto.
La segunda es la instalación de Ubuntu en un pendrive, la cual fue usada por un solo miembro del grupo y se realizaba con la descarga e instalación mediante otro programa externo de la imagen de Ubuntu en el dispositivo, para realizar después la configuración de arranque de tu PC para que se inicie con la imagen nueva.
Una vez dentro de Ubuntu, realizaremos las siguientes instalaciones desde el terminal, para tener todo a punto para la realización del proyecto Decide.
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.8 python3.8-dev python3.8-venv python3-pip postgresql libpq-dev
En el comando de arriba realizamos la instalación de Python y del entorno virtual.
python3.8 -m venv pyEnv
source pyEnv/bin/actívate
Activamos el entorno virtual creado previamente.
git clone https://github.com/decide-part-aracena/decide-part-aracena.git
Una vez clonado el repositorio del proyecto, instalaremos una serie de paquetes para el correcto funcionamiento del proyecto en general. Todos estos paquetes se encuentran incluidos en un .txt con las versiones necesarias para nuestro proyecto. Por lo que, lo primero será acceder a requirements.txt y una vez dentro realizar el comando pip install -r requirements.txt. Se descargarán los siguientes paquetes:
Django==2.0
pycryptodome==3.6.6
djangorestframework==3.7.7
django-cors-headers==2.1.0
requests==2.18.4
django-filter==1.1.0
psycopg2==2.8.4
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
pandas==1.5.1
django-import-export
selenium
django-allauth
WeasyPrint

Una vez instalados los paquetes, se procederá a crear una base de datos y el usuario postgres. Esta creación se realiza siguiendo los siguientes comandos (nombre de usuario y contraseña son ejemplos):
sudo su – postgres
psql -c "create user decide with password 'complexpassword'"
psql -c "create database decidedb owner decide"
exit 
Para comprobar el correcto uso de código y de realización de tests del proyecto, se siguen una serie de comandos que se detallan a continuación:
./manage.py createsuperuser
Creamos un superusuario.
./manage.py makemigrations
./manage.py migrate
Hacemos las migraciones.
./manage.py runserver
Iniciamos la aplicación.
./manage.py test
Para ejecutar todo el conjunto de tests.
./manage.py test <módulo a seleccionar>
Para ejecutar sólo los test de un módulo.
Para la realización y organización local del código, utilizaremos Visual Studio Code, el cuál es un editor de código fuente desarrollado por Microsoft. Es software libre y multiplataforma, está disponible para Windows, GNU/Linux y macOS. VS Code tiene una buena integración con Git, cuenta con soporte para depuración de código, y dispone de un sinnúmero de extensiones, que básicamente te da la posibilidad de escribir y ejecutar código en cualquier lenguaje de programación.
En este proyecto, trabajaremos sobre Django, cuya versión que usaremos es la 2.0. Django es un framework web de alto nivel que permite el desarrollo rápido de sitios web seguros y mantenibles. Desarrollado por programadores experimentados, Django se encarga de gran parte de las complicaciones del desarrollo web, por lo que podemos concentrarnos en escribir nuestra aplicación sin necesidad de reinventar la rueda. Es gratuito y de código abierto, tiene una comunidad próspera y activa, una gran documentación y muchas opciones de soporte gratuito y de pago.
Para la realización de casos de pruebas, concretamente de vistas, utilizaremos una herramienta llamada selenium, la cual es un entorno de pruebas de software para aplicaciones basadas en la web. Selenium provee una herramienta de grabar/reproducir para crear pruebas sin usar un lenguaje de scripting para pruebas (Selenium IDE). También se instala desde el requirements.txt, pero para esta herramienta en particular necesitamos instalar una cosa más, Chromium, el cual es una versión de código abierto de Google Chrome, pero sin todos los códecs exclusivos y otros elementos con los que Google pretende diferenciar Chrome de otros navegadores. Así pues, Chrome es la suma de Chromium y una serie de plugins propietarios, un mantenimiento dedicado, y opciones diseñadas por los desarrolladores de Google para hacerlo único. Para instalarlo, usaremos el siguiente comando: 
sudo apt install chromium-browser chromium-chromedriver


## Ejercicio de propuesta de cambio

En primer lugar, para poder efectuar un cambio en el sistema, es necesario crear una issue en el repositorio con las características de la misma. En este caso cogeremos de ejemplo una issue descrita en la documentación del repositorio de decide.
https://github.com/EGCETSII/decide/blob/master/doc/issues.md
La issue escogida es la siguiente: “Estudiar la usabilidad y definir una nueva interfaz usable, con componentes css.”. Las caracterísitcas de la issue serían las siguientes:
Title: Nueva interfaz usable con componentes css
Comment: Estudiar la usabilidad y definir una nueva interfaz usable, con componentes css.
Assignees: luicersan
Labels: enhancement, help wanted
Projects: decide-part-aracena-backlog (To do)
Tendremos en cuenta que el desarrollo de esta funcionalidad lo implementará el usuario luicersan, por lo que la rama del repositorio en la que se implementará en un primer momento será la del usuario, con nombre igual al del usuario, “luicersan”.
Una vez creada la issue, hay que empezar a desarrollar esta, por lo que cambiaremos la issue de estado en el proyecto, decide-part-aracena-backlog, pasaría de la columna To do a in Progress.
A continuación, abriremos el entorno de desarrollo en el que se desarrollará la issue, en este caso elegiremos Visual Studio Code. Abriremos la terminal (Ctrl + `) y clonaremos el repositorio:
git clone[ https://github.com/decide-part-aracena/decide-part-aracena.git](https://github.com/decide-part-aracena/decide-part-aracena.git)
Una vez clonado, accederemos a la carpeta del proyecto.
cd decide-part-aracena
Una vez en la carpeta del proyecto, cambiaremos a la rama en la que desarrollaremos la nueva funcionalidad.
git checkout luicersan
git pull
En la rama luicersan, haremos los cambios necesarios para la implementación de la issue escogida. Una vez implementada la issue, habría que hacer un commit a la rama luicersan.
Añadimos todos los cambios hechos al commit
git add .
Hacemos commit de los cambios, con el mensaje con la estructura indicada en la documentación del repositorio (siendo XX el número que identifica a la issue creada en github):
git commit -m “feature #XX: nueva interfaz usable con componentes css“
A continuación, implementaremos los tests correspondientes a la funcionalidad implementada. Antes de empezar a implementar los tests correspondientes, debemos cambiar el estado de la issue de la columna In Progress a la columna Testing. Cabe mencionar que la funcionalidad a implementar consiste en definir una nueva interfaz, por lo que los tests serían probando las nuevas vistas implementadas. Una vez implementados los tests, hacemos otro commit con su mensaje correspondiente a los tests:
git commit -m “test #XX: tests de nueva interfaz usable con componentes css“
Por último, un git push para subir los cambios realizados a la rama del repositorio remoto:
git push
Una vez están todos los cambios realizados en la ramam del repositorio remoto, habría que crear una pull request desde la rama donde se ha desarrollado la funcionalidad, luicersan en este caso, a la rama develop, que es la especificada en nuestro proyecto para nuevas funcionalidades probadas. Los datos de la pull request serían los siguientes:
Title: Nueva interfaz usable con componentes css
Reviewers: juaalvcam, rubsuadav
Asignees: luicersan
Antes de efectuarse la revisión por parte de los compañeros, la pull request deberá de pasar por dos “checks” que hemos impuesto.
El primero es un flujo de Github actions, que realiza una serie de acciones. Si todas ellas se ejecutan con éxito, la pull request quedará marcada con el primer check verde. De lo contrario se marcará con una cruz roja, que habŕa que corregir antes de que la tarea sea revisada por los compañeros.
En segundo lugar, los cambios realizados pasarán por la plataforma Codacy, que detectará malos olores en el código realizado. Si se detecta alguno de estos malos olores, se marcará con una cruz roja. Una vez corregidos estos malos olores, se realizará otro commit de la siguiente forma:
git add .
git commit -m “refactor #XX: eliminados malos olores nueva interfaz”
git push
Una vez el código de la pull request tenga los dos checks verdes, pasará a ser revisado por las personas asignadas como revisoras de la misma. En primer lugar, se cambia la issue en el backlog a la columna Review. Estos revisores podrán hacer comentarios sobre la funcionalidad, denegándola hasta que se realicen estos cambios o, si ven todo correcto, aceptándola.
Una vez aceptada esta pull request, el código de la nueva funcionalidad será estable y se encontrará en funcionamiento en develop, por lo que habría que cambiar de nuevo la issue en el backlog a la columna de Done.
En la pestaña de Issues del repositorio en habría que acceder a la issue para cerrarla, pulsando el botón “Close issue” al final de la página.
Una vez el cambio está en develop, y está integrado con las demás funcionalidades en develop, se crearía una nueva Pull Request desde develop hacia la rama master, siguiendo el mismo procedimiento descrito anteriormente.

## Conclusiones y trabajo futuro

Desde el inicio, tanto el equipo decide-part-aracena como la subdivisión (grupo 3), hemos llevado a cabo una metodología bastante sencilla y eficaz para la gestión de los equipos, del código y de las incidencias. A pesar de ello, y como era de esperar, han surgido diferentes problemas y conflictos que se han resuelto de manera razonable y cumpliendo con los hitos impuestos. Gracias a las reuniones prácticamente diarias del subgrupo y a la subida periódica del código, todos hemos estado actualizados y al tanto de lo que se había concluido, las nuevas issues y las incidencias ocurridas. 
Gracias a herramientas, hasta el momento desconocidas para el grupo como Codacy, teníamos una referencia más que nos ayudaba a tener mejores prácticas. Todo ello teniendo a GitHub como base, conforman un registro de recursos útiles para la gestión del código, las distintas ramas y su integración.
Al principio nos encontrábamos algo confusos con el tema de la integración continua ya que era una experiencia que no habíamos vivido de esta manera. Coordinarnos con otros grupos y sus formas de trabajar ha tenido sus subidas y bajadas ya que en muchos casos no disponíamos del tiempo suficiente como para reunirnos a resolver dudas concretas y otras cuestiones. A medida que avanzábamos nos íbamos dando cuenta de cómo había que actuar, de qué manera documentar las ocurrencias y qué debía de cumplir cada funcionalidad para que realmente estuvieran bien construidas e integradas.
El equipo se lleva unas lecciones aprendidas que hasta ahora solo eran pinceladas, nuevas funcionalidades realizadas, conocimiento de un framework no utilizado anteriormente (django) y una gestión del personal y del proyecto espectaculares. Todo ello gracias al esfuerzo y a la implicación de todos los integrantes del equipo decide-part-aracena-3.

MEJORAS

A nuestro parecer, el proyecto conlleva un número de horas que serían mejor organizadas si desde el comienzo de la asignatura se construyeran los distintos equipos así como la asignación de la temática o módulos.
En cuanto a las propuestas de futuro que no han sido desarrolladas en el sistema que se entrega podemos enumerar lo siguiente:

Importación de censo a partir de archivos de formatos distintos al xlsx con desplegable.
Importación de censo y creación de nuevas votaciones a partir del archivo subido.
Más opciones de filtrado y ordenación del censo.
Interfaz responsive de la cabina de votación para que funcione en dispositivos móviles.
Accesibilidad en la cabina de votación.

</body>
</html>


