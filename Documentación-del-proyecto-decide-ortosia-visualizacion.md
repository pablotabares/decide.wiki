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
* [Repositorio del código](https://github.com/pablotabares/decide/tree/ortosia-visualizacion)
* [Sistema desplegado](https://decide-ortosia-visualizacion.herokuapp.com/admin/) (**Usuario:** decide, **contraseña:** decidedecide)

***
### 1. Resumen
En este proyecto hemos trabajado sobre el módulo de **visualización **de la aplicación **Decide**. Esta aplicación es un sistema de votos online hecha para que los alumnos de la asignatura trabajemos sobre ella con el objetivo de incrementarla y aprender a trabajar sobre un código heredado. El módulo de visualización es la parte final de la votación, donde se ven los resultados obtenidos. 

El objetivo principal del proyecto es hacer que esa vista sea bonita y agradable visualmente, y que contenga algunos datos adicionales a los resultados de la votación, ya que en el proyecto original es una vista muy simple, sin colores que sirvan de guía o ayuda y con datos pobres y poco visuales de la votación. 

En nuestro equipo hemos decidido solventar este problema añadiendo funcionalidades nuevas, como gráficas de resultados, tablas, datos de participación, así como un nuevo diseño de la propia vista, de modo que ahora, de un solo vistazo, se obtiene mucha más información de la votación realizada, desde los resultados de la misma hasta la gente que ha participado. 

Como conclusiones, el grupo ha aprendido a trabajar junto a otros equipo que desarrollan otros módulos de la aplicación, usando un repositorio compartido. También a leer e interpretar documentación hecha por trabajadores externos a la **ETSII**.
### 2. Introducción y contexto
Como se ha dicho en el resumen, hemos trabajado sobre el módulo de visualización de Decide. Decide es una plataforma de votación online desarrollada por **Wadobo **para los alumnos de la asignatura **EGC**. El módulo de visualización tiene una sola funcionalidad: mostrar los resultados de la votación una vez terminada y, aparte, nosotros hemos añadido otras funcionalidades, como datos de participación. Este proyecto está subido en **GitHub**, en un repositorio de Wadobo, del que la ETSII tiene un _fork_ a un repositorio propio. Desde ese repositorio de la ETSII, nuestro grupo ha hecho otro _fork_ para trabajar sobre él, algo que veremos más detalladamente en el punto 8. Existen distintos grupos de Decide, dependiendo del horario de clase. Nosotros estamos en el grupo **Decide-Ortosia**. Ese grupo se divide en tantos subgrupos como módulos del sistema haya, y nosotros somos el subgrupo de visualización, llamándonos por lo tanto **Decide-Ortosia-Visualizacion**.
### 3. Descripción del sistema

### 4. Planificación del proyecto

### 5. Entorno de desarrollo

### 6.  Gestión de incidencias 
La gestión de Incidencias se ha implementado usando GitHub y su sistema de _Issues_. Por cada incidencia del proyecto se crea una _Issue_ nueva, estas llevan un formato concreto que consiste en _**“nombredelarama-titulo de la Issue”**_, tanto la rama como el titulo deben estar en inglés, a continuación de esto se añadirá un comentario descriptivo sobre de que trata esa Issue, por ejemplo, en el siguiente [enlace](https://github.com/pablotabares/decide/issues/44) se muestra un ejemplo de una _Issue _realizada por uno de los miembros del equipo de visualización.

Las Issues llevan asignadas automáticamente un numero identificativo generado por github. El número identificativo servirá para asociar la _Issue_ a un commit determinado.  Además, llevan asignados uno o varios usuarios de github que sean participantes del proyecto para el desarrollo de la solución de la _Issue_, algunas etiquetas que pueden servir para identificar de qué se trata, como  **Visualizer**, que indica que esa _Issue_ pertenece al grupo Visualizer, **Bug**, que indica que la _Issue_ soluciona un bug, **Enhancement**, que indica que la _Issue_ crea un incremento funcional sobre el proyecto, **Priority**, que indica la prioridad de la tarea (**Critical**, **High**, **Medium** y **Low**).

Las Issues que provengan de parte de otro equipo deben estar etiquetadas como **Visualizer**, en caso contrario no se resolverá su petición. Si han incluido la etiqueta, el miembro del equipo que primero se percate de la petición la comunicará al resto de los miembros. Tras llegar a un consenso sobre si es necesario aceptarla o rechazarla, se comunicará la decisión a los miembros del subsistema que ha pedido el cambio y se procederá a su resolución en caso de que se haya aceptado.


### 7. Gestión de depuración

### 8. Gestión del código fuente
Para la gestión de código fuente usamos Git, el uso de la herramienta viene profundamente descrito en su [documentación](https://git-scm.com/doc), por tanto, no se describirá en profundidad como se usa, sino la gestión de código dentro de nuestro subsistema.

Como repositorio general contamos con un [fork](https://github.com/pablotabares/decide) del repositorio de DECIDE de la universidad para todos los miembros de Ortosia. En este repositorio encontramos diferentes ramas, nos ceñiremos a las 2 que pertenecen al subsistema de visualización que son: [ortosia-visualizacion-prepro](https://github.com/pablotabares/decide/tree/ortosia-visualizacion-prepro) y [ortosia-visualizacion](https://github.com/pablotabares/decide/tree/ortosia-visualizacion).

La rama de preprocesado es la rama de desarrollo principal de proyecto, en la misma subirán commits todos los miembros del equipo según se realicen incrementos de funcionalidad importantes, nos hemos limitado a 3 commits por cada incidencia como máximo para no saturar el repositorio y de esta manera no pisar el trabajo de los compañeros.
Cada vez que se consiga una versión estable del proyecto se realizará un [merge](https://github.com/pablotabares/decide/commit/4a658a906b14360344df392fb80f5f0152129373)  con la rama de ortosia-visualizacion, de esta manera siempre habrá un backup donde volver en caso de un error demasiado grave en la rama de postprocesado.

Los commits seguirán un formato similar a las Ias Issues donde tendrán **Visualizer – Commit_Tilte** como titulo y luego una desripcion de lo realizado en el commit asi como la issue a la que pertenece el mismo. En el siguiente [enlace](https://github.com/pablotabares/decide/commit/cfaa75c0f4f9bdaa8a93a8221a5a3a55e6a275a3) vemos un ejemplo de un commit realizado por un miembro de visualización. 


### 9. Gestión de la construcción e integración contínua

### 10. Gestión de liberaciones, despliegue y entregas

### 11. Mapa de herramientas

### 12. Ejercicio de propuesta de cambio

### 13. Conclusiones y trabajo futuro