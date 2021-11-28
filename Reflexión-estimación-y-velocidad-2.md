# Reflexión de la estimación

Para estimar las historias de usuario a desarrollar durante la iteración 2, se tomó como historia base la historia HU05 - Consultar listado de coleccionistas, a la cual le asignamos 3PHU teniendo en cuenta que tiene tareas tanto de llamado a servicios como de UI.

En el siguiente spreadsheet se puede observar la historia base, sus tareas con estimación y el cálculo de la velocidad: [Cálculo de velocidad](https://docs.google.com/spreadsheets/d/1HibYytz6TKz5NXgSHjMYB3KRB3pz5q3R/edit?usp=sharing&ouid=105856796118415920432&rtpof=true&sd=true)

Teniendo en cuenta lo anterior, se pudo concluir que el equipo podía comprometerse con 15PHU para el sprint. Así, durante la iteración 2 se desarrolló la historia de usuario HU02 y las micro-optimizaciones y mejoras de las historias HU01, HU02, HU03, HUO5 y HU07, en la siguiente tabla se presentan las historias y tareas con su respectiva estimación:

| HU Id | Descripción | Estimación (PHU)|
|:-----:|:-----:|:-----:|
| HU02 | Consultar detalle de un álbum + Micro-optimizaciones y mejoras | 3 |
| HU01-mejoras | Micro-optimizaciones y mejoras de Consultar listado de álbumes | 3 |
| HU03-mejoras | Micro-optimizaciones y mejoras de Consultar listado de artistas | 3 |
| HU05-mejoras | Micro-optimizaciones y mejoras de Consultar listado de coleccionistas | 3 |
| HU07-mejoras | Micro-optimizaciones y mejoras de Crear un álbum | 3 |

Se puede observar que la sumatoria de PHU es 15, así que teniendo que cuenta que la velocidad es de 15PHU, se esperaba que el equipo lograra terminar exitosamente y a tiempo con las historias de usuario. Dicho resultado esperado fue confirmado al terminar el Sprint 2, dado que como equipo finalizamos la implementación de la quinta historia de usuario más las micro-optimizaciones y mejoras de las historias que ya se habían implementado.

No obstante, se subestimó la dificultad y el tiempo a invertir para implementar las micro optimizaciones y realizar el perfilamiento de la aplicación, dado que al no haber realizado nunca un perfilamiento, tuvimos que hacer pruebas al comienzo para entender como funcionaba y planear el orden de las acciones para que se pudiera comparar entre los 3 dispositivos. Sumado a esto, el hecho de hacer el perfilamiento en 3 dispositivos supuso un esfuerzo adicional dado que no todos teníamos dispositivos Android para probar, así que tuvimos que pedir prestados celulares para hacer el perfilamiento antes y después de las micro optimizaciones.


# Gráfica de velocidad

En lo que respecta a la gráfica de velocidad o burndown chart, a continuación se presenta el desarrollo ideal en horas vs el desarrollo actual:

![](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/BurndownChartSprint2.png)

Se puede observar que la mayor parte del desarrollo se dio en el última día del Sprint, mientras que en los primeros días el avance en las historias, aunque se dio, fue bajo. Esto se debe a que se subestimó el tiempo para implementar mejoras y micro-optimizaciones en el código y se dejó para los últimos días. Es por esto que se toma en cuenta para el siguiente Sprint hacer una mejor distribución del tiempo para no acumular todas las historias para los últimos días y tener en cuenta que para los temas nuevos, como lo son perfilamiento y micro-optimizaciones, hay que incluir un poco más de tiempo dentro de la estimación mientras se conoce el tema y las herramientas.

Para finalizar, se listan algunos puntos como retrospectiva para mejorar el siguiente sprint:
1. Distribuir el trabajo durante el Sprint para disminuir el estrés los últimos días y tener un avance frecuente en la implementación de las tareas.
2. Tomar en cuenta en las estimaciones el tiempo de aprendizaje y entendimiento de los temas nuevos.