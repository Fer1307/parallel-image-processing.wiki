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
### Análisis de resultados de la Etapa 2

En esta segunda etapa se observó una reducción en los tiempos de ejecución al utilizar OpenMP en los tres equipos, incluso con la incorporación de las funciones de desenfoque y detección de bordes.

El **Intel Core Ultra 9** obtuvo el menor tiempo paralelo, con 101.149 segundos. Sin embargo, el **Intel Core Ultra 7** presentó el mayor speedup, alcanzando 4.42x y una eficiencia del 55.21 %. Por su parte, el **Intel Core i5** obtuvo un speedup de 2.34x.

Estos resultados muestran que la paralelización de las ocho transformaciones permitió mejorar el rendimiento respecto a la ejecución secuencial, aunque la aceleración fue diferente en cada procesador. Además, las operaciones de desenfoque representaron una carga importante de procesamiento debido al tamaño del kernel utilizado.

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/7d1cca7c-08f2-407b-b926-c1817054b063" width="1000" alt="Benchmark Etapa 2">
</p>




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

<p align="center">
  <img src="https://github.com/user-attachments/assets/d6da882e-0095-4ffc-b4bf-f1c2349919fe" width="1000" alt="Benchmark Etapa 2">
</p>



### Comparación del speedup

| Procesador | Etapa 2 | Etapa 3 |
|---|---:|---:|
| Core Ultra 9 | 3.55x | 1.970x |
| Core Ultra 7 | 4.42x | 2.234x |
| Core i5 | 2.34x | 1.699x |

### Análisis comparativo
Para comparar el rendimiento entre la Etapa 2 y la Etapa 3, se mantuvieron las mismas condiciones de procesamiento: las mismas imágenes BMP, las ocho transformaciones, el mismo tamaño de kernel y una configuración de 8 hilos. La principal diferencia entre ambas etapas fue la incorporación de la interfaz gráfica desarrollada con Python y PyQt5.

Al comparar los tiempos paralelos, el Intel Core Ultra 9 presentó una reducción de 101.149 a 90.396 segundos, equivalente a una mejora aproximada del 10.63 %.

Por otro lado, el Intel Core Ultra 7 registró un aumento de 279.916 a 380.346 segundos, mientras que el Intel Core i5 presentó una diferencia menor, pasando de 467.289 a 471.268 segundos.

Respecto al speedup, los tres equipos obtuvieron valores inferiores en la Etapa 3. El Core Ultra 9 pasó de 3.55x a 1.97x, el Core Ultra 7 de 4.42x a 2.23x y el Core i5 de 2.34x a 1.70x.

Estos resultados muestran que, aun manteniendo los mismos parámetros de procesamiento, los tiempos de ejecución pueden variar entre pruebas. Aunque la incorporación de la interfaz fue el principal cambio entre etapas, no es posible afirmar que sea la única causa de estas diferencias, ya que también pueden influir la carga del sistema, el uso de memoria y otros procesos ejecutándose en segundo plano.

En general, la ejecución paralela continuó siendo más rápida que la secuencial en los tres equipos, y la integración de la interfaz permitió controlar las transformaciones y visualizar sus resultados de manera más sencilla.

---


