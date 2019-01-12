# decide-ortosia-visualizacion

## Grupo 1

## ID de Ópera: 131

## Miembros del grupo:
* Perejón Linares, Pablo: 5
* Bermudo Bayo, Miguel: 5
* Gil Guerrero, Luis: 5
* Candelario Luna, Luis: 5
* García Sierra, Jesús: 5

## Enlaces de interés:
* [Repositorio del código de la rama principal ortosia-visualizacion](https://github.com/pablotabares/decide/tree/ortosia-visualizacion)
* [Repositorio del código de la rama de preprocesado ortosia-visualizacion-prepro](https://github.com/pablotabares/decide/tree/ortosia-visualizacion-prepro)
* [Sistema desplegado con los cambios de todo el grupo](http://decide-ortosia.herokuapp.com/admin/) (**Usuario:** root, **contraseña:** root1234)
* [Sistema desplegado solo con nuestros cambios](https://ortosia-visualizacion-prepro.herokuapp.com/admin/) (**Usuario:** decide, **contraseña:** decidedecide)

***
### 1. Resumen
En este proyecto hemos trabajado sobre el módulo de **visualización** de la aplicación **Decide**. Esta aplicación es un sistema de votos online hecha para que los alumnos de la asignatura trabajemos sobre ella con el objetivo de incrementarla y aprender a trabajar sobre un código heredado. El módulo de visualización es la parte final de la votación, donde se ven los resultados obtenidos. 

El objetivo principal del proyecto es hacer que esa vista sea bonita y agradable visualmente, y que contenga algunos datos adicionales a los resultados de la votación, ya que en el proyecto original es una vista muy simple, sin colores que sirvan de guía o ayuda y con datos pobres y poco visuales de la votación. 

En nuestro equipo hemos decidido solventar este problema añadiendo funcionalidades nuevas, como gráficas de resultados, tablas, datos de participación, así como un nuevo diseño de la propia vista, de modo que ahora, de un solo vistazo, se obtiene mucha más información de la votación realizada, desde los resultados de la misma hasta la gente que ha participado. 

Como conclusiones, el grupo ha aprendido a trabajar junto a otros equipo que desarrollan otros módulos de la aplicación, usando un repositorio compartido. También a leer e interpretar documentación hecha por trabajadores externos a la **ETSII**.
### 2. Introducción y contexto
Como se ha dicho en el resumen, hemos trabajado sobre el módulo de visualización de Decide. Decide es una plataforma de votación online desarrollada por **Wadobo** para los alumnos de la asignatura **EGC**. El módulo de visualización tiene una sola funcionalidad: mostrar los resultados de la votación una vez terminada y, aparte, nosotros hemos añadido otras funcionalidades, como datos de participación. Este proyecto está subido en **GitHub**, en un repositorio de Wadobo, del que la ETSII tiene un _fork_ a un repositorio propio. Desde ese repositorio de la ETSII, nuestro grupo ha hecho otro _fork_ para trabajar sobre él, algo que veremos más detalladamente en el punto 8. Existen distintos grupos de Decide, dependiendo del horario de clase. Nosotros estamos en el grupo **Decide-Ortosia**. Ese grupo se divide en tantos subgrupos como módulos del sistema haya, y nosotros somos el subgrupo de visualización, llamándonos por lo tanto **Decide-Ortosia-Visualizacion**.
### 3. Descripción del sistema
Como hemos mencionado anteriormente, **Decide** es una aplicación con un sistema de votos online. Arquitectonicamente se divide en distintos módulos el sistema: Autenticación, Censo, Votaciones, Cabina de votación, Almacenamiento de votos, Recuento / MixNet, Post-procesado y Visualización de resultados. Para más información podemos dirigirnos a la documentación oficial sobre **Decide** de [Wadobo](https://github.com/wadobo/decide/blob/master/doc/subsistemas.md).

El subsistema de **Decide** sobre el que hemos trabajado es _Visualización de Resultados_, encargado de mostrar los resultados de la votación y estadísticas así como datos y gráficas sobre la votación. Este módulo está relacionado con _Post-procesado_, encargado de procesar los datos almacenados de las votaciones para que el resultado sea legible.

Los cambios realizados en este subsistema son los siguientes:
* Creación de un método para obtener los datos del censo y las votaciones en la página de visualización. Para ello se ha modificado _views.py_ añadiendo el método _get_context_data_.
* Se ha implementado [Bootstrap](https://getbootstrap.com/) para mejorar el aspecto visual de la página de resultados.
* Introducción de una tabla de resultados sobre el censo y la votación obteniendo los datos que genera el método generado previamente (nombrado en el primer punto).
* Generación de gráficas _Doughnut_ y _Semi-Doughnut_ sobre los resultados de la votación incluyendo un botón para intercalar entre estos dos gráficos.
* Generación de gráficas de _Barras_ y _Polar_ sobre los resultados de la votación.
* Generación de gráfica _Doughnut_ sobre la participación en la votación.


### 4. Planificación del proyecto
La planificación del proyecto ha sido dividida en tres iteraciones, una por cada Milestone.

**Primer Milestone**: implementación de [Bootstrap](https://getbootstrap.com/) y mejora visual del sistema de resultados incluyendo una tabla de resultados. 

Asignado a: Pablo Perejón.

**Segundo Milestone**: creación del método mencionado en el apartado anterior y de las gráficas _Doughnut_ sobre la participación y _Doughnut_ y _Semi-Doughnut_ sobre los resultados. 

Método asignado a: Luis Candelario y Luis Gil.
Gráficas asignadas a: Miguel Bermudo.

**Tercer Milestone**: creación de gráficas _Doughnut_ y _Semi-Doughnut_ sobre los resultados y un botón que las haga dinámicas e intercambiables. Además, una batería de pruebas del método mencionado previamente.

Asignado a: Jesús García Sierra.

### 5. Entorno de desarrollo
En el entorno de desarrollo del equipo hemos utilizado [Visual Studio](https://code.visualstudio.com/Download) (instalado como un archivo _.exe_) montado sobre el sistema operativo [Ubuntu](https://www.ubuntu.com/). El lenguaje de programación que hemos utilizado es **Python 3.6.6** (para instalarlo tendremos que ejecutar el comando _sudo apt-get install python3.6_ desde la terminal de **Ubuntu**). 
### 6.  Gestión de incidencias 
La gestión de Incidencias se ha implementado usando GitHub y su sistema de _Issues_. Por cada incidencia del proyecto se crea una _Issue_ nueva, estas llevan un formato concreto que consiste en _**“nombredelarama-titulo de la Issue”**_, tanto la rama como el titulo deben estar en inglés, a continuación de esto se añadirá un comentario descriptivo sobre de que trata esa Issue, por ejemplo, en el siguiente [enlace](https://github.com/pablotabares/decide/issues/44) se muestra un ejemplo de una _Issue _realizada por uno de los miembros del equipo de visualización.

Las Issues llevan asignadas automáticamente un numero identificativo generado por github. El número identificativo servirá para asociar la _Issue_ a un commit determinado.  Además, llevan asignados uno o varios usuarios de github que sean participantes del proyecto para el desarrollo de la solución de la _Issue_, algunas etiquetas que pueden servir para identificar de qué se trata, como  **Visualizer**, que indica que esa _Issue_ pertenece al grupo Visualizer, **Bug**, que indica que la _Issue_ soluciona un bug, **Enhancement**, que indica que la _Issue_ crea un incremento funcional sobre el proyecto, **Priority**, que indica la prioridad de la tarea (**Critical**, **High**, **Medium** y **Low**).

Las Issues que provengan de parte de otro equipo deben estar etiquetadas como **Visualizer**, en caso contrario no se resolverá su petición. Si han incluido la etiqueta, el miembro del equipo que primero se percate de la petición la comunicará al resto de los miembros. Tras llegar a un consenso sobre si es necesario aceptarla o rechazarla, se comunicará la decisión a los miembros del subsistema que ha pedido el cambio y se procederá a su resolución en caso de que se haya aceptado.

### 7. Gestión de depuración
En cuanto a la gestión de depuración que se ha seguido en el proyecto, cuando un error es detectado, se abre una issue en la columna **To do** del [tablero Kanban del equipo](https://github.com/pablotabares/decide/projects/3) con al menos las etiquetas **Visualizer** (al igual que con todas las issues creadas en nuestra rama) y la etiqueta **bug** para poder ser correctamente identificada. 

Una vez creada, el miembro del grupo que ha identificado y creado esta incidencia realizará los cambios en el código que estime oportunos para solventarla. Para ello, se realizarán los commits necesarios relacionados con dicha incidencia hasta que consiga resolverla. Durante todo este proceso podrán realizarse comentarios sobre la misma para describir el proceso y permanecerá en la columna **In progress** hasta que se solucione el error. Una vez solventado, pasará a la columna **Done** finalizando así el proceso de depuración. 

A continuación, se muestra un ejemplo de la traza descrita anteriormente que ha seguido una [issue](https://github.com/pablotabares/decide/issues/35) relacionada con la gestión de depuración.

### 8. Gestión del código fuente
Para la gestión de código fuente usamos Git, el uso de la herramienta viene profundamente descrito en su [documentación](https://git-scm.com/doc), por tanto, no se describirá en profundidad como se usa, sino la gestión de código dentro de nuestro subsistema.

Como repositorio general contamos con un [fork](https://github.com/pablotabares/decide) del repositorio de DECIDE de la universidad para todos los miembros de Ortosia. En este repositorio encontramos diferentes ramas, nos ceñiremos a las 2 que pertenecen al subsistema de visualización que son: [ortosia-visualizacion-prepro](https://github.com/pablotabares/decide/tree/ortosia-visualizacion-prepro) y [ortosia-visualizacion](https://github.com/pablotabares/decide/tree/ortosia-visualizacion).

La rama de preprocesado es la rama de desarrollo principal de proyecto, en la misma subirán commits todos los miembros del equipo según se realicen incrementos de funcionalidad importantes, nos hemos limitado a 3 commits por cada incidencia como máximo para no saturar el repositorio y de esta manera no pisar el trabajo de los compañeros.
Cada vez que se consiga una versión estable del proyecto se realizará un [merge](https://github.com/pablotabares/decide/commit/4a658a906b14360344df392fb80f5f0152129373)  con la rama de ortosia-visualizacion, de esta manera siempre habrá un backup donde volver en caso de un error demasiado grave en la rama de postprocesado.

Los commits seguirán un formato similar a las las Issues donde tendrán **Visualizer – Commit_Tilte** como titulo y luego una desripcion de lo realizado en el commit asi como la issue a la que pertenece el mismo. En el siguiente [enlace](https://github.com/pablotabares/decide/commit/cfaa75c0f4f9bdaa8a93a8221a5a3a55e6a275a3) vemos un ejemplo de un commit realizado por un miembro de visualización. 


### 9. Gestión de la construcción e integración contínua
Para la integración contínua hemos usado la herramienta **Travis**, cuya documentación oficial se encuentra [aquí](https://docs.travis-ci.com/). Mediante esta herramienta, se realiza un proceso en el que se instalan las tecnologías necesarias en un entorno cerrado, y en el cuál se realizan una serie de funciones para comprobar la integridad del código, todo ello especificado en un archivo oculto llamado [_.travis.yml_](https://github.com/pablotabares/decide/blob/ortosia-visualizacion-prepro/.travis.yml).

En nuestra rama [ortosia-visualizacion-prepro](https://github.com/pablotabares/decide/tree/ortosia-visualizacion-prepro), tenemos una configuración de esta herramienta que realiza los siguientes pasos:
* Se especifica el uso del lenguaje **Python 3.6.6**
* Instala las tecnologías necesarias, como frameworks o bases de datos desde el archivo _requirements.txt_
* Accede a la carpeta de Docker y hace un _docker-compose up -d_, lo cuál monta las tres imágenes de Docker de decide (web, base de datos y nginx) mediante lo especificado en el archivo _docker-compose.yml_, y luego lanza las tres imágenes
* Realiza un _docker exec -ti decide_web ./manage.py test_, lo cuál realiza los tests implementados en el código desde la imagen de docker_web
* Por último, se pretendía la implementación con **Heroku**, de manera que al realizarse el Job en Travis sin ningún error, se subiera automáticamente el código a un servidor de Heroku

Esto último no ha sido posible debido a un error del cuál no se ha encontrado una solución óptima. El mensaje de error que nos proporciona Travis es el siguiente: _"Invalid credentials provided"_. Es debido a que no acepta el _api_key_ encriptado ya que no lo reconoce como válido.

A la hora de probar Travis es necesario hacer un _push_ para que se ejecute. Por ello, el miembro del grupo **Pablo Perejón Linares**, encargado de realizar esta configuración, tiene una serie de _commits_ asociados haciendo pequeñas modificaciones, tanto en el archivo [_.travis.yml._](https://github.com/pablotabares/decide/blob/ortosia-visualizacion-prepro/.travis.yml) como en el archivo [_Dockerfile_](https://github.com/pablotabares/decide/blob/ortosia-visualizacion-prepro/docker/Dockerfile), siendo conscientes de que quizás estas no sean las mejores prácticas.

Por otro lado, en la rama [ortosia-visualizacion](https://github.com/pablotabares/decide/tree/ortosia-visualizacion) se ha implementado todo el código realizado por el resto de los subsistemas, _mergeado_ directamente desde la rama [ortosia-prepro](https://github.com/pablotabares/decide/tree/ortosia-prepro). Por lo tanto, en esta rama encontramos otra configuración de Travis donde realizamos algunas acciones adicionales, como un _sonar-scanner_, mediante la herramienta **Sonar**, que verifica la calidad del código, o la subida automática a Heroku mediante una imagen de Docker.


### 10. Gestión de liberaciones, despliegue y entregas

En cuanto a la gestión de liberaciones hemos elegido como licencia de software [GNU Project](https://www.gnu.org/licenses/copyleft.en.html), es decir, Copy Left. Creado por Richard Stallman, mediante CopyLeft se les da la libertad y control a los a los usuarios en sus sistemas siempre y cuando colaboren en el desarrollo del software. Los usuarios son libres de ejecutar el software, compartirlo, estudiarlo y modificarlo, manteniendolo siempre como software libre. Todos los usuarios tienen los mismo derechos.

Para el despliegue hemos utilizado [Heroku](https://www.heroku.com/). Heroku es una _plataforma como servicio_ de computación en la Nube. Heroku nos proporciona de manera gratuita los servidores (y su mantenimiento) para desplegar nuestra aplicación. La comunicación con heroku se hace desde el propio terminal. Tras crear nuestra aplicación de heroku, siguiendo estos [pasos](https://devcenter.heroku.com/articles/getting-started-with-python) para nuestro usuario enviamos el código haciendo un git push.

Las entregas las hemos ido realizando de forma escalada. Tenemos tres ramas, la rama ortosia-visualizacion-prepro es la rama que utilizamos para trabajar el código, en esta rama hemos ido probando las modificaciones y nuevos métodos desarrollados, cuando uno de los miembros está satisfecho con los resultados obtenidos sube sus cambios a esta rama. Una vez que se ha comprobado que los cambios subidos a esta rama son totalmente funcionales y no contienen errores unimos la rama con ortosia-visualizacion. Esta rama es una versión sin errores la cual utilizaremos tanto para tener una versión correcta de nuestro código cómo para enviar los cambios a la rama principal. Ambas ramas se sometes a una detección de errores utilizando Travis, donde se definen una serie de parámetros y test que comprueban que funcione correctamente como se ha explicado en el punto anterior. La rama principal Master contiene todos los cambios de todos los grupos de trabajo, por lo que para que podamos subir a esta rama nuestros cambios deberemos hacer una pull request al administrador. Una vez nos conceda permiso se subirán los cambios a la rama principal para que esten disponibles para todos los miembros.


### 11. Mapa de herramientas

[Docker](https://www.docker.com/): Docker es un software para la gestión de contenedores, mediante Docker hemos montado una imagen de Decide que incluye todo lo necesario para tener un sistema de votación totalmente funcional. Docker nos permite tener el contenedor aislado para poder trabajar con el.

[Decide](https://github.com/wadobo/decide): Sistema de votación educativo que utilizamos para realizar los distintos procesos de gestión de código que nos enseñan en la asignatura. Necesita de docker para poder lanzar la imagen y Github para poder proporcionar el código a los alumnos mediante un fork.

[Github](https://github.com): Github es una plataforma de repositorio de código online que permite la gestión de código por parte de miles de usuarios. Soporta gestión de versiones, incidencias, tareas y muchas más funcionalidades. Gracias a Github somos capaces de separar el proyecto en ramas en las que trabajar en distintas partes del proyecto. Necesitamos Github para poder obtener el código de Decide y subir las distintas versiones que vamos desarrollando, aplicar las pruebas de Travis y hacer el despliegue de heroku.

[Travis](https://travis-ci.org/): Travis es un servicio de integracion que permite construir y testear software de proyectos alojados en Github, con Travis comprobamos que nuestro código está bien costruido. Lo necesitamos para probar las distintas releases que hagamos de nuestro código antes de hacer un  merge con las demás ramas. Travis necesita de Github para, a través de un repositorio, construir y testear el código.

[Heroku](https://www.heroku.com/): Heroku es una _plataforma como servicio_ de computación en la Nube. Heroku nos proporciona de manera gratuita los servidores (y su mantenimiento) para desplegar nuestra aplicación. Utilizamos Heroku para hacer el despliegue de las versiones que consideremos completas. Necesita de Github para, a través de un repositorio, hacer el despliegue.

[Visual Studio](https://visualstudio.microsoft.com/): Visual Studio es el entorno de desarrollo que utilizamos para trabajar el código de Decide, permite la integración con el repositorio de Github para resaltarnos los conflictos en las versiones de los archivos al hacer un git pull. También se puede asociar una libreria de Python para ayudarnos a programar. Visual Studio es recomendable, pero no estrictamente necesario, para trabajar con Decide y Github.

[Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/): Navegador gratuito mediante el cual nos conectamos a la aplicacion web de Decide. Es necesario para poder realizar las votaciones y comprobar que las modificaciones que hemos relizado en Decide funcionan como esperamos.

### 12. Ejercicio de propuesta de cambio

Como ejercicio sencillo y concreto de propuesta de cambio se pide modificar el subtítulo que aparece actualmente: “The voting has finished! You can see the final results below” por el que aparece a continuación: “The voting is no longer accepting votes, the final results appear below!”

1. Para ello, lo primero que debemos de hacer es crear una issue en la columna **To do** del tablero de [ortosia-visualización](https://github.com/pablotabares/decide/projects/3) con el formato establecido en el apartado **Gestión de incidencias**. Una vez creada y auto-asignada la issue, accederemos al directorio donde tengamos alojado el proyecto, abriremos la línea de comandos de **Ubuntu** e introduciremos el comando _git branch_ que nos mostrará la rama en la que nos encontramos. Para hacer el cambio requerido necesitaremos estar en la rama [ortosia-visualizacion-prepro](https://github.com/pablotabares/decide/tree/ortosia-visualizacion-prepro) por lo que a continuación cambiaremos de rama si es necesario mediante el comando de git: _git checkout ortosia-visualizacion-prepro_. Una vez aquí, introduciremos el comando _git pull_ para actualizar nuestro proyecto local. Como estamos realizando el cambio, moveremos la issue hacia la columna **In progress** del tablero.

2. Tras esto, utilizaremos la herramienta **Visual Studio Code** para poder modificar el código requerido. Para ello, necesitamos acceder a _visualizer.html_ donde está alojado el subtítulo que deseamos modificar. Este podemos encontrarlo rápidamente en la cabecera del archivo accediendo a la ruta _decide/decide/decide/visualizer/templates/visualizer/visualizer.html_. Una vez localizado, lo sustituiremos por el requerido y guardaremos. Tras esto, será necesario probar que los cambios se han realizado correctamente. Para ello utilizaremos el comando _./manage.py runserver_ deteniendo el servidor si fuera necesario previamente con el comando _sudo service docker stop_. 

3. Una vez iniciado el servidor accederemos al enlace _localhost:8000/visualizer/id_ para comprobar que dicho cambio se ha realizado satisfactoriamente. Tras haber comprobado el cambio necesitaremos realizar un commit con el formato descrito en el apartado Gestión del código fuente al repositorio local mediante el comando _git commit -a_ y posteriormente el comando _git push_ finalizando así el proceso.

Finalmente comprobaremos que se ha introducido el cambio en nuestra rama de **Github**, procederemos a cerrar la issue la cual aparecerá en la columna **Done** terminando así el ejercicio.


### 13. Conclusiones y trabajo futuro

Como conclusión final, podemos destacar que finalmente el grupo ha conseguido los objetivos que pretende la asignatura en los que se contempla el aprendizaje sobre la gestión del despliegue, el uso de git, la gestión de incidencias o la integración continua entre otros. Además, se han conocido numerosas herramientas que en un futuro nos serán de valor sin duda alguna en nuestro ámbito profesional.

Cabe destacar que se han cumplido satisfactoriamente cada uno de los entregables o hitos propuestos incrementando en cada uno de ellos la funcionalidad de nuestro subsistema, en concreto, el de visualización. Este subsistema además nos proporcionó una mejor visión de cómo evoluciona el mismo debido a que son perceptibles visualmente cada uno de los cambios propuestos y realizados. En cuanto a la organización interna del grupo es necesario destacar la buena comunicación, involucración y actitud de cada uno de sus miembros fomentando así un buen clima de trabajo.
Adicionalmente, algunos de los miembros del grupo no se conocían de forma personal previamente lo cual ha supuesto un extra debido a que esta relación profesional podrá volver a darse a la hora de realizar un nuevo proyecto.

En cuanto a los posibles cambios que podrían darse en un futuro en nuestro subsistema podríamos contemplar los siguientes:

* Adición de más datos de participación. Actualmente los datos existentes dados por defecto de cada uno de los votantes son muy escasos por lo que sería interesante incrementar la comunicación con los demás subgrupos para que se añadan campos extra de cada votante tales como género, edad o localización y no tan solo el voto que ha elegido en cuestión. Esto podría ocasionar un amplio número de nuevas representaciones gráficas con los datos comentados anteriormente enriquecimiendo la vista final.

* Gráficas a tiempo real. También sería interesante que en el nuevo proyecto proporcionado a los estudiantes la vista final(_visualizer.html_) pudiese ser visitada correctamente sin que la votación y el recuento de votos final haya finalizado. Esto supondría un gran enriquecimiento, ya que, serían posibles el uso de gráficas a tiempo real que se muestren el estado de la votación en directo para ver su progreso cuando lo deseemos.
