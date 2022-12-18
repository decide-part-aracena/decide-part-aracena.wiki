# Decide-part-aracena-1
* Grupo 1 
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración

## Miembros del equipo: 

La implicación fué calculada con una votación en secreto de todos los miembros del equipo.

| Miembro | Implicación |
| ------------- | ------------- |
| [Carrasco Núñez, Alejandro](https://github.com/alecarnun) | 8 |
| [Delgado Sánchez, José María](https://github.com/Josdelsan) | 10 |
| [López Durán, Noelia](https://github.com/lNoelia) | 9.4 |
| [Molina Arregui, Rosa María](https://github.com/rosmolarr) | 9.4 |
| [Nadal García, Ricardo](https://github.com/Rick3600) | 9.4 |

## Enlaces de interés:
* https://github.com/decide-part-aracena/decide-part-aracena
* http://decide.ddns.net/ (algunas funcionalidades pueden no funcionar correctamente debido a que se encuentra desplegado en una red domestica y hay limitaciones de infraestructura cuya solución se va del ámbito de la asignatura)

## Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |
[Carrasco Nuñez, Alejandro](https://github.com/alecarnun) | – | 26| 231| 9| 5 | Votaciones Sí/No, aplicar la Ley D’Hont, múltiples preguntas por votación
[Delgado Sánchez, José María](https://github.com/Josdelsan)  | – | 34| 735| 9 + 2 tests descritos*| 12   | Inicio de sesión por email y página de inicio
[López Durán, Noelia](https://github.com/lNoelia) | – | 34|938| 7 + 3 tests descritos*| 5 | Inicio de sesión por redes sociales (Facebook, Gmail y Discord)
[Molina Arregui, Rosa María](https://github.com/rosmolarr) | – | 18| 415| 6| 4 | Frontend de administración de usuarios (CRUD)
[Nadal García, Ricardo](https://github.com/Rick3600) | – | 17| 539| 7| 5 | Login, logout y registro de usuario
**TOTAL** | - |129 | 3036| 38 + 5 tests descritos*| 31 | -

* Los tests descritos son tests que no se pueden ejecutar debido a la infraestructura de la organización. Tienen descritos los pasos que se deben hacer para probar la funcionalidad

```bash
Total ctimes: 1511
Total files: 195
Total loc: 6617
| Author                     |   loc |   coms |   fils |  distribution   |
|:---------------------------|------:|-------:|-------:|:----------------|
| lNoelia                    |   886 |     10 |     18 | 13.4/ 2.2/ 9.2  |
| Josdelsan                  |   735 |     27 |     25 | 11.1/ 5.9/12.8  |
| Rick3600                   |   539 |     17 |     12 | 8.1/ 3.7/ 6.2   |
| rosmolarr                  |   415 |     18 |     15 | 6.3/ 3.9/ 7.7   |
| alecarnun                  |   231 |     26 |      7 | 3.5/ 5.7/ 3.6   |
| noelopdur                  |   202 |     24 |      5 | 3.1/ 5.2/ 2.6   |
| José María Delgado Sánchez |    28 |      7 |      2 | 0.4/ 1.5/ 1.0   |
```

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* [Decide-part-aracena-2](https://github.com/decide-part-aracena/decide-part-aracena): Apartados de la pagina de inicio, panel de administradores, votacion con varias preguntas, pregunta Sí/No y nuevo postprocesado de votos aplicando ley D'Hont
* [Decide-part-aracena-3](https://github.com/decide-part-aracena/decide-part-aracena): Apartados de la pagina de inicio, nuevo tipo de votacion con definicion y administracion de varias preguntas en la misma votación.

## Resumen ejecutivo
El trabajo se ha fundamentado en realizar modificaciones a la aplicación Decide, la cual consiste en un sistema de voto electrónico educativo que implementa un sistema básico de votación electrónica con voto secreto y criptográficamente seguro punto a punto. Su arquitectura es una formada por módulos independientes que permiten no tener que depender de un lenguaje y facilitar el desarrollo de las tareas. 
Gracias a su arquitectura modular y extensible nos ha permitido realizar una serie de modificaciones que han implicado añadir contenido y modificar tres módulos ya existentes, el de Autenticación, el de Votación y el de Base, además de añadir uno nuevo llamado User. 
Nuestro desarrollo se ha realizado en el sistema operativo Linux, algunos lo han realizado en Linux nativo y otros lo han realizado en una máquina virtual. El entorno de desarrollo utilizado por todo el equipo ha sido Visual Studio Code versión 1.74.1.
Hemos utilizado durante todo el desarrollo la plataforma Github para realizar la gestión de código, la gestión de cambios e incidencias, la automatización de la integración y la automatización de la entrega y el despliegue. 
Concretamente, hemos decidido tener una plantilla de commits para facilitar la lectura y accesibilidad del repositorio, en la que se sigue el siguiente formato: 

       <tipo> <incidenciaId>: <descripcion>
 --------------------------------------------------
 En la que “tipo” debe ser una de las siguientes opciones: feat,feature,fix,docs,test o refactor, IncidenciaId debe ser la incidencia asociada a la issue realizada y descripción debe ser una descripción breve de lo realizado. 

Además, para la gestión de incidencia hemos usado las Issues de GitHub, en las que indicamos un título descriptivo del bug/feature/tarea a realizar, una descripción donde expongamos una descripción más detallada de la incidencia y además asignemos a esta incidencia un/a encargad@, un Milestone, el proyecto al que pertenece, el estado de la incidencia y unas etiquetas que la describan.

Durante el desarrollo del proyecto, hemos sido quince participantes en el proyecto, con tres equipos en total formado por cinco personas cada uno. Los tres equipos han trabajado juntas en el mismo repositorio, haciendo uso de una rama de master en la que se realizaban las releases, una rama develop en la que se iban integrando los distintos participantes del proyecto, y una rama individual para cada uno de los que han trabajado en el proyecto. 
Los cambios realizados por nuestro equipo específicamente han consistido en añadir funcionalidades para los módulos modificados comentados previamente. Específicamente se ha realizado el registro de usuario, el inicio de sesión de usuarios de diferentes maneras, entre las que se encuentran el inicio de sesion clásico, el inicio de sesión mediante redes sociales, siendo posible utilizar las cuentas de Facebook, Gmail y Discord,  y el inicio de sesión por email; también hemos realizado el cierre de sesión, un Frontend de administración de usuarios permitiendo realizar acciones de creación, borrado y edición; y modificaciones en las votaciones ya existentes, introduciendo votaciones de tipo Sí y No, poder aplicar la Ley D’Hont para el recuento y poder realizar múltiples preguntas por votación.  Sumado a estos cambios se han añadido los test correspondientes a estas funcionalidades para garantizar el fácil desarrollo a futuro.

## Descripción del sistema
Decide es un sistema de voto electrónico educativo desarrollado en el framework web Django con Python, que trata de implementar un sistema básico de votación electrónica con voto secreto y criptográficamente seguro punto a punto. Este sistema trata de aportar resolviendo el problema de las votaciones de forma efectiva, sin ser un sistema de uso real, por lo que se pueden simplificar los problemas; además aporta una implementación de referencia y permite realizar extensiones en cualquier tecnología cumpliendo una API web básica. Adicionalmente uno de sus principales puntos claves y objetivos es que es un proyecto de software libre, público con código en github y que debido a su estructura da una serie de puntos de extensión para que estudiantes de la asignatura EGC puedan trabajar y ampliar su desarrollo.

En referencia a su arquitectura Decide se compone de subsistemas independientes pero interconectados mediante el uso de una API concreta. Gracias a esta independencia no es necesario depender de un solo lenguaje de programación, y nos permite distribuir la carga en diferentes máquinas. Por otro lado, en el proceso de desarrollo nos facilita abordar las diferentes tareas al tener cada subsistema una tarea específica dentro de la aplicación.
Los subsistemas se representan mediante los diferentes modelos (objetos) y que el usuario podrá visualizar mediante las diferentes vistas implementadas.
Para la implementación se ha necesitado crear un entorno virtual de Python : python3 -m venv <myenvname>. Debemos activar este entorno con : source <myenvname> /bin/activate y desactivarlo con deactivate. Como base de datos se ha empleado PostgreSQL, y para crear la nuestra usamos: sudo su - postgres, psql -c “create user decide with password ‘decide’”, y psql -c “create database decide owner decide”.

Debe actualizarse dada la creación de nuevos atributos en algunos modelos. Para las migraciones y preparar la base de datos utilizaremos los comandos (dentro de la carpeta decide): ./manage.py migrate y ./manage.py createsuperuser (crear super usuario)
Para ejecutar los módulos se usa el comando: ./manage.py runserver
Nuestras tareas han implicado cambios en diferentes subsistemas, por lo que ha sido necesaria una gran coordinación entre los distintos participantes del proyecto y del equipo.
Los subsistemas desarrollados/modificados son:
* Autenticación: donde se permite autenticar a los votantes y asegura que no habrá votos adicionales. Para ello la persona se autentica para hacer la votación (usuario y contraseña). Además hay diferentes formas de autenticación, además del usuario/contraseña, como por correo electrónico y otras redes sociales.
* Votación: Se definen las preguntas con su número de opciones y configuración específica. Una votación implica varias preguntas, lo cual se tendrá en cuenta para su recuento y visualización. Además una pregunta puede tener como opciones solamente Sí y No, lo cual excluye de poder tener opciones adicionales.El usuario puede elegir entre dos tipos de postprocesado (Identity o D’Hont) y definir un número de escaños por votación (en caso de haber elegido D´Hont)
* Post-procesado: Una vez con el recuento de votos, el subsistema se encargará de traducir la entrada (lista de números) a un resultado coherente.
Esto cambia según el tipo de recuento implementado: Identity (forma de cálculo por defecto de decide) y D’Hont (usa el método D'Hont para calcular a partir de los votos y escaños de la votación para el cálculo del ganador).
Base (página base del usuario): es el módulo base de la aplicación. Se ha desarrollado una página de inicio para el registro y login de los usuarios a la aplicación. Además el administrador tendrá un espacio en la aplicación donde verá en forma de tabla a los usuarios. Tendrá el permiso de hacer las operaciones básicas CRUD (Create, Read, Update, Delete)  sobre los usuarios registrados en la página.

Lista de subsistemas modificados:
* Autenticación: 
  * Inicio de sesión por e-mail, en la cual se envía un correo al email especificado con un enlace. Este enlace es válido por 10 minutos y pasados estos 10 minutos no permitirá el inicio de sesión.
  * Inicio de sesión por redes sociales. Las redes sociales son Facebook, Google y Discord. Cuando se hace inicio de sesión por primera vez, se creará un usuario con el nombre de usuario elegido en las redes sociales. En caso de estar en uso se añadiría un número al final de este para evitar duplicidad.
  * Inicio de sesión por usuario y contraseña, encontrándose este en la página a la que se redirige a aquellos usuarios que entren por primera vez en la página y que no tengan la sesión iniciada. Además esta página actuará como punto de enlace a los demás tipos de inicio de sesión además de al registro de usuario.
  * Registro de usuarios, que permite crear a cualquier persona un nuevo usuario introduciendo el nombre, apellido, nombre de usuario, correo, la contraseña, esta última dos veces para asegurar que el usuario no se equivoque al crearlo, adicionalmente se ha tenido en cuenta que no se pueda crear un usuario nuevo con un correo ya utilizado, saltando un error en la creación en el caso de que se intentara.
  * Cierre de sesión, se tiene un apartado en la cabecera que le saldrá a todos los usuarios con la sesión iniciada que les permite cerrar sesión y volver a la página de inicio de usuario.
* Postprocesado:
  * Aplicar Ley D’Hont. Este será un nuevo recuento que será una alternativa al método Identity que calcula el decide por defecto. El usuario que crea una votación puede elegir este postprocesado, además de un número de escaños, necesarios para hacer este recuento.
* Votación:
  * Múltiples preguntas por votación. En una votación se pueden incluir más de una pregunta (relación ManyToMany entre Voting y Question), habiéndose modificado la función tally para que se haga correctamente esta operación con las nuevas modificaciones.
  * Votación Sí/No. Una pregunta podrá tener 2 opciones Sí/No. El usuario solo debe de marcar la casilla Si/No si tiene la intención de que dicha pregunta sea de Sí/No. Sin embargo, una pregunta de ese tipo no tendrá más opciones extras
* Base (página base):
  * Página de inicio para usuarios donde se muestran las votaciones comenzadas, pendientes de recuento y finalizadas donde el usuario se encuentra en el censo.
* Users:
  * Frontend de administración de usuario donde se permite editar, borrar, y crear usuarios.

## Visión global del proceso de desarrollo

En cuanto a el proceso de desarrollo empezaremos contando cuál es el proceso de gestión de incidencias.

El equipo ha utilizado github como herramienta para  gestionar tanto el proyecto como las incidencias que lo componen para así tenerlos vinculados al repositorio. Las incidencias se crean desde el menú Issues donde, a continuación, detallamos los campos a completar.
 
* Título: descripción clara y concisa sobre la información de la incidencia.
* Identificador: número generado de forma ordinal por github. Usado para vincular commits a una incidencia determinada.
* Comentario: descripción más detallada de la incidencia.
* Asignación: miembros del equipo encargados de gestionar la incidencia.
* Etiquetas:  El equipo decidió crear etiquetas personalizadas para agrupar las incidencias en función del subsistema al que se le va a hacer un incremento. Además se añadieron las etiquetas de EPIC, CI/CD (integración continua) adicionalmente se usan algunas etiquetas ya creadas por github: bug,duplicate,enhancement, help wanted, invalid, question, wontfix.
* Proyecto (y estado): vinculamos la incidencia al proyecto correspondiente y le asignamos un estado.
* Estados: 
  * Todo: incidencia por hacer.
  * In Progress: se ha comenzado a trabajar en ella.
  * Review: esperando a ser revisada.
  * Testing: desarrollo de las pruebas.
  * Done: considerada como hecha.
* Milestone: hito para agrupar las diferentes incidencias que deben estar listas para una fecha de entrega determinada.
* Desarrollo: rama y pull request asociada a la incidencia.
Para la gestión del código fuente hemos utilizado git y hemos utilizado todo el equipo un repositorio común con una rama master y otra develop además de una para cada participante. Cada uno ha ido subiendo sus cambios a su rama personal y ha ido realizando pull requests a develop siempre que tuviera un fragmento de código funcional y con un valor mínimo.
Hemos realizado una plantilla de commits, que indica que seguirán un formato tal como el siguiente: tipo #incidenciaId: descripción
* El tipo será uno de los siguientes opciones : feat o feature, fix, docs, test, refactor.
* La incidencia id debe ser el número identificador asociado a la issue realizada.
* Descripción debe ser una descripción breve de lo realizado.
Cuando se hace una PR otra persona del mismo equipo realiza una revisión de dicha PR comprobando que todo funciona correctamente, una vez que esta persona lo ha revisado y verificado, acepta la Pull request.
 
Tenemos una serie de archivos que no se suben ya que están en el `.gitignore`. Estos archivos corresponden con configuraciones locales (`local_settings.py`) o archivos de secretos (`secrets_settings.py`). Incluido configuraciones del IDE, entornos virtuales de python, etc.

Para la gestión de secretos en el código hemos evitado subir secretos dentro del código en GitHub. Para ello, nuestro grupo propuso una configuración haciendo uso de un archivo de configuración especifico `secrets_settings.py` que contiene toda la información de los secretos y variables dependientes de los mismo que hacen falta para ciertas funcionalidades en tiempo de ejecución. Se configuró el archivo de `settings.py` de modo que si no estaba configurado el archivo de secretos no interfería con el funcionamiento de la aplicación, sólo afecta a las funcionalidades dependientes (algunas del módulo de autenticación). Esta configuración permite el continuar el desarrollo sin tener que compartir los secretos. En producción hay que incorporar estas variables manualmente. Además hemos usado la herramienta de gestión de secretos de GitHub para introducir secretos necesarios para ejecutar los workflows como claves ssh o un token del servicio Codacy.
 
En cuanto a las pruebas, se han desarrollado: los casos de pruebas unitarias, probando el correcto funcionamiento interno de la aplicación, y las pruebas de vistas, realizando pruebas de navegación gracias a Selenium, en las que se ha ido probando que la página mostraba lo que debía y como distintas acciones te llevaban a diferentes páginas.
Las técnicas de automatización utilizadas han sido el uso de las actions, que ejecutaban los test siempre que se hiciera pull request a develop o master, también se realizaban siempre que se hiciera push a develop o master.
 
En cuanto a la integración continua se ha realizado de la siguiente manera: tenemos una rama de master y otra de develop, adicionalmente cada participante tiene una rama personal en la que sube todos sus cambios.
Cada vez que una persona realice una tarea y tenga un cambio mínimo pero significativo esta tendrá que hacer un merge con develop en su rama viendo que funciona todo correctamente, luego este hará una pr a develop, al hacerla se ejecutarán las actions probando que haga buid y que funcionen los test, además de realizar un código de análisis de codacy, en el que se verán los code smells y el coverage.
Adicionalmente cuando se haga un push a master y a develop también se ejecutará el análisis, calculando el coverage de los test, también se probará que haga build y los test.
Tenemos dos workflows de github actions en el proyecto. `django.yml` es un workflow heredado del proyecto base decide que hemos modificado cuando se ejecuta. Adicionalmente nuestro grupo (grupo 1) ha creado un workflow `vpsdeploy.yml`, el cual despliega la última versión de develop cuando se hace push en un VPS.

En cuanto al despliegue, hacemos uso del plugin docker compose. En nuestro caso hemos cambiado la imagen base del contenedor de decide por una basada en Debian (concretamente buster), hemos refactorizado las carpetas para una más clara separación de los archivos de cada contenedor. Además ahora el contenedor decide web ya no hace pull del repositorio, sino que copia los archivos locales. Esto permite probar el servicio de docker con cualquier versión del código. Como se ha comentado anteriormente, para el despliegue remoto tenemos un workflow que, cuando se hace push a develop, despliega dicho commit en un VPS en la url `http://decide.ddns.net/` . Este workflow se conecta por SSH al host, hace git clone del repositorio y checkout a develop, para los contenedores que estén en ejecución, ejecuta el comando docker compose up con la opcion de forzar la creación de las imágenes y en modo detach, y por ultimo borra redes, volumenes, imagenes etc de docker que no estén en uso. Lo ideal sería desplegar la ultima versión de la rama principal cuando se haga una releasse. Pero, en nuestro caso particular de la asignatura, hemos optado por desplegar develop ya que nos es más interesante poder probar los continuos cambios en la rama de desarrollo. Además, el despliegue local, usado con el fin de agilizar el desarrollo, se ha efectuado usando el servidor web de desarrollo por defecto de django (`comando runserver`)



Hemos sido un grupo de 15 personas formado por 3 equipos de 5 cada uno, todos hemos trabajado en el mismo repositorio, teniendo una rama master y una rama develop común, además de una rama para cada uno de los participantes.
Hemos seguido un modelo asambleario en el que todas las reuniones se han realizado con al menos un participante de cada uno de los 3 equipos.
Se han organizado las tareas en el tablero de github projects, permitiendo a todos los participantes conocer el estado de estas en cualquier momento.  La reuniones se han realizado en discord y la comunicación se ha intentado realizar mediante las issues de github aunque hay casos en los que erróneamente se ha realizado por whatsapp y discord.

Vamos a poner ahora un ejemplo práctico:
 
Imaginemos que se nos encomienda la tarea de preparar docker para el despliegue del M3. Lo primero que tendríamos que hacer sería ir al panel de issues en git y crear una nueva issue.
![image](https://user-images.githubusercontent.com/80246352/208316293-27e4383d-93eb-4da5-817d-7dd8e4abcf41.png)
```
Título: Preparación de Docker para el despliegue del M3
Comentario: En esta incidencia se pretende :
 - Crear un superuser Django para hacer posible el uso del despliegue.
 - Crear un script que popule la base de datos y tener ejemplos para trabajar en nuestras funcionalidades para el M3.
 - Optimizar los archivos de docker.
 - Cambiar la forma de hacer el despliegue para poder hacer despliegue de docker en una rama concreta con los archivos 
locales para dar soporte a los secrets y solucionar los problemas ocurridos en el M2.
```
```
Nos asignaremos la incidencia a nosotros mismos y a los posibles compañeros que también fueran a trabajar en ella. 
Añadiremos el Label correspondiente, en este caso: 
```
![image](https://user-images.githubusercontent.com/80246352/208316324-2fe201c8-ee34-4fb4-8503-7b98f0da44ce.png)
```
Pondremos en projects nuestro proyecto con el estado correspondiente y el milestone:
```
![image](https://user-images.githubusercontent.com/80246352/208316337-829099c4-f485-4c7b-8f4f-f8b3a4e6668f.png)
```
Tras crear la incidencia, empezamos a trabajar en ella y añadimos la incidencia a “In progress”. 
Si con la incidencia a responder tuviéramos problemas, se pueden ir añadiendo comentarios sobre como va la 
funcionalidad e incluso asignar a alguien más y/o añadir un nuevo label “help wanted”:
```
![image](https://user-images.githubusercontent.com/80246352/208316353-a57da99d-f713-4c1e-a0e6-99be483d6cad.png)
![image](https://user-images.githubusercontent.com/80246352/208316379-15972ccb-0feb-4873-94a5-c10a17a6cb46.png)
```
Si te asignan a una tarea, puedes ayudar a tus compañeros subiendo commits, escribiendo comentarios o sugiriendo 
cambios a implementar para solucionar la incidencia:
```
![image](https://user-images.githubusercontent.com/80246352/208316397-02d72a50-a169-40b3-8514-30aa89ec9cb7.png)
```
Siguiendo con la incidencia, se puede seguir colaborando y cuando ya esté terminada, se cerraría.
```
![image](https://user-images.githubusercontent.com/80246352/208316409-cdee57da-a41a-4719-a00a-be5e5980c933.png)

```
Antes de cerrar la incidencia iremos subiendo los cambios periódicamente a la rama de desarrollo mediante pull requests. 
Una vez terminada la incidencia, se suben los últimos cambios a la rama de desarrollo y se cierra. Para crear una pull request
Creariamos la pull a la que iremos añadiendo commits:
```
![image](https://user-images.githubusercontent.com/80246352/208316446-edb04c30-ca79-46f1-b4c4-39ff8f8b0c58.png)

![image](https://user-images.githubusercontent.com/80246352/208316452-99a81110-be4d-4fdf-ade5-4eba0c841c4a.png)

```
También podemos linkear issues a la pull y hay que pedir revisión a compañeros del equipo.
Estos compañeros revisarán la pull y comprobarán que todo funciona correctamente.
```
![image](https://user-images.githubusercontent.com/80246352/208316462-f5c3e6af-bf2a-4267-89c4-0309df1f2e08.png)

```
Cuando la persona ha revisado la pull request, la puedes aceptar:
```
![image](https://user-images.githubusercontent.com/80246352/208316479-cf0eaa65-f89d-41e9-a8e9-f10a9094cc14.png)

## Entorno de desarrollo 

En cuanto al entorno de desarrollo utilizado, varias opciones han sido utilizadas por distintos miembros del grupo.

1. **Máquina virtual virtual Ubuntu(SSH) + Visual Studio Code (Host Windows 10 u 11)** - Para esta configuración se utiliza una máquina virtual con [Ubuntu server 22.04 LTS](https://ubuntu.com/download/server) y la última versión de [Visual Studio Code](https://code.visualstudio.com/download) instalada en un host con Windows 10 u 11. Una vez se conecte haciendo uso de la extensión Remote - SSH a la máquina virtual, se instalará VSC en la máquina virtual. Se debe instalar las siguientes extensiones usando el gestor de extensiones de Visual Studio Code (Para instalar la extensiones en la MV deberá primero instalar Remote SSH y conectarse.):

* [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) (HOST)
* [Django](https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django) (MV)
* [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (MV)
* [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) (MV)

Una vez iniciada la conexión ssh se podrá abrir una terminal para instalar lo necesario en la máquina virtual (Ver guía al final de este apartado) además de las extensiones de VSC indicadas anteriormente a través de la interfaz de gestión de extensiones.

Para crear la máquina virtual hay distintas opciones, usar hipervisores tipo 2 como Oracle VM VirtualBox o VMWare Workstation o usar hipervisores tipo 1 como VMware EXSI o Proxmox VE. En caso de utilizar un hipervisor de tipo 1 hay que configurar el adaptador de red de la máquina virtual para permitir el acceso mediante ssh a través de una redirección de puertos del host a la máquina. Otra opción válida también en hipervisores tipo 1 es configurar el adaptador de red como puente y que se conecte a la red local como un equipo más.

***

2. **Ubuntu 22.04 LTS Nativo** - Para esta configuración se usa un host con Ubuntu 22.04. Habrá que instalar en el sistema la última versión de [Visual Studio Code](https://code.visualstudio.com/download). A continuación se deben instalar las siguientes extensiones haciendo uso de la interfaz de gestión de extensiones de Visual Studio Code:

* [Django](https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django)
* [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
* [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)

***

Para todas configuraciones anteriormente explicadas hace falta instalar una serie de paquetes y crear la base de datos de decide en el sistema, los pasos a seguir en un sistema con Ubuntu 22.04 son los siguiente:

```
#Añadir el repositorio e instalar postgres y python
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.8 python3.8-dev python3.8-venv python3-pip postgresql libpq-dev

#Crear y activar el entorno virtual
python3.8 -m venv pyEnv
source pyEnv/bin/activate

#Clonar el repositorio
git clone https://github.com/decide-part-aracena/decide-part-aracena
cd decide-part-aracena/

#Instalar las dependencias del proyecto
pip install -r requirements.txt

#Crear la base de datos y el usuario de postgress
sudo -su postgres
psql -c "create user decide with password 'complexpassword'"
psql -c "create database decidedb owner decide"

#Salir de los entornos
exit
deactivate
```

Para probar el funcionamiento del proyecto por primera vez se siguen los siguientes pasos:
```
#Desde el directorio base del repositorio
cd decide/

#Creamos un superusuario (seguimos las instrucciones del prompt)
./manage.py createsuperuser

#Hacemos las migraciones
./manage.py makemigrations
./manage.py migrate

#Iniciamos la aplicación
./manage.py runserver

#Parar el servidor
Ctrl + C

```

Para probar la ejecución de test:
```
#Para ejecutar todo el conjunto de test
./manage.py test

#Para ejecutar solo los de un módulo
./manage.py test <el modulo>
```
## Ejercicio de propuesta de cambio
Una vez decidido que el incremento a desarrollar es inicio de sesión con redes sociales, creamos la issue correspondiente, poniendo las el titulo, comentario, etiquetas, el milestone en el que se pretende realizar y el estado en progreso.

A continuación, cambiamos el estado de nuestra incidencia a "In progress", abrimos nuestro entorno de desarrollo y comenzamos a buscar una solución a nuestra Issue. Para empezar, vamos a crear un archivo “secret_settings.py” y lo vamos a añadir a .gitignore. En este archivo vamos a añadir varias variables que van a contener los client_ID y los secrets de nuestras API con las cuales vamos a iniciar sesión. 

![image](https://user-images.githubusercontent.com/80246352/208316945-58701099-dc8f-4154-97e2-63fd511cfff1.png)

y después pondremos la variable que contendrá la configuración e información de los proveedores que vamos a usar para el inicio de sesión. 

![image](https://user-images.githubusercontent.com/80246352/208316954-0cba4f38-829f-421a-9b7f-c74dce56c3cf.png)

![image](https://user-images.githubusercontent.com/80246352/208317011-afa5fed6-b13a-4c74-898c-a87b1462a8cf.png)

Después, añadiremos a decide-part-aracena/decide/authentication/urls.py “path('loginuser/', include('allauth.urls')),” en urlpatterns. También, modificaremos el html decide-part-aracena/decide/authentication/templates/authentication/login.html y añadiremos 

![image](https://user-images.githubusercontent.com/80246352/208317035-94f373be-1e12-4fc9-b3e8-6c766852b417.png)

Además añadiremos en la carpeta templates una carpeta llamada “socialaccount”. Esta carpeta añadiremos los html de ejemplo de allauth ya que queremos modificarlos y adecuarlos a nuestra página. En el caso de provider_list.html, la modificaremos para obtener el siguiente resultado: 

![image](https://user-images.githubusercontent.com/80246352/208317054-ec891a10-c1f1-4e5f-b1a9-c4dbf1c47f6b.png)

Además modificaremos el settings.py de decide para añadir: 

![image](https://user-images.githubusercontent.com/80246352/208317112-28b686fa-6e09-42a5-a1f9-db2785bb0f62.png)

![image](https://user-images.githubusercontent.com/80246352/208317122-f769e039-760d-43f1-9ddd-5f0c77051b83.png)

modificaremos: 

![image](https://user-images.githubusercontent.com/80246352/208317136-8aa54dbc-c83e-47fd-a0d2-85d199b4c52f.png)

y añadiremos a las templates 'django.template.context_processors.request' y 'DIRS': [os.path.join(BASE_DIR, 'authentication','templates')],. Además de añadir: 
```
SITE_ID = 1
SOCIALACCOUNT_LOGIN_ON_GET =False
LOGIN_REDIRECT_URL = '/base/'
# Login url
LOGIN_URL = '/authentication/loginuser'
```
Finalmente crearemos las apis, las configuraremos y añadiremos los secretos a secrets_settings.py

Ahora es el momento de probar la funcionalidad, seguiremos los pasos que sean necesarios y comprobaremos que todo funciona tal y como se espera. Para probar que se cumplen todos los requisitos, se harán test unitarios y test de vista. En este caso, ya que las APIs solo reciben peticiones de uris específicas y  los test se ejecutan cada vez eligiendo un puerto diferente sería imposible probar que al acceder a la página de inicio de sesión podemos realizar el proceso. La única opción que tendríamos sería la de mockear la respuesta, pero en este caso hemos visto que no tendría mucho sentido seguir esa lógica. Por tanto, hemos escrito test sobre qué pasos se deben seguir para probar estas funcionalidades “a mano” y así, permitir que esta funcionalidad se pueda testear de alguna forma.

A continuación, añadiremos con git add * todos los cambios y haremos un commit siguiendo la plantilla. feat #6: Inicio de sesión con redes sociales. Crearemos una pull request a develop con título “Añadido inicio de sesión con redes sociales” y explicaremos en la descripción los cambios añadidos y cómo hacer uso de esta funcionalidad.

![image](https://user-images.githubusercontent.com/80246352/208318949-3c388297-d60c-4223-babf-99d26cbf5e88.png)

Además comentaríamos cómo hacer uso de la funcionalidad. “Para acceder a estos cambios se debe ir a la página de inicio de sesión y elegir uno de los 3 proveedores, acceder al formulario y pulsar “Continuar” . Después iniciaremos sesión y permitiremos a la página haceros redirect y volveremos a la página de decide habiendo iniciado sesión.”

Seleccionaremos a una persona de nuestro equipo para que revise esta pull request y cambiaremos el estado de la incidencia a "Review". Cuando obtengamos el visto bueno de esta revisión y se pasen todos los checks de GitHub Actions podremos aceptar la pull request. Si esta pull request se acepta, se puede cambiar el estado de la incidencia a "Done", cerraremos la incidencia y la daremos por terminada.


## Conclusiones y trabajo futuro

Este proyecto ha sido el primer paso a nuestro futuro laboral, proyectos con más de 5 personas (en este caso 15), en el que hay que integrarse y trabajar sobre el mismo código  para producir un producto y ser entregado en una fecha con varios seguimientos. Hemos aprendido a mantener un orden, la importancia de dejar claro las plantillas tanto de commits, como de incidencias, así como establecer una gestión de ramas y una gestión de versiones. 

Como todos los proyectos hemos tenido nuestros problemas, personas que seguían las plantillas y se mantenían actualizados con la información de GitHub y personas que quizás estaban más descolgados y se han tenido que integrar en un menor tiempo al esperado. A pesar de esto hemos mantenido una comunicación constante que nos ha ayudado a solucionar todos los problemas. 

Como propuestas sobre mejoras para el año que viene nos gustaría añadir: 
- Interfaz de votación vía Discord.
- Visualización de resultados en Discord.
- Páginas de usuarios (para poder comprobar y/o modificar tus datos).
- Votaciones sin tener que loguearte/registrarte.
- Nuevo rol que pueda crear votaciones y que no tengan control sobre todas las votaciones, únicamente las votaciones que le pertenecen (p.e un profesor quiere hacer una votación para saber quién será el delegado de la clase, este profesor no debería ser admin ya que no debería tener permiso para administrar las votaciones de la aplicación, únicamente las votaciones que le pertenecen).




