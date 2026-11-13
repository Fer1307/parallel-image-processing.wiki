# Resultados y benchmark

Comparación del procesamiento de 10 imágenes BMP de gran formato (más de 2000 px de ancho y alto) con las 4 transformaciones de la Etapa 1 (`inv_hor_color`, `inv_hor_bn`, `inv_ver_color`, `inv_ver_bn`), en versión secuencial y en versión paralela, en tres equipos.

## Metodología

- El programa ejecuta primero la versión secuencial y luego la paralela, y al final imprime el resumen del benchmark.
- **Speedup** = tiempo secuencial / tiempo paralelo.
- **Eficiencia por hilo** = speedup / número de hilos. Con los valores obtenidos, el cociente da 4 en los tres equipos, por lo que la versión paralela usó **4 hilos**.
- ⏳ Número de repeticiones por equipo: una sola corrida por equipo (confirmar).

## Equipos

| Equipo | Sistema / terminal | Procesador | RAM |
|---|---|---|---|
| Equipo 1 | macOS (MacBook Air), terminal zsh en VS Code | M1 | 8 |
| Equipo 2 | Windows, terminal MSYS2 UCRT64 | I7 ultra | 24 |
| Equipo 3 | Windows, PowerShell | i5 13450hx | 16 |

## Resultados

| Métrica | Equipo 1 | Equipo 2 | Equipo 3 |
|---|---|---|---|
| Tiempo secuencial (s) | 262.652 | 274.720 | 257.045 |
| Tiempo paralelo (s) | 95.546 | 115.337 | 99.130 |
| Speedup | 2.75× | 2.38× | 2.59× |
| Eficiencia por hilo | 68.72 % | 59.55 % | 64.83 % |
| Hilos (derivado) | 4 | 4 | 4 |
| Tiempo ahorrado (s) | 167.106 | 159.383 | 157.915 |

## Capturas

**Equipo 1**

![Benchmark equipo 1](img/benchmark-equipo1.jpg)

**Equipo 2**

![Benchmark equipo 2](img/benchmark-equipo2.jpg)

**Equipo 3**

![Benchmark equipo 3](img/benchmark-equipo3.jpg)

## Análisis

- **Mejor equipo:** el Equipo 1 fue el más rápido en paralelo (95.5 s) y obtuvo el mayor speedup (2.75×) y la mayor eficiencia (68.7 %).
- **Peor equipo:** el Equipo 2 fue el más lento en ambas versiones (274.7 s secuencial, 115.3 s paralelo) y tuvo el menor speedup (2.38×).
- **Diferencia en secuencial:** el Equipo 3 fue el más rápido en secuencial (257.0 s), pero en paralelo quedó detrás del Equipo 1. Esto indica que su ganancia al paralelizar fue menor, no que su procesador sea más lento.
- **Speedup lejos del ideal:** con 4 hilos el máximo teórico es 4×. Los tres equipos quedaron entre 2.38× y 2.75×, es decir, entre 59.5 % y 68.7 % de eficiencia.
- **Variación entre equipos:** el speedup varía 0.37× entre el mejor y el peor equipo (2.75× frente a 2.38×).

### Posibles causas de la eficiencia por debajo del 100 %

Estas son hipótesis; no se midieron en este benchmark.

- **Acceso a disco:** cada tarea lee y escribe imágenes de varios MB, y el disco es compartido entre hilos.
- **Ancho de banda de memoria:** las inversiones y la conversión a gris hacen muy poco cálculo por píxel, por lo que el tiempo lo domina el acceso a memoria, que no escala con el número de hilos.
- **Desbalance de carga:** si las tareas se reparten por imagen o por transformación, un hilo puede terminar después que los demás.
- **Núcleos físicos vs. hilos:** si el equipo tiene menos de 4 núcleos físicos libres, los hilos compiten por ellos.

Para comprobarlas, bastaría repetir la prueba con 1, 2, 4 y 8 hilos, o medir por separado el tiempo de lectura/escritura y el de cómputo.
