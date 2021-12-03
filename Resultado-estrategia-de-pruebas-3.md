A continuación se presenta el resultado de las pruebas E2E realizadas basadas en los escenarios de prueba especificados:

![entrega 1 resultados escenarios prueba](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/escenarios3.png)

Además, se presentan los parámetros usados en las pruebas de reconocimiento:

#### Monkey

Se empezó ejecutando 100 eventos aleatorios:

| Ejecución terminal | Video ejecución |
|----|----|
|![monkey 100 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey100.png)| [![monkey 100 eventos video](http://img.youtube.com/vi/w_UKnhmHUGU/0.jpg)](https://youtu.be/w_UKnhmHUGU "Vinilos-monkey-100-events")|



Después, se empezó a incrementar por el doble la cantidad de eventos, en esta ocasión 200 eventos:

![monkey 200 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey200.png)
https://youtu.be/2Y2bh7C_gb8

Ahora, 400 eventos aleatorios:

![monkey 400 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey400.png)
https://youtu.be/GtKI58sWCK0

A continuación, 800 eventos aleatorios:

![monkey 800 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey800.png)
https://youtu.be/23BuT-BZpWc

Después, 1600 eventos aleatorios:

![monkey 1600 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey1600.png)
https://youtu.be/j_CZFdTolUE

Además, 3200 eventos aleatorios:

![monkey 3200 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey3200.png)
https://youtu.be/ggWHrqbY018

Finalmente, 6400 eventos aleatorios:

![monkey 6400 eventos](https://github.com/abaron10/MISW4203_mobile_app/blob/master/img/monkey6400.png)
https://youtu.be/W9otPr40PY0

Después de ejecutar las pruebas aleatorias, la aplicación se comportó según lo esperado y no se generó ningún crash. Del monkey podemos concluir que en ocasiones se queda atrapado en una sola actividad y vuelve a realizar las mismas acciones una y otra vez sobre la misma pantalla, por lo que llega a un punto en el que no hace sentido seguir haciendo lo mismo sobre la misma actividad. Es por esto que sería bueno agregarle memoria para evitar que se quede atrapado y así pueda continuar explorando diferentes pantallas.