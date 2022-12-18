# Decide-part-aracena-1
* Grupo 1 
* Curso escolar: 2021/2022
* Asignatura: Evolución y gestión de la configuración

## Miembros del equipo: 

La implicación fué calculada con una votación en secreto de todos los miembros del equipo.

| Miembro | Implicación |
| ------------- | ------------- |
| [Carrasco Nuñez, Alejandro](https://github.com/alecarnun) | 8 |
| [Delgado Sánchez, José María](https://github.com/Josdelsan) | 10 |
| [López Durán, Noelia](https://github.com/lNoelia) | 9.4 |
| [Molina Arregui, Rosa María](https://github.com/rosmolarr) | 9.4 |
| [Nadal García, nombre](https://github.com/Rick3600) | 9.4 |

## Enlaces de interés:
* https://github.com/decide-part-aracena/decide-part-aracena
* http://decide.ddns.net/


### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |
[Carrasco Nuñez, Alejandro](https://github.com/alecarnun) | – | 26| 231| 9| 5 | Votaciones Sí/No, aplicar la Ley D’Hont, múltiples preguntas por votación
[Delgado Sánchez, José María](https://github.com/Josdelsan)  | – | 34| 735| 9 + 2 tests escritos| 12   | Inicio de sesión por email y página de inicio
[López Durán, Noelia](https://github.com/lNoelia) | – | 34|938| 7 + 3 tests escritos| 5 | Inicio de sesión por redes sociales (Facebook, Gmail y Discord)
[Molina Arregui, Rosa María](https://github.com/rosmolarr) | – | 18| 415| 6| 4 | Frontend de administración de usuarios (CRUD)
[Nadal García, Ricardo](https://github.com/Rick3600) | – | 17| 539| 7| 5 | Login, logout y registro de usuario
**TOTAL** | - |129 | 3036| 38 + 5 tests escritos| 31 | -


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

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* [Decide-part-aracena-2](https://github.com/decide-part-aracena/decide-part-aracena): Apartados de la pagina de inicio, panel de administradores
* [Decide-part-aracena-3](https://github.com/decide-part-aracena/decide-part-aracena): Apartados de la pagina de inicio, nuevo tipo de votacion con definicion y administracion de varias preguntas en la misma votación.

## Resumen ejecutivo
El trabajo se ha fundamentado en realizar modificaciones a la aplicación Decide, esta aplicación consiste en un sistema de voto electrónico educativo que implementa un sistema básico de votación electrónica con voto secreto y criptográficamente seguro punto a punto. Su arquitectura es una formada por módulos independientes que permiten no tener que depender de un lenguaje y facilitar el desarrollo de las tareas. 
Gracias a su arquitectura modular y extensible nos ha permitido realizar una serie de modificaciones que han implicado añadir contenido y modificar tres módulos ya existentes, el de Autenticación, el de Votación y el de Base, además de añadir uno nuevo llamado User. 
Nuestro desarrollo se ha realizado en el sistema operativo Linux, algunos lo han realizado en Linux nativo y otros lo han realizado en una máquina virtual. El entorno de desarrollo utilizado por todo el equipo ha sido Visual Studio Code.
Hemos utilizado durante todo el desarrollo la plataforma Github para realizar la gestión de código, la gestión de cambios e incidencias, la automatización de la integración y la automatización de la entrega y el despliegue. 
Hemos sido quince participantes en el proyecto, con tres equipos en total formado por cinco personas cada uno. Los tres equipos han trabajado juntas en el mismo repositorio, haciendo uso de una rama de master en la que se realizaban las releases, una rama develop en la que se iban integrando los distintos participantes del proyecto, y una rama individual para cada uno de los que han trabajado en el proyecto. 
Los cambios realizados por nuestro equipo específicamente han consistido en añadir funcionalidades para los módulos modificados comentados previamente. Específicamente se ha realizado el registro de usuario, el inicio de sesión de usuarios de diferentes maneras, entre las que se encuentran el inicio de sesion clásico, el inicio de sesión mediante redes sociales, siendo posible utilizar las cuentas de Facebook, Gmail y Discord,  y el inicio de sesión por email; también hemos realizado el cierre de sesión, un Frontend de administración de usuarios permitiendo realizar acciones de creación, borrado y edición; y modificaciones en las votaciones ya existentes, introduciendo votaciones de tipo Sí y No, poder aplicar la Ley D’Hont para el recuento y poder realizar múltiples preguntas por votación.  Sumado a estos cambios se han añadido los test correspondientes a estas funcionalidades para garantizar el fácil desarrollo a futuro.


### Conclusiones y trabajo futuro 
Este proyecto ha sido el primer paso a nuestro futuro laboral, proyectos con más de 5 personas (en este caso 15), en el que hay que integrarse y trabajar sobre el mismo código  para producir un producto y ser entregado en una fecha con varios seguimientos. Hemos aprendido a mantener un orden, la importancia de dejar claro las plantillas tanto de commits, como de incidencias, así como establecer una gestión de ramas y una gestión de versiones. 

Como todos los proyectos hemos tenido nuestros problemas, personas que seguían las plantillas y se mantenían actualizados con la información de GitHub y personas que quizás estaban más descolgados y se han tenido que integrar en un menor tiempo al esperado. A pesar de esto hemos mantenido una comunicación constante que nos ha ayudado a solucionar todos los problemas. 

Como propuestas sobre mejoras para el año que viene nos gustaría añadir: 
- Interfaz de votación via Discord.
- Visualización de resultados en Discord.
- Páginas de usuarios (para poder comprobar y/o modificar tus datos).
- Votaciones sin tener que loguearte/registrarte.
- Nuevo rol que pueda crear votaciones y que no tengan control sobre todas las votaciones, únicamente las votaciones que le pertenecen (p.e un profesor quiere hacer una votación para saber quién será el delegado de la clase, este profesor no debería ser admin ya que no debería tener permiso para administrar las votaciones de la aplicación, únicamente las votaciones que le pertenecen).
