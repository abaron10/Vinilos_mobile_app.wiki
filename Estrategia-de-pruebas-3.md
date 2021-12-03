## Aplicación bajo pruebas
### Nombre de la aplicación

Vinilos

### Versión

v.3.0.0

### Descripción

Pese al auge de las plataformas digitales de música como iTunes o Spotify, existe un creciente grupo de personas que prefieren escuchar música en formatos tradicionales como los discos en vinilo. Es por esta razón que se presenta _Vinilos_, una aplicación móvil que proporciona al coleccionista aficionado la posibilidad de compartir sus albumes, artistas y canciones favoritas con usuarios visitantes y otros coleccionnistas.

Por medio de este sistema los usuarios visitantes y los coleccionistas pueden conocer los vinilos disponibles. Por cada uno, la información de los músicos, las canciones y, para los artistas, los premios que el artista ha recibido (si es que tiene alguno).

La información del coleccionista incluye su nombre, información de contacto y sus artistas favoritos. La funcionalidad principal de la aplicación es permitir que un coleccionista pueda registrar los álbumes que tiene.

### Funcionalidades Core

A continuación se presenta el listado inicial con las funcionalidades presentadas por el sistema, este listado pretende plantear una base inicial de los escenarios que serán probados y analizados:

| ID |    Nombre   | Descripción | Sprint |
|:--------------:|:--------------------:|:--------------------:|:--------------------:|
| HU01         | Consultar catálogo de álbumes | Muestra el catálogo de albumes para ver aquellos que están disponibles | Sprint 1 |
| HU02         | Consultar información detallada de un álbum | Muestra la información detallada de un álbum, como lo es su nombre, cover, fecha de publicación, descripción, género y record label | Sprint 2 |
| HU03         | Consultar el listado de artistas | Muestra el listado actual de artistas disponibles en la aplicación | Sprint 1 |
| HU04         | Consultar la información detallada de un artista | Muestra la información detallada de un artista, como lo es su nombre, descripción, imagen y fecha de nacimiento | Sprint 3 |
| HU05         | Consultar listado de coleccionistas | Muestra el listado con los coleccionistas actuales en la aplicación, los cuales pueden crear/agregar nuevos albumes | Sprint 1 |
| HU06         | Consultar la información detallada de coleccionista | Muestra la información básica de un coleccionista para poder identificarlo y conocer más de él/ella | Sprint 3 |
| HU07         | Crear un álbum | Permite agregar un nuevo album al catálogo de albumes disponibles | Sprint 1 |
| HU08         | Asociar tracks con un álbum | Permite agregar una canción nueva a un album disponible en el catálogo de la aplicación | Sprint 3 |

### Diagrama de arquitectura

![](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/componentes_user.png)

![](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/componentes_coll.png)

### Diagrama de contexto

![](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/context.png)

### Modelo de datos

![](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/UML.png?raw=true)

### Modelo de GUI

![](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/GUI.png)

## Contexto de la estrategia de pruebas

### Objetivos
Los objetivos principales del período de pruebas es en primera instancia probar la parte funcional de la aplicación asegurándose que los flujos y funcionalidades principales tengan un correcto funcionamiento dando énfasis a la detección de defectos. A continuación se hace un resumen de los objetivos:
- **OBJ01**:  Ejecutar los flujos principales de la aplicación detallados en el listado de funcionalidades para el Sprint 3, es decir, las funcionalidades HU01, HU02, HU03, HU04, HU05, HU06, HU07 y HU08.
- **OBJ02**: Detectar defectos en las funcionalidades principales de la aplicación Vinilos.
- **OBJ03**: Encontrar y solucionar errores antes de que salgan a producción por medio del uso de pruebas.
- **OBJ04**: Determinar y mejorar el uso de recursos de la aplicación Vinilos.

### Duración de la estrategia de pruebas
La iteración de pruebas se desarrollará en 2 semanas correspondientes al Sprint 3, empezando en la semana del 22 de Noviembre del 2021 al 05 de Diciembre del 2021.

### Presupuesto de pruebas
Para la realización de las pruebas se cuenta con cuatro ingenieros automatizadores semi senior, lo cual equivale alrededor de 2 años de experiencia de cada ingeniero, se contará con la disponibilidad de 8 horas/persona por semana (esta cantidad de horas no tiene en cuenta el tiempo de desarrollo de las funcionalidades).

#### Recursos humanos

##### Listado de personal

| Personal |    Disponibilidad (horas)   | Experiencia |
|:--------------:|:--------------------:|:--------------------:|
| Automatizador 1 |    8   | Semi senior |
| Automatizador 2  |    8   | Semi senior |
| Automatizador 3  |    8   | Semi senior |
| Automatizador 4  |    8   | Semi senior |

