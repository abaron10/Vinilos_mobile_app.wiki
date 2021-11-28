# Reflexión de la estimación

Para estimar las historias de usuario a desarrollar durante la iteración 1, se tomó como historia base la historia HU05 - Consultar listado de coleccionistas, a la cual le asignamos 3PHU teniendo en cuenta que tiene tareas tanto de llamado a servicios como de UI.

En el siguiente spreadsheet se puede observar la historia base, sus tareas con estimación y el cálculo de la velocidad: [Cálculo de velocidad](https://docs.google.com/spreadsheets/d/1HibYytz6TKz5NXgSHjMYB3KRB3pz5q3R/edit?usp=sharing&ouid=105856796118415920432&rtpof=true&sd=true)

Teniendo en cuenta lo anterior, se pudo concluir que el equipo podía comprometerse con 15PHU para el sprint. Así, durante la iteración 1 se desarrollaron las historias de usuario HU01, HU03, HUO5 y HU07, en la siguiente tabla se presentan las historias con su respectiva estimación:

| HU Id | Descripción | Estimación (PHU)|
|:-----:|:-----:|:-----:|
| HU01 | Consultar catálogo de álbumes | 3 |
| HU03 | Consultar listado de artistas | 3 |
| HU05 | Consultar listado de coleccionistas | 3 |
| HU07 | Crear un álbum | 5 |

Se puede observar que la sumatoria de PHU es 14, así que teniendo que cuenta que la velocidad es de 15PHU, se esperaba que el equipo lograra terminar exitosamente y a tiempo con las historias de usuario. Dicho resultado esperado fue confirmado al terminar el Sprint 1, dado que como equipo finalizamos la implementación de las 4 historias de usuario que habíamos planeado dentro de los tiempos establecidos. 

Además, se confirmó que la historia de creación de un álbum en efecto tenía un esfuerzo mayor dado que había que validar datos ingresados por el usuario y ofrecer feedback para que el usuario pudiera corregir sus errores. Sin embargo, se subestimó el tiempo dedicado a corregir bugs, a entender bien cómo funciona Android y a hacer la configuración necesaria para correr las pruebas E2E, es por esto que para el siguiente Sprint incluiremos el entendimiento de las librerías como parte de la estimación para no afectar los tiempos planeados.

# Gráfica de velocidad

En lo que respecta a la gráfica de velocidad o burndown chart, a continuación se presenta el desarrollo ideal en horas vs el desarrollo actual:

![](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/BurndownChartSprint1.png)

Se puede observar que la mayor parte del desarrollo se dio en los últimos días del Sprint, mientras que en los primeros días el avance en las historias fue bajo. Es por esto que se toma en cuenta para el siguiente Sprint hacer una mejor distribución del tiempo para no acumular todas las historias para los últimos días.

Para finalizar, se listan algunos puntos como retrospectiva para mejorar el siguiente sprint:
1. Distribuir el trabajo durante el Sprint para disminuir el estrés los últimos días y tener un avance frecuente en la implementación de las tareas.
2. Tomar en cuenta en las estimaciones el tiempo de aprendizaje y entendimiento de las librerías y herramientas nuevas.
3. Incluir en las estimaciones el tiempo de debug de errores para no estresarse porque el tiempo se está acabando y hay algún error sin solucionar.