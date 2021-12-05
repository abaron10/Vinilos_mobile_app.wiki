A continuación se presenta el resultado de las pruebas E2E realizadas basadas en los escenarios de prueba especificados:

![entrega 1 resultados escenarios prueba](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/escenarios3.png)

Además, se presentan los parámetros usados en las pruebas de reconocimiento:

#### Monkey

Se empezó ejecutando 100 eventos aleatorios:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 100 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey100.png)| [![monkey 100 eventos video](http://img.youtube.com/vi/w_UKnhmHUGU/0.jpg)](https://youtu.be/w_UKnhmHUGU "Vinilos-monkey-100-events")|


Después, se empezó a incrementar por el doble la cantidad de eventos, en esta ocasión 200 eventos:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 200 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey200.png)| [![monkey 200 eventos video](http://img.youtube.com/vi/2Y2bh7C_gb8/0.jpg)](https://youtu.be/2Y2bh7C_gb8 "Vinilos-monkey-200-events")|

Ahora, 400 eventos aleatorios:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 400 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey400.png)| [![monkey 400 eventos video](http://img.youtube.com/vi/GtKI58sWCK0/0.jpg)](https://youtu.be/GtKI58sWCK0 "Vinilos-monkey-400-events")|

A continuación, 800 eventos aleatorios:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 800 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey800.png)| [![monkey 800 eventos video](http://img.youtube.com/vi/23BuT-BZpWc/0.jpg)](https://youtu.be/23BuT-BZpWc "Vinilos-monkey-800-events")|

Después, 1600 eventos aleatorios:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 1600 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey1600.png)| [![monkey 1600 eventos video](http://img.youtube.com/vi/j_CZFdTolUE/0.jpg)](https://youtu.be/j_CZFdTolUE "Vinilos-monkey-1600-events")|

Además, 3200 eventos aleatorios:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 3200 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey3200.png)| [![monkey 3200 eventos video](http://img.youtube.com/vi/ggWHrqbY018/0.jpg)](https://youtu.be/ggWHrqbY018 "Vinilos-monkey-3200-events")|

Finalmente, 6400 eventos aleatorios:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 6400 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey6400.png)| [![monkey 6400 eventos video](http://img.youtube.com/vi/W9otPr40PY0/0.jpg)](https://youtu.be/W9otPr40PY0 "Vinilos-monkey-6400-events")|


Después de ejecutar las pruebas aleatorias, la aplicación se comportó según lo esperado y no se generó ningún crash. Del monkey podemos concluir que en ocasiones se queda atrapado en una sola actividad y vuelve a realizar las mismas acciones una y otra vez sobre la misma pantalla, por lo que llega a un punto en el que no hace sentido seguir haciendo lo mismo sobre la misma actividad. Es por esto que sería bueno agregarle memoria para evitar que se quede atrapado y así pueda continuar explorando diferentes pantallas.


#### TestLab

Para realizar las pruebas se creó una nueva app en la consola de Firebase y se ejecutó el test inicial en el dispositivo por defecto: _Pixel 3, API Level 28_

![init testlab](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/testlab1.png)

La prueba tomó 5 minutos en ejecutarse y descubrió 5 actividades y 69 pantallas:

![robo testlab](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/testlab2.png)

Además, tomo screenshots de las 69 pantallas que encontró:

![screenshots testlab](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/testlab3.png)

Y almacenó el video de la ejecución de la prueba:

![video testlab](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/testlab4.png)

Finalmente, graficó el consumo de recursos de la aplicación a lo largo de la prueba, se puede observar que el consumo de CPU no supera el 30% y la mayor parte de la prueba, es menor al 20%, por lo que se puede concluir que el uso de CPU en nuestra app es óptimo.

![performance testlab](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/testlab5.png)