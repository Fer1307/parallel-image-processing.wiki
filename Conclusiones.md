# Conclusiones

## Etapa 1

- La versión paralela redujo el tiempo de procesamiento de **257–275 s a 96–115 s** en los tres equipos, un speedup de **2.38× a 2.75×** con 4 hilos.
- La eficiencia por hilo quedó entre **59.6 % y 68.7 %**. La paralelización es útil, pero no escala linealmente: no se alcanza el 4× teórico.
- El Core Ultra 9 obtuvo el mejor resultado (2.75×, 68.7 %) y el Core Ultra 7 el más bajo (2.38×, 59.6 %). Los tiempos secuenciales fueron similares en los tres equipos, por lo que la diferencia se concentra en la ejecución paralela.
- Las transformaciones de la Etapa 1 hacen poco cálculo por píxel, por lo que el rendimiento probablemente esté limitado por memoria y disco más que por el procesador. Esto se debe verificar con mediciones adicionales.
- Las cuatro transformaciones comparten estructura (recorrido del arreglo de píxeles, con la conversión a gris como paso adicional), lo que simplificó su implementación y su paralelización por tarea.

## Etapa 2

- Con ocho transformaciones y 8 hilos, la versión paralela redujo el tiempo de **358–1236 s a 101–467 s**, un speedup de **2.34× a 4.42×**.
- La eficiencia por hilo bajó a un rango de **29.3 % a 55.2 %**. Duplicar los hilos no duplicó la aceleración: las ocho transformaciones tienen costos muy distintos y, en cada imagen, los hilos que terminan primero esperan al más lento.
- El desenfoque con `kernel_size = 101` es la operación más costosa del proyecto. Las inversiones y la detección de bordes terminan mucho antes, por lo que el tiempo paralelo de cada imagen queda determinado principalmente por `blur_color` y `blur_bn`.
- El Core Ultra 9 obtuvo el menor tiempo tanto secuencial como paralelo, mientras que el Core Ultra 7 obtuvo el mayor speedup (4.42×) y la mayor eficiencia (55.2 %). El equipo más rápido no es necesariamente el que mejor aprovecha la paralelización.
- La diferencia en los tiempos secuenciales entre equipos (hasta 3.4×) fue mucho mayor que en la Etapa 1. Las causas más probables son el sistema operativo, las opciones de compilación y la velocidad del almacenamiento; no se puede atribuir a un solo factor sin repetir las pruebas en condiciones iguales.

## Comparación entre etapas

- En ambas etapas la paralelización por tareas con `sections` redujo los tiempos en los tres equipos, pero ninguna alcanzó la aceleración teórica.
- En la Etapa 1, todas las tareas tenían un costo similar y la eficiencia fue mayor. En la Etapa 2, el desbalance entre transformaciones redujo la eficiencia, aunque el speedup absoluto aumentó en dos de los tres equipos.
- Para mejorar la escalabilidad sería conveniente leer cada imagen una sola vez y compartirla entre las transformaciones, y repartir el trabajo pesado (como el desenfoque) entre varios hilos por filas, en lugar de asignar una transformación completa a cada hilo.