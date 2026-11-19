# Resultados y benchmark

En este apartado se presentan los resultados obtenidos durante las dos etapas del proyecto de procesamiento de imágenes BMP utilizando OpenMP. Se comparan los tiempos de ejecución secuencial y paralela en tres equipos con diferentes características de hardware.

El objetivo es evaluar la mejora de rendimiento al distribuir el procesamiento entre varios hilos, utilizando métricas como el tiempo de ejecución, la aceleración (*speedup*) y la eficiencia.

## Metodología

Para evaluar el rendimiento se ejecutaron las transformaciones de imágenes BMP en dos versiones:

- **Secuencial:** las imágenes se procesan una después de otra, sin distribuir el trabajo entre varios hilos.
- **Paralela:** las imágenes se distribuyen entre diferentes hilos mediante OpenMP.

Para comparar los resultados se utilizaron las siguientes métricas:

**Speedup (aceleración):**

\[
S = \frac{T_s}{T_p}
\]

Donde:

- \(T_s\): tiempo de ejecución secuencial.
- \(T_p\): tiempo de ejecución paralela.

**Eficiencia por hilo:**

\[
E = \frac{S}{N}\times100
\]

Donde \(N\) representa el número de hilos utilizados.

**Tiempo ahorrado:**

\[
T_a = T_s-T_p
\]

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

La evaluación se realizó comparando nuevamente las versiones secuencial y paralela. Los valores de eficiencia reportados corresponden a una ejecución con **8 hilos**.

### Resultados de la Etapa 2

| Métrica | Core Ultra 9 | Core Ultra 7 | Core i5 |
|---|---:|---:|---:|
| Tiempo secuencial (s) | 358.620 | 1236.329 | 1094.542 |
| Tiempo paralelo (s) | 101.149 | 279.916 | 467.289 |
| Speedup | 3.55x | 4.42x | 2.34x |
| Eficiencia por hilo | 44.32% | 55.21% | 29.28% |
| Hilos (deducidos) | 8 | 8 | 8 |
| Tiempo ahorrado (s) | 257.471 | 956.413 | 627.253 |

### Análisis de la Etapa 2

Al incorporar las ocho transformaciones, los tres equipos continuaron presentando una mejora en sus tiempos de ejecución mediante OpenMP.

El Intel Core Ultra 9 obtuvo el menor tiempo paralelo, con 101.149 segundos, frente a 358.620 segundos de ejecución secuencial. Alcanzó un speedup de 3.55 veces y una eficiencia de 44.32%.

El Intel Core Ultra 7 presentó el mayor speedup, con 4.42 veces, y la eficiencia más alta, de 55.21%. Aunque su tiempo paralelo fue mayor que el del Ultra 9, obtuvo el mejor aprovechamiento relativo de los hilos.

Finalmente, el Intel Core i5 registró el mayor tiempo paralelo, con 467.289 segundos, un speedup de 2.34 veces y una eficiencia de 29.28%.

Estos resultados muestran que el equipo con el menor tiempo de ejecución no necesariamente presenta la mayor eficiencia de paralelización.

---

## Comparación entre ambas etapas

| Característica | Etapa 1 | Etapa 2 |
|---|---|---|
| Transformaciones | 4 | 8 |
| Tipo de operaciones | Inversiones horizontales y verticales | Inversiones, desenfoques y detección de bordes |
| Hilos | 4 | 8 (deducidos) |
| Mayor speedup | 2.75x (Ultra 9) | 4.42x (Ultra 7) |
| Mayor eficiencia | 68.72% (Ultra 9) | 55.21% (Ultra 7) |
| Menor tiempo paralelo | 95.546 s (Ultra 9) | 101.149 s (Ultra 9) |

### Análisis comparativo

Durante la primera etapa, los tres equipos presentaron eficiencias superiores al 59%, utilizando cuatro hilos para procesar las imágenes.

En la segunda etapa se incorporaron cuatro transformaciones adicionales y los resultados corresponden a ocho hilos. El mayor speedup aumentó de 2.75 a 4.42 veces, aunque la eficiencia máxima disminuyó de 68.72% a 55.21%.

En ambas etapas, el Intel Core Ultra 9 obtuvo el menor tiempo de ejecución paralela.

Sin embargo, en la segunda etapa el Intel Core Ultra 7 presentó la mayor aceleración y eficiencia.

Es importante considerar que ambas etapas tienen diferentes cantidades de operaciones e hilos, por lo que los tiempos absolutos no representan una comparación directa de la eficiencia de los mismos cálculos.

## Conclusión

Los resultados obtenidos muestran que el uso de OpenMP permitió reducir los tiempos de procesamiento en los tres equipos durante ambas etapas del proyecto.

En la primera etapa se implementaron cuatro transformaciones utilizando cuatro hilos, mientras que en la segunda se amplió el procesamiento a ocho funciones.

El Intel Core Ultra 9 presentó los menores tiempos de ejecución paralela en ambas etapas. Por otro lado, el Intel Core Ultra 7 alcanzó el mayor speedup y eficiencia durante la segunda etapa.

En general, los resultados permiten observar que el rendimiento de una implementación paralela depende tanto de las características del hardware como de la cantidad de hilos y el tipo de operaciones realizadas.