Con lo anterior se llega a un total de 32 horas persona disponibles por semana para pruebas que también equivale a 1.920 minutos, 480 por automatizador.

#### Recursos computacionales

El listado de dispositivos con los que se cuentan para la realización de las pruebas se lista a continuación:

##### Hardware

| Nombre |    Disponibilidad (horas)   | SO | RAM (GB)|
|:--------------:|:--------------------:|:---------:|:---------:|
| Máquina 1 |    8   | MacOS | 16 |
| Máquina 2  |    8   | MacOS | 32 |
| Máquina 3  |    8   | MacOS | 32 |
| Máquina 4  |    8   | Windows | 32 |

Además, se usarán dispositivos Android para probar la aplicación móvil

| Nombre |    Disponibilidad (horas)   | Android version | Android API | Tipo de dispositivo | RAM | Marca |
|:--------------:|:--------------------:|:---------:|:---------:|:---------:|:---------:|:---------:|
| Dispositivo 1 |    8   | 11 | 30 | Físico | 8 GB | Oneplus 6T |
| Dispositivo 2  |    8   | 10 | 29 | Físico | 4 GB | Redmi Note 9 |
| Dispositivo 3  |    8   | 11 | 30 | Físico | 4 GB | Galaxy A30s |


En principio se cuenta con la máquina dedicada de cada automatizador, como cada uno esta disponible 8 horas se tiene este tiempo también disponible por máquina. 

Por otro lado se lista los software y servicios disponibles para probar la plataforma.

| Nombre |    Precio   | Tipo | Link |
|:--------------:|:--------------------:|:--------------------:|:--------------------:|
| Espresso |    $0   | E2E Testing | https://developer.android.com/training/testing/espresso |
| ADB |    $0   | Aleatorias/Reconocimiento | https://developer.android.com/studio/command-line/adb |
| Firebase TestLab |    $0   | Aleatorias/Reconocimiento | https://firebase.google.com/docs/test-lab |

#### Recursos Económicos para la contratación de servicios/personal**

Para esta estrategia de pruebas no se cuenta con recursos económicos dedicados para tercerizar tareas ya que se cuenta con testers in-house.

### T.N.T (Técnica, Niveles y Tipos) de pruebas

En la siguiente tabla se presenta las técnicas, niveles y tipos de pruebas que serán utilizados para cumplir con los objetivos propuestos:

| Nivel |  Tipo | Técnica | Objetivo |
|:--------------:|:--------------------:|:--------------------:|:--------------------:|
| Sistema |    Funcionales, caja negra positivas y negativas   | Exploratorias | OBJ01, OBJ02, OBJ03 |
| Sistema |    E2E, Funcionales, caja negra positivas y negativas   | E2E Automatizadas | OBJ01, OBJ02, OBJ03 |
| Aceptación |   Funcionales, caja negra, positivas y negativas   | Manuales | OBJ04 |

- **OBJ01:**  Ejecutar los flujos principales de la aplicación detallados en el listado de funcionalidades para el Sprint 3, es decir, las funcionalidades HU01, HU02, HU03, HU04, HU05, HU06, HU07 y HU08.

Para ejecutar los principales flujos de la aplicación se utiliza pruebas aleatorias, pruebas manuales y E2E automatizadas. De esta forma, se puede probar de diferentes formas que los flujos principales de la aplicación estén funcionando de forma adecuada. Además, se prueban acciones e inputs que normalmente no se le ocurren a los usuarios (monkeys) para probar diferentes perspectivas.

- **OBJ02:** Detectar defectos en las funcionalidades principales de la aplicación administradora.

Para detectar defectos en principio se ejecutan pruebas manuales exploratorias negativas, con el fin de encontrar posibles defectos usando datos inválidos o secuencias de pasos complicadas. Después, se automatizan pruebas E2E usando flujos que puedan fallar, para comprobar si en efecto la aplicación falla o si tiene algún mecanismo de feedback o recuperación. Además, a estas pruebas se le añaden datos aleatorios, para así probar si diferentes entradas pueden causes fallas en la aplicación. Finalmente, se hacen pruebas exploratorias por medio de monkeys y testlab para probar acciones diferentes que pueden generar fallos.

- **OBJ03:** Encontrar y solucionar errores antes de que salgan a producción por medio del uso de pruebas basadas.

En caso de encontrarse defectos con las pruebas realizadas se reportarán los errores a los desarrolladores para que puedan solucionar los errores antes del release y así ejecutar de nuevo las pruebas validando y verificando su funcionamiento.

- **OBJ04:** Determinar y mejorar el uso de recursos de la aplicación Vinilos.

Para determinar el uso de recursos de la aplicación móvil, se hará perfilamiento usando 3 dispositivos físicos diferentes, de esta forma se puede saber el uso de memoria, cpu, entre otros. Con base en eso, se harán micro-optimizaciones para mejorar el consumo de recursos.

### Distribución de esfuerzo

Para la distribución de esfuerzo se planea utilizar como patrón la pirámide de automatización contemplando para esta estrategia la realización de pruebas manuales y pruebas de extremo a extremo.

Las siguientes tablas presentan la distribución de tareas que desarrollará cada automatizador durante cada semana, especificando las horas invertidas:

##### Semana 1
| Tarea |  Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4|
|:--------------:|:--------------------:|:--------------------:|:--------------------:|:--------------------:|
| Planeación | 1 | 1 | 1 | 1|
| Elaboración de estrategia de pruebas | 2 | 2 | 2 | 2 |
| Desarrollo de 6ta, 7ma, 8 funcionalidad | 0 | 5 | 5 | 5 |
| Inicio desarrollo mejoras de accesibilidad | 5 | 0 | 0 | 0 |

##### Semana 2
| Tarea |  Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4|
|:--------------:|:--------------------:|:--------------------:|:--------------------:|:--------------------:|
| Finalización desarrollo mejoras de accesibilidad | 3 | 3 | 3 | 3 |
| Elaboración de perfilamiento en diferentes dispositivos | 1 | 1 | 1 | 1 |
| Ejecución pruebas de reconocimiento | 2 | 2 | 2 | 2 |
| Análisis y documentación de resultados | 1 | 1 | 1 | 1|
| Cierre de Sprint y retrospectiva | 1 | 1 | 1 | 1|

### Análisis de desempeño

Para cumplir el objetivo OBJ4, el cual está relacionado con el perfilamiento y mejora de usos de recursos de la aplicación, se usó el Profiler que ofrece Android Studio. Dicha herramienta permite monitorear el uso de CPU, Memoria, Energía y Red a medida que se va navegando en la app. Es por esto que se encendió el profiler y se realizaron las acciones de las 5 historias de usuario en cada uno de los dispositivos físicos mencionados anteriormente. Esto se realizó en dos momentos, la primera vez para identificar consumo de recursos y puntos de mejora y la segunda vez, después de implementar las micro optimizaciones, almacenamiento local y corrutinas, para comparar si el uso de recursos mejoró.

En lo que respecta a la experiencia de usuario mientras se navega la aplicación móvil, se pudo observar un cambio al abrir las secciones de Albums, Artistas y Coleccionistas, dado que antes salía una animación de _loading_ y tardaba entre 2 y 3 segundos en cargar los listados. Sin embargo, luego de aplicar micro optimizaciones e implementar almacenamiento local, se pudo observar que el tiempo en cargar los listados de Albums, Artistas y Coleccionistas se redujo bastante, al punto que la animación de _loading_ es visible por menos de un segundo. Para manejar el escenario de cuando se crea un nuevo álbum y evitar que se siga consultando el caché (dado que el nuevo álbum no va a estar ahí),  el caché se limpia luego de que se crea un álbum, para que así se consulte el servicio en backend y el listado de álbumes esté actualizado.

Por otra parte, para ver más detalles del uso de CPU, Memoria, Energía y Red, se puede observar el perfilamiento en los 3 dispositivos y las mejoras implementadas en el documento de [perfilamiento y micro-optimizaciones](https://uniandes-my.sharepoint.com/:w:/g/personal/wr_ravelo_uniandes_edu_co/EUpLix5SpvtJnSohrtyesW4BlBqVCiYJDLyZPfZYcD54tw?e=NKcbeN)

### Revisión de accesibilidad

Con el propósito de mejorar la accesibilidad y usabilidad para usuarios con alguna discapacidad realizaremos una revisión de accesibilidad de la aplicación utilizando dos diferentes herramientas. La primera será el Linter de Android Studio el cual usaremos para realizar un análisis estático del código XML para que nos proporcione información de cuales atributos no son del todo accesibles y si es posible por medio de campos como content description mejorar su descripción. Por otro utilizaremos la aplicación llamada Accesibility Scanner de Google para Android, para hacer una grabación de todas las pantallas de la app y así recibir sugerencias de mejoras de accesibilidad tanto para campos como colores y contrastes de la aplicación. Finalmente, los desarrolladores realizaran ajustes para todas estas sugerencias.

Por otra parte, para ver más detalles del los resultados recibidos al realizar estos procedimientos descritos es posible revisar el documento [Accesibilidad](https://github.com/abaron10/MISW4203_mobile_app/blob/master/reportes/Accesibilidad.pdf)

