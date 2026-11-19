# Paralelización con OpenMP

El proyecto utiliza **OpenMP**, una API para C que permite dividir el trabajo entre varios hilos que comparten la misma memoria. La paralelización se realiza **por tareas**: cada hilo ejecuta una transformación distinta sobre la misma imagen al mismo tiempo.

## 1. Configuración de hilos

El número de hilos se define al inicio del programa:

```c
#define NUM_THREADS 8
omp_set_num_threads(NUM_THREADS);
```

En la Etapa 1 se utilizaron **4 hilos** y en la Etapa 2 **8 hilos**, uno por cada transformación. Utilizar más hilos que transformaciones no mejora el rendimiento, ya que los hilos adicionales no tendrían tarea asignada.

## 2. Medición del tiempo

Ambas versiones se miden con `omp_get_wtime()`, que devuelve el tiempo real transcurrido en segundos:

```c
t1 = omp_get_wtime();
// procesamiento
t2 = omp_get_wtime();
tiempo = t2 - t1;
```

Con los tiempos secuencial y paralelo se calculan el speedup y la eficiencia:

$$
\text{Speedup} = \frac{T_{\text{secuencial}}}{T_{\text{paralelo}}}
\qquad
\text{Eficiencia} = \frac{\text{Speedup}}{\text{Número de hilos}} \times 100\%
$$

```c
double speedup = tiempo_secuencial / tiempo_paralelo;
double eficiencia = (speedup / NUM_THREADS) * 100.0;
```

Un speedup igual al número de hilos (eficiencia del 100 %) sería la aceleración ideal.

## 3. Versión secuencial

Las imágenes se procesan una por una y, para cada imagen, las transformaciones se ejecutan una después de otra en un solo hilo:

```c
for (int i = 0; i < NUM_IMAGENES; i++) {
    inv_ver_bn(imagenes[i], ver_bn);
    inv_hor_bn(imagenes[i], hor_bn);
    // ... resto de las transformaciones
}
```

## 4. Etapa 1 — `parallel` + `sections nowait`

En la primera etapa se crea una sola región paralela que contiene el ciclo de imágenes. Dentro del ciclo, las cuatro transformaciones se reparten entre los hilos con `sections`:

```c
#pragma omp parallel
{
    for (int i = 0; i < NUM_IMAGENES; i++) {
        #pragma omp sections nowait
        {
            #pragma omp section
            inv_ver_bn(imagenes[i], out_ver_bn);
            #pragma omp section
            inv_hor_bn(imagenes[i], out_hor_bn);
            #pragma omp section
            inv_ver_color(imagenes[i], out_ver_col);
            #pragma omp section
            inv_hor_color(imagenes[i], out_hor_col);
        }
    }
}
```

**Funcionamiento:**

1. `#pragma omp parallel` crea los 4 hilos una sola vez, al inicio.
2. Todos los hilos recorren el ciclo de imágenes.
3. En cada imagen, `sections` asigna cada `section` (transformación) a un hilo distinto.
4. La cláusula `nowait` elimina la espera al final de las secciones: un hilo que termina su transformación puede avanzar a la siguiente imagen sin esperar a los demás.

Como las cuatro inversiones tienen un costo similar, los hilos se mantienen ocupados la mayor parte del tiempo.

## 5. Etapa 2 — `parallel sections` por imagen

En la segunda etapa, la región paralela se crea dentro del ciclo, una vez por imagen, y reparte las ocho transformaciones entre 8 hilos:

```c
for (int i = 0; i < NUM_IMAGENES; i++) {
    #pragma omp parallel sections
    {
        #pragma omp section
        inv_ver_bn(imagenes[i], ver_bn);
        #pragma omp section
        inv_hor_bn(imagenes[i], hor_bn);
        #pragma omp section
        inv_ver_color(imagenes[i], ver_col);
        #pragma omp section
        inv_hor_color(imagenes[i], hor_col);
        #pragma omp section
        blur_bn(imagenes[i], blur_b, 101);
        #pragma omp section
        blur_color(imagenes[i], blur_c, 101);
        #pragma omp section
        bordes_x(imagenes[i], borde_x);
        #pragma omp section
        bordes_y(imagenes[i], borde_y);
    }
}
```

**Funcionamiento:**

1. Para cada imagen, `#pragma omp parallel sections` crea el equipo de 8 hilos.
2. Cada hilo ejecuta una de las ocho transformaciones.
3. Al final de la región existe una **barrera implícita**: ningún hilo pasa a la siguiente imagen hasta que todos terminan.

## 6. Limitaciones de la implementación

### Desbalance de carga

Las ocho transformaciones de la Etapa 2 no tienen el mismo costo. Las inversiones y la detección de bordes recorren la imagen una o dos veces, mientras que el desenfoque con `kernel_size = 101` realiza alrededor de 200 operaciones por píxel y canal.

Debido a la barrera implícita, el tiempo paralelo de cada imagen queda determinado por la transformación más lenta, mientras los demás hilos permanecen inactivos. Esto explica que la eficiencia de la Etapa 2 sea menor que la de la Etapa 1.

### Lectura repetida de archivos

Cada transformación abre y lee la imagen original por su cuenta. En la Etapa 2, cada imagen de más de 200 MB se lee **ocho veces** de forma simultánea, y la lectura se realiza byte por byte con `fgetc()`. Por ello, parte del tiempo depende del disco y del sistema operativo, no solo del procesador.

### Escalabilidad limitada

El número máximo de hilos útiles es igual al número de transformaciones. Aunque los equipos de prueba cuentan con 16 a 24 hilos lógicos, con esta estrategia solo pueden aprovecharse 8.

## 7. Posibles mejoras

| Mejora | Efecto esperado |
|---|---|
| Leer cada imagen una sola vez y compartirla entre las transformaciones | Reduce la lectura de disco de 8 a 1 por imagen |
| Leer y escribir filas completas con `fread()` y `fwrite()` | Disminuye el costo de E/S frente a `fgetc()` y `fputc()` |
| Paralelizar los ciclos internos con `#pragma omp parallel for` | Reparte cada transformación entre varios hilos por filas y permite usar todos los hilos del procesador |
| Usar `schedule(dynamic)` o tareas (`#pragma omp task`) | Reduce el tiempo de inactividad causado por el desbalance de carga |