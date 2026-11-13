# Conclusiones

## Etapa 1

- La versión paralela redujo el tiempo de procesamiento de **257–275 s a 96–115 s** en los tres equipos, un speedup de **2.38× a 2.75×** con 4 hilos.
- La eficiencia por hilo quedó entre **59.6 % y 68.7 %**. La paralelización es útil, pero no escala linealmente: no se alcanza el 4× teórico.
- El Equipo 1 obtuvo el mejor resultado (2.75×, 68.7 %) y el Equipo 2 el más bajo (2.38×, 59.6 %). Con los datos disponibles, no se puede atribuir la diferencia a un solo factor; faltan las especificaciones de cada equipo.
- Las transformaciones de la Etapa 1 hacen poco cálculo por píxel, por lo que el rendimiento probablemente esté limitado por memoria y disco más que por el procesador. Esto se debe verificar con mediciones adicionales.
- Las cuatro transformaciones comparten estructura (recorrido del arreglo de píxeles, con la conversión a gris como paso adicional), lo que simplificó su implementación y su paralelización por tarea.

## Siguientes pasos

- Completar las especificaciones de hardware de los tres equipos.
- Repetir la medición varias veces y reportar el promedio y la desviación.
- Medir el tiempo con distinto número de hilos para ver dónde deja de escalar.
- Agregar las 4 transformaciones restantes (desenfoques y detección de bordes) para la revisión del 19 de noviembre, y comparar con 8 transformaciones en paralelo.
- Avanzar la interfaz gráfica hacia el 60 % de elementos funcionales para la revisión del 23 de noviembre.
