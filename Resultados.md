# Resultados y benchmark

En este apartado se presentan los resultados obtenidos durante las dos etapas del proyecto de procesamiento de imágenes BMP utilizando OpenMP. Se comparan los tiempos de ejecución secuencial y paralela en tres equipos con diferentes características de hardware.

El objetivo es evaluar la mejora de rendimiento al distribuir el procesamiento entre varios hilos, utilizando métricas como el tiempo de ejecución.

## Metodología

Para evaluar el rendimiento se ejecutaron las transformaciones de imágenes BMP en dos versiones:

- **Secuencial:** las imágenes se procesan una después de otra y, para cada imagen, las transformaciones se ejecutan una tras otra en un solo hilo.
- **Paralela:** las transformaciones de cada imagen se reparten entre varios hilos mediante `sections` de OpenMP, de modo que cada hilo ejecuta una transformación distinta al mismo tiempo. El detalle de cada etapa se describe en la página [Paralelización](Paralelizacion).

Ambas versiones se ejecutan dentro del mismo programa y se miden con `omp_get_wtime()`. A partir de esos tiempos se calculan:

$$
\text{Speedup} = \frac{T_{\text{secuencial}}}{T_{\text{paralelo}}}
\qquad
\text{Eficiencia} = \frac{\text{Speedup}}{\text{Número de hilos}} \times 100\%
$$

## Equipos utilizados

| Equipo | Modelo | Procesador | RAM |
|---|---|---|---|
| Equipo 1 | Acer Predator Helios Neo 16S AI | Intel Core Ultra 9 275HX | 32 GB |
| Equipo 2 | ASUS Vivobook Pro 15 | Intel Core Ultra 7 155H | 24 GB |
| Equipo 3 | ASUS TUF F16 | Intel Core i5-13450HX | 16 GB |

---

## Etapa 1. Procesamiento de cuatro transformaciones

En la primera etapa se implementaron cuatro transformaciones de imágenes BMP:

1. `inv_hor_color`: inversión horizontal a color.
2. `inv_hor_bn`: inversión horizontal en escala de grises.
3. `inv_ver_color`: inversión vertical a color.
4. `inv_ver_bn`: inversión vertical en escala de grises.

Se procesaron 10 imágenes BMP de gran formato, con dimensiones superiores a 2000 píxeles de ancho y alto, generando 40 imágenes transformadas por ejecución.

Para la versión paralela se utilizaron **4 hilos** mediante OpenMP.

### Resultados de la Etapa 1

| Métrica | Core Ultra 9 | Core Ultra 7 | Core i5 |
|---|---:|---:|---:|
| Tiempo secuencial (s) | 262.652 | 274.720 | 257.045 |
| Tiempo paralelo (s) | 95.546 | 115.337 | 99.130 |
| Speedup | 2.75x | 2.38x | 2.59x |
| Eficiencia por hilo | 68.72% | 59.55% | 64.83% |
| Hilos utilizados | 4 | 4 | 4 |
| Tiempo ahorrado (s) | 167.106 | 159.383 | 157.915 |

### Gráfica comparativa de la Etapa 1

![Comparación de tiempos de la Etapa 1](https://github.com/user-attachments/assets/457d2a67-1248-460d-8349-f4599092ed23)

*Figura 1. Comparación de los tiempos de ejecución secuencial y paralela durante la primera etapa.*

### Análisis de la Etapa 1

Los tres equipos presentaron una reducción en los tiempos de ejecución al utilizar OpenMP.

El Intel Core Ultra 9 obtuvo el menor tiempo paralelo, con 95.546 segundos, además de presentar el mayor speedup, de 2.75 veces, y la eficiencia más alta, de 68.72%.

El Intel Core i5 obtuvo un tiempo paralelo de 99.130 segundos, con un speedup de 2.59 veces y una eficiencia de 64.83%.

Por su parte, el Intel Core Ultra 7 registró un tiempo paralelo de 115.337 segundos, con un speedup de 2.38 veces y una eficiencia de 59.55%.

En esta primera etapa, el Intel Core Ultra 9 presentó el mejor rendimiento paralelo entre los tres equipos, tanto en tiempo de ejecución como en aceleración y eficiencia.

---

## Etapa 2. Procesamiento de ocho transformaciones

En la segunda etapa se amplió el programa incorporando cuatro nuevas funciones, hasta alcanzar un total de ocho transformaciones.

**Transformaciones implementadas:**

1. `inv_hor_color`: inversión horizontal a color.
2. `inv_hor_bn`: inversión horizontal en escala de grises.
3. `inv_ver_color`: inversión vertical a color.
4. `inv_ver_bn`: inversión vertical en escala de grises.
5. `blur_color`: desenfoque a color.
6. `blur_bn`: desenfoque en escala de grises.
7. `bordes_x`: detección de bordes en dirección X.
8. `bordes_y`: detección de bordes en dirección Y.

Esta etapa incorpora operaciones de desenfoque y detección de bordes, que requieren cálculos adicionales sobre los píxeles vecinos.

La evaluación se realizó comparando nuevamente las versiones secuencial y paralela. Los valores de eficiencia reportados corresponden a una ejecución con **8 hilos**, uno por transformación.

Las funciones de desenfoque se ejecutaron con `kernel_size = 101`, es decir, cada píxel se promedia con 101 vecinos en el paso horizontal y con 101 en el vertical. Este valor determina en gran medida el tiempo total de la etapa, por lo que debe mantenerse para reproducir los resultados.

### Resultados de la Etapa 2

| Métrica | Core Ultra 9 | Core Ultra 7 | Core i5 |
|---|---:|---:|---:|
| Tiempo secuencial (s) | 358.620 | 1236.329 | 1094.542 |
| Tiempo paralelo (s) | 101.149 | 279.916 | 467.289 |
| Speedup | 3.55x | 4.42x | 2.34x |
| Eficiencia por hilo | 44.32% | 55.21% | 29.28% |
| Hilos  | 8 | 8 | 8 |
| Tiempo ahorrado (s) | 257.471 | 956.413 | 627.253 |

<p align="center">
  <img src="https://github.com/user-attachments/assets/10b8cfd5-61b1-4d50-b669-16b7345b2163" width="1000" alt="Benchmark Etapa 2">
</p>

### Análisis de la Etapa 2

Al incorporar las ocho transformaciones, los tres equipos continuaron presentando una mejora en sus tiempos de ejecución mediante OpenMP.

El Intel Core Ultra 9 obtuvo el menor tiempo paralelo, con 101.149 segundos, frente a 358.620 segundos de ejecución secuencial. Alcanzó un speedup de 3.55 veces y una eficiencia de 44.32%.

El Intel Core Ultra 7 presentó el mayor speedup, con 4.42 veces, y la eficiencia más alta, de 55.21%. Aunque su tiempo paralelo fue mayor que el del Ultra 9, obtuvo el mejor aprovechamiento relativo de los hilos.

Finalmente, el Intel Core i5 registró el mayor tiempo paralelo, con 467.289 segundos, un speedup de 2.34 veces y una eficiencia de 29.28%.

Estos resultados muestran que el equipo con el menor tiempo de ejecución no necesariamente presenta la mayor eficiencia de paralelización.

### Diferencia entre equipos en la ejecución secuencial

En la Etapa 2, la ejecución secuencial del Core Ultra 9 (358.620 s) fue aproximadamente **3.4 veces más rápida** que la del Core Ultra 7 (1236.329 s) y **3 veces más rápida** que la del Core i5 (1094.542 s). En la Etapa 1, en cambio, los tres equipos registraron tiempos secuenciales muy similares (257–275 s).

Una diferencia de este tamaño no se explica solo por la frecuencia del procesador. Los factores más probables son:

- **Sistema operativo:** el Core Ultra 9 ejecutó las pruebas en Ubuntu 26.04, mientras que los otros dos equipos usaron Windows 11. El programa lee y escribe los archivos byte por byte con `fgetc()` y `fputc()`, y el costo de estas operaciones de E/S depende de la implementación de la biblioteca de C y del sistema de archivos de cada sistema operativo.
- **Compilador y opciones de compilación:** si los equipos usaron compiladores distintos o compilaron sin optimización (`-O2`), el tiempo de las funciones de desenfoque, que concentran la mayor parte del cálculo, puede variar considerablemente.
- **Almacenamiento:** las 160 imágenes generadas ocupan alrededor de 35 GB, por lo que la velocidad de escritura del disco influye directamente en el tiempo total.

Para atribuir la diferencia a un factor específico sería necesario repetir las pruebas con el mismo sistema operativo y las mismas opciones de compilación en los tres equipos.
<html>
<body>
<!--StartFragment--><h2><span>Etapa 3. Benchmark con interfaz gráfica</span></h2><h3><span>Metodología</span></h3><p><span>En esta tercera etapa se integró una interfaz gráfica desarrollada con Qt Designer y Python, desde la cual se controló el procesamiento de imágenes BMP mediante las funciones implementadas en C con OpenMP.</span></p><p><span>Se utilizaron las ocho transformaciones disponibles, con un kernel de 101 para las operaciones de desenfoque y una configuración de 8 hilos para la ejecución paralela.</span></p><p><span>Se seleccionó la opción </span><strong><span>Ambas</span></strong><span>, que permite ejecutar las versiones secuencial y paralela sobre las mismas imágenes y obtener los tiempos necesarios para calcular el speedup y la eficiencia.</span></p><h3><span>Resultados de la Etapa 3</span></h3>
Métrica | Core Ultra 9 | Core Ultra 7 | Core i5
-- | -- | -- | --
Tiempo secuencial (s) | 178.081 | 849.846 | 800.464
Tiempo paralelo (s) | 90.396 | 380.346 | 471.268
Speedup | 1.970× | 2.234× | 1.699×
Eficiencia (%) | 24.625 % | 27.930 % | 21.232 %
Hilos | 8 | 8 | 8
Tiempo ahorrado (s) | 87.685 | 469.500 | 329.196

<p><strong><span>[Insertar gráfica comparativa de tiempos paralelos de las Etapas 2 y 3]</span></strong></p><h3><span>Análisis comparativo</span></h3><p><span>Al comparar los tiempos paralelos registrados, se observa que el Intel Core Ultra 9 presentó un tiempo menor en la Etapa 3, pasando de 101.149 a 90.396 segundos.</span></p><p><span>En cambio, el Intel Core Ultra 7 registró un aumento de 279.916 a 380.346 segundos, mientras que el Core i5 presentó una diferencia menor, pasando de 467.289 a 471.268 segundos.</span></p><p><span>Sin embargo, estas diferencias no pueden atribuirse únicamente a la incorporación de la interfaz gráfica, ya que también pueden intervenir factores como el tamaño y número de imágenes procesadas, el kernel utilizado y las condiciones de ejecución de cada equipo.</span></p><p><span>Por lo tanto, la comparación permite observar las diferencias entre los resultados registrados, pero no representa por sí sola una medición aislada del costo de utilizar la interfaz.</span></p><h3><span>Conclusión</span></h3><p><span>La tercera etapa permitió integrar las funciones de procesamiento en una aplicación gráfica que facilita la selección de imágenes, transformaciones y parámetros de ejecución.</span></p><p><span>Los resultados demostraron que el procesamiento paralelo continuó ofreciendo menores tiempos que el secuencial en los tres equipos.</span></p><p><span>Además, la incorporación de la interfaz facilitó la visualización de los resultados y el seguimiento de la ejecución, sin necesidad de modificar directamente el código para seleccionar las opciones de procesamiento.</span></p><!--EndFragment-->
</body>
</html>

## Etapa 3. Benchmark con interfaz gráfica

### Metodología

En esta tercera etapa se integró una interfaz gráfica desarrollada con Qt Designer y Python, desde la cual se controló el procesamiento de imágenes BMP mediante las funciones implementadas en C con OpenMP.

Se utilizaron las ocho transformaciones disponibles, con un kernel de 101 para las operaciones de desenfoque y una configuración de 8 hilos para la ejecución paralela.

Se seleccionó la opción **Ambas**, que permite ejecutar las versiones secuencial y paralela sobre las imágenes seleccionadas, obteniendo los tiempos necesarios para calcular el speedup y la eficiencia.

Las métricas se calcularon mediante las siguientes fórmulas:

- **Speedup:** Tiempo secuencial / Tiempo paralelo.
- **Eficiencia:** (Speedup / Número de hilos) × 100.
- **Tiempo ahorrado:** Tiempo secuencial − Tiempo paralelo.

### Resultados de la Etapa 3

| Métrica | Core Ultra 9 | Core Ultra 7 | Core i5 |
|---|---:|---:|---:|
| Tiempo secuencial (s) | 178.081 | 849.846 | 800.464 |
| Tiempo paralelo (s) | 90.396 | 380.346 | 471.268 |
| Speedup | 1.970x | 2.234x | 1.699x |
| Eficiencia (%) | 24.625 % | 27.930 % | 21.232 % |
| Hilos | 8 | 8 | 8 |
| Tiempo ahorrado (s) | 87.685 | 469.500 | 329.196 |

### Gráfica comparativa de tiempos

La siguiente gráfica presenta los tiempos de procesamiento secuencial y paralelo obtenidos en los tres equipos durante la tercera etapa.

![Benchmark de la Etapa 3](URL_GRAFICA_ETAPA_3)

### Análisis de la Etapa 3

Los tres equipos presentaron una reducción en sus tiempos de ejecución al utilizar OpenMP.

El **Intel Core Ultra 9** obtuvo el menor tiempo paralelo, con 90.396 segundos, frente a 178.081 segundos en su versión secuencial. Su speedup fue de 1.970x y su eficiencia de 24.625 %.

Por otro lado, el **Intel Core Ultra 7** presentó el mayor speedup, alcanzando 2.234x, así como la mayor eficiencia por hilo, con 27.930 %. Su tiempo de ejecución disminuyó de 849.846 a 380.346 segundos.

El **Intel Core i5** obtuvo un speedup de 1.699x y una eficiencia de 21.232 %, reduciendo su tiempo de ejecución de 800.464 a 471.268 segundos.

Aunque el Core Ultra 9 consiguió los menores tiempos absolutos, el Core Ultra 7 presentó la mayor aceleración relativa al comparar su ejecución secuencial con la paralela.

---

## Comparación entre la Etapa 2 y la Etapa 3

### Procesamiento sin interfaz y con interfaz

Para complementar el análisis, se compararon los resultados de la Etapa 2, donde el procesamiento se ejecutó directamente desde C, con los de la Etapa 3, en la que se integró una interfaz gráfica desarrollada con Python y PyQt5.

El objetivo fue observar las diferencias en los tiempos de ejecución y en el rendimiento paralelo registrado en ambas etapas.

### Comparación de tiempos paralelos

| Procesador | Etapa 2: sin interfaz (s) | Etapa 3: con interfaz (s) | Diferencia (s) |
|---|---:|---:|---:|
| Core Ultra 9 | 101.149 | 90.396 | -10.753 |
| Core Ultra 7 | 279.916 | 380.346 | +100.430 |
| Core i5 | 467.289 | 471.268 | +3.979 |

Una diferencia negativa indica que el tiempo registrado en la Etapa 3 fue menor, mientras que una diferencia positiva indica un aumento.

### Gráfica comparativa: con interfaz y sin interfaz

![Comparación de tiempos paralelos entre las Etapas 2 y 3](URL_GRAFICA_COMPARATIVA)

### Comparación del speedup

| Procesador | Etapa 2 | Etapa 3 |
|---|---:|---:|
| Core Ultra 9 | 3.55x | 1.970x |
| Core Ultra 7 | 4.42x | 2.234x |
| Core i5 | 2.34x | 1.699x |

### Análisis comparativo

Al comparar los tiempos paralelos registrados, se observa que el **Intel Core Ultra 9** presentó un tiempo menor en la Etapa 3, pasando de 101.149 a 90.396 segundos, lo que representa una reducción de 10.753 segundos.

En cambio, el **Intel Core Ultra 7** registró un aumento de 279.916 a 380.346 segundos, mientras que el **Intel Core i5** presentó una diferencia menor, pasando de 467.289 a 471.268 segundos.

Respecto al speedup, los tres equipos presentaron valores inferiores en la Etapa 3 en comparación con la Etapa 2.

Sin embargo, estos cambios no pueden atribuirse únicamente a la incorporación de la interfaz gráfica, ya que también pueden intervenir diferencias en el kernel utilizado, el número y tamaño de las imágenes, las condiciones de ejecución y otros factores relacionados con el hardware.

Por ello, aunque se pueden comparar los resultados registrados, estas mediciones no permiten determinar de manera aislada el impacto de la interfaz sobre el tiempo de procesamiento.

Para evaluar específicamente ese impacto sería necesario ejecutar ambas implementaciones utilizando exactamente las mismas imágenes, transformaciones, kernel, número de hilos y condiciones de prueba.

---

## Conclusión de la Etapa 3

La incorporación de la interfaz gráfica permitió controlar las ocho transformaciones de imágenes BMP desde una aplicación desarrollada con Qt Designer y Python, manteniendo el procesamiento de imágenes en C con OpenMP.

Los resultados mostraron que la ejecución paralela continuó ofreciendo menores tiempos que la secuencial en los tres equipos evaluados.

El Intel Core Ultra 9 presentó el menor tiempo paralelo, mientras que el Intel Core Ultra 7 consiguió el mayor speedup y la mayor eficiencia.

Además, la interfaz facilitó la selección de imágenes, transformaciones, tamaño del kernel, número de hilos y modo de ejecución, así como el seguimiento del procesamiento y la visualización de las imágenes generadas.

Finalmente, la comparación entre las Etapas 2 y 3 permitió identificar diferencias en los tiempos registrados, aunque se requiere mantener condiciones equivalentes para determinar si estas variaciones están relacionadas directamente con la integración de la interfaz.

## Conclusión

Los resultados obtenidos muestran que el uso de OpenMP permitió reducir los tiempos de procesamiento en los tres equipos durante ambas etapas del proyecto.

En la primera etapa se implementaron cuatro transformaciones utilizando cuatro hilos, mientras que en la segunda se amplió el procesamiento a ocho funciones utilizando ocho hilos.

El Intel Core Ultra 9 presentó los menores tiempos de ejecución paralela en ambas etapas. Por otro lado, el Intel Core Ultra 7 alcanzó el mayor speedup y eficiencia durante la segunda etapa.

En general, los resultados permiten observar que el rendimiento de una implementación paralela depende tanto de las características del hardware como de la cantidad de hilos y el tipo de operaciones realizadas.