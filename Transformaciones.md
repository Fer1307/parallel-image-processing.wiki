# Transformaciones de imágenes

El proyecto implementa ocho transformaciones de imágenes BMP utilizando el lenguaje C. Estas funciones permiten realizar inversiones, conversiones a escala de grises, desenfoques y detección de bordes.

Cada función se encarga de leer la imagen original, reservar la memoria necesaria, procesar los píxeles, guardar el resultado y liberar la memoria utilizada.
<img width="1400" height="591" alt="original" src="https://github.com/user-attachments/assets/7df0853e-0b44-4488-aeb0-d4d7bfc21013" />

*Figura 1. Imagen original utilizada como referencia para todas las transformaciones.*

## 1. Lectura de imágenes BMP

Las funciones abren los archivos de entrada con `fopen()` en modo binario (`rb`) y crean los archivos de salida en modo escritura binaria (`wb`).

Posteriormente, leen los primeros 54 bytes correspondientes a la cabecera BMP y los copian al archivo de salida.

A partir de esta cabecera se obtienen características como el ancho, alto, tamaño del archivo y profundidad de color.

También se calcula el **padding**, que corresponde a los bytes de relleno necesarios para que cada fila ocupe un múltiplo de cuatro bytes.

```c
int padding = (4 - ((ancho * 3) % 4)) % 4;
long total_pixeles = ancho * alto;
```

Estas operaciones permiten recorrer los píxeles y conservar la estructura de las imágenes BMP de 24 bits utilizadas en el proyecto.

## 2. Reserva dinámica de memoria

Para almacenar los píxeles se utiliza `malloc()`, una función de la biblioteca `stdlib.h` que permite reservar memoria durante la ejecución del programa.

La cantidad de memoria depende de las dimensiones de la imagen:

$$
N = \text{ancho} \times \text{alto}
$$

### Imágenes a color

Para las inversiones a color se utilizan tres arreglos independientes, uno para cada canal:

```c
unsigned char* arr_in_b =
    (unsigned char*)malloc(total_pixeles * sizeof(unsigned char));
unsigned char* arr_in_g =
    (unsigned char*)malloc(total_pixeles * sizeof(unsigned char));
unsigned char* arr_in_r =
    (unsigned char*)malloc(total_pixeles * sizeof(unsigned char));
```

Cada arreglo almacena los valores correspondientes a uno de los canales B, G o R.

### Imágenes en escala de grises

Para las inversiones en escala de grises se utiliza un solo arreglo:

```c
unsigned char* arr_in_bn =
    (unsigned char*)malloc(total_pixeles * sizeof(unsigned char));
```

Esto permite almacenar únicamente la intensidad de cada píxel, en lugar de mantener tres arreglos de color.

### Liberación de memoria

Al finalizar cada transformación, se utiliza `free()` para liberar la memoria reservada.

```c
free(arr_in_b);
free(arr_in_g);
free(arr_in_r);
```

En las funciones de escala de grises únicamente se libera el arreglo correspondiente.

## 3. Conversión a escala de grises

Las funciones que generan imágenes en escala de grises utilizan una combinación ponderada de los canales rojo, verde y azul.

$$
Y = 0.21R + 0.72G + 0.07B
$$

En el código:

```c
pixel = (unsigned char)(0.21 * r + 0.72 * g + 0.07 * b);
```

El resultado se almacena como un valor de intensidad entre 0 y 255.

Al escribir la imagen, este mismo valor se coloca en los tres canales BGR para producir la representación en escala de grises.

## 4. Inversión horizontal a color — `inv_hor_color`

<img width="1400" height="591" alt="inv_hor_color" src="https://github.com/user-attachments/assets/417a624c-6778-4076-9291-5925c3a79b69" />

*Figura 2. Inversión horizontal a color.*

**Descripción:** refleja la imagen horizontalmente, intercambiando las posiciones izquierda y derecha sin modificar los colores.

**Proceso:**

1. Leer la cabecera y los píxeles de la imagen.

2. Reservar memoria para los canales B, G y R.

3. Almacenar los valores de cada píxel en sus respectivos arreglos.

4. Recorrer cada fila de derecha a izquierda.

5. Escribir los píxeles en el archivo de salida.

6. Liberar la memoria utilizada.

El índice se calcula mediante:

```c
long index = (i * ancho) + x;
```

La inversión se consigue recorriendo `x` desde `ancho - 1` hasta cero.

## 5. Inversión horizontal en escala de grises — `inv_hor_bn`
<img width="1400" height="591" alt="inv_hor_bn" src="https://github.com/user-attachments/assets/037a8c24-ff22-449c-af2f-d275ed1f10fa" />

*Figura 3. Inversión horizontal en escala de grises.*

**Descripción:** invierte horizontalmente la imagen y convierte sus colores a escala de grises.

**Proceso:**

1. Leer la imagen original.

2. Reservar un arreglo para los valores de intensidad.

3. Convertir cada píxel mediante la fórmula de escala de grises.

4. Almacenar los resultados en `arr_in_bn`.

5. Recorrer cada fila de derecha a izquierda.

6. Escribir el valor de intensidad en los tres canales de salida.

7. Liberar la memoria.

Esta función reduce la cantidad de memoria utilizada para almacenar los píxeles porque trabaja con un único arreglo de intensidades.

## 6. Inversión vertical a color — `inv_ver_color`
<img width="1400" height="591" alt="inv_ver_color" src="https://github.com/user-attachments/assets/4d40af7c-78ee-4753-94d4-3a9fadba2c07" />

*Figura 4. Resultado de inv_ver_color.*

**Descripción:** escribe los píxeles recorriendo las filas desde la última hasta la primera. En la implementación actual también recorre cada fila de derecha a izquierda, por lo que invierte ambos ejes.

**Proceso:**

1. Leer la imagen.

2. Reservar memoria para los tres canales de color.

3. Almacenar los píxeles originales.

4. Recorrer las filas en orden descendente.

5. Recorrer también las columnas en orden descendente.

6. Escribir los canales BGR.

7. Liberar los arreglos.

El recorrido utilizado es:

```c
for (long i = alto - 1; i >= 0; i--) {
    for (long x = ancho - 1; x >= 0; x--) {
        long index = (i * ancho) + x;
    }
}
```

## 7. Inversión vertical en escala de grises — `inv_ver_bn`
<img width="1400" height="591" alt="inv_ver_bn" src="https://github.com/user-attachments/assets/834d629d-c09e-44c9-9962-f553565c84a6" />

*Figura 5. Resultado de inv_ver_bn.*

**Descripción:** combina la conversión a escala de grises con la inversión de las posiciones de los píxeles. En la implementación actual se invierten tanto las filas como las columnas.

**Proceso:**

1. Leer la imagen BMP.

2. Reservar memoria para un arreglo de intensidades.

3. Convertir cada píxel a escala de grises.

4. Almacenar los valores en `arr_in_bn`.

5. Recorrer las filas y columnas en orden inverso.

6. Escribir las intensidades en los tres canales.

7. Liberar la memoria.

## 8. Desenfoque a color — `blur_color`
<img width="1400" height="591" alt="blur_color" src="https://github.com/user-attachments/assets/407fc6b1-d5bf-430d-8262-1523ae52162b" />

*Figura 6. Desenfoque a color (`kernel_size` = 101).*

**Descripción:** aplica un filtro de promedio para suavizar la imagen, conservando sus tres canales de color.

La función utiliza una convolución separable que divide el desenfoque en dos pasos: horizontal y vertical.

**Reserva de memoria:**

```c
unsigned char** input_rows =
    (unsigned char**)malloc(height * sizeof(unsigned char*));
unsigned char** output_rows =
    (unsigned char**)malloc(height * sizeof(unsigned char*));
unsigned char** temp_rows =
    (unsigned char**)malloc(height * sizeof(unsigned char*));
```

Después, reserva memoria para cada fila, considerando el padding.

**Proceso:**

1. Leer la imagen y reservar los arreglos de filas.

2. Aplicar un promedio horizontal a los canales B, G y R.

3. Guardar los resultados en `temp_rows`.

4. Aplicar un promedio vertical sobre los resultados intermedios.

5. Almacenar los valores en `output_rows`.

6. Escribir la imagen procesada.

7. Liberar todas las filas y los arreglos de apuntadores.

El tamaño de la ventana se controla mediante `kernel_size`, cuyo valor determina cuántos píxeles vecinos participan en el promedio.

La implementación tiene una complejidad temporal aproximada de:

$$
O(W \times H \times K)
$$

Donde `W` es el ancho, `H` la altura y `K` el tamaño de la ventana del filtro.

## 9. Desenfoque en escala de grises — `blur_bn`
<img width="1400" height="591" alt="blur_bn" src="https://github.com/user-attachments/assets/80879bae-cf20-4273-be6e-0dfc0aac955f" />

*Figura 7. Desenfoque en escala de grises (`kernel_size` = 101).*

**Descripción:** aplica el mismo principio de desenfoque separable, pero primero convierte la imagen a escala de grises.

**Proceso:**

1. Leer la imagen y reservar los arreglos de filas.

2. Convertir los píxeles a escala de grises.

3. Aplicar un promedio horizontal utilizando un solo valor de intensidad por píxel.

4. Guardar el resultado en el arreglo temporal.

5. Aplicar el promedio vertical.

6. Escribir la intensidad resultante en los tres canales.

7. Guardar la imagen y liberar la memoria.

Esta implementación reduce el número de operaciones por canal durante el desenfoque, ya que trabaja con intensidades en lugar de calcular promedios independientes para R, G y B.

## 10. Detección de bordes en X — `bordes_x`
<img width="1400" height="591" alt="bordes_x" src="https://github.com/user-attachments/assets/bf8d1cdb-c52d-4004-bc57-9470fd696a2c" />

*Figura 8. Detección de bordes en X.*

**Descripción:** identifica cambios de intensidad entre píxeles ubicados horizontalmente, resaltando principalmente los bordes verticales.

Para procesar la imagen se reservan dos arreglos:

```c
unsigned char* arr_in_bn =
    (unsigned char*)malloc(total_pixeles * sizeof(unsigned char));
unsigned char* arr_out =
    (unsigned char*)malloc(total_pixeles * sizeof(unsigned char));
```

El primero almacena la imagen en escala de grises y el segundo los resultados de la detección de bordes.

**Proceso:**

1. Leer y convertir los píxeles a escala de grises.

2. Recorrer la imagen.

3. Obtener las intensidades de los píxeles izquierdo y derecho.

4. Calcular la diferencia absoluta entre ambos.

5. Dividir el resultado entre dos.

6. Asignar cero a los píxeles de los extremos horizontales.

7. Guardar el resultado y liberar la memoria.

La operación utilizada es:

```c
int diferencia = abs(derecha - izquierda) / 2;
```

## 11. Detección de bordes en Y — `bordes_y`

<img width="1400" height="591" alt="bordes_y" src="https://github.com/user-attachments/assets/246ac523-b410-40e6-822d-ce13a50ba105" />

*Figura 9. Detección de bordes en Y.*

**Descripción:** detecta cambios de intensidad en dirección vertical, resaltando principalmente los bordes horizontales.

Utiliza dos arreglos dinámicos: uno para la imagen en escala de grises y otro para los resultados.

**Proceso:**

1. Leer la imagen y convertirla a escala de grises.

2. Reservar memoria para los arreglos.

3. Recorrer los píxeles.

4. Comparar la intensidad del píxel superior con la del inferior.

5. Calcular la diferencia absoluta y dividir entre dos.

6. Asignar cero a los píxeles de los extremos verticales.

7. Guardar la imagen resultante.

8. Liberar la memoria utilizada.

La operación es:

```c
int diferencia = abs(abajo - arriba) / 2;
```

### Ubicación de los píxeles vecinos

Las imágenes se almacenan en un **arreglo unidimensional**, fila tras fila. La posición de un píxel en la fila `i` y la columna `x` se calcula con:

```c
long index = (i * ancho) + x;
```

Por ejemplo, en una imagen de `ancho = 4` y `alto = 3`, los índices del arreglo quedan distribuidos así:

| | x = 0 | x = 1 | x = 2 | x = 3 |
|---|---|---|---|---|
| **i = 0** | 0 | 1 | 2 | 3 |
| **i = 1** | 4 | 5 | 6 | 7 |
| **i = 2** | 8 | 9 | 10 | 11 |

En este arreglo, los vecinos horizontales están en posiciones contiguas (`index ± 1`). En cambio, los vecinos verticales están separados por una fila completa, es decir, por `ancho` posiciones. Por ello, el código ubica los vecinos de la siguiente manera:

```c
int arriba = arr_in_bn[index - ancho];
int abajo  = arr_in_bn[index + ancho];
```

Para el píxel con `index = 5` (fila 1, columna 1) y `ancho = 4`:

- Vecino de arriba: `5 - 4 = 1`, ubicado en la fila 0 y la misma columna.
- Vecino de abajo: `5 + 4 = 9`, ubicado en la fila 2 y la misma columna.

Desplazarse `ancho` posiciones en el arreglo equivale a moverse una fila completa manteniendo la misma columna.

### Píxeles de los extremos verticales

Los píxeles de la primera y la última fila no tienen vecino superior o inferior, respectivamente. Por ejemplo, para `index = 2` y `ancho = 4`, el cálculo `index - ancho` da `-2`, una posición que no existe en el arreglo. Por ello, la detección solo se calcula en las filas intermedias:

```c
if (i > 0 && i < alto - 1) {
    // calcular la diferencia
} else {
    arr_out[index] = 0;
}
```

A los píxeles de los extremos se les asigna el valor cero.

### Orden de las filas en el formato BMP

El formato BMP almacena las filas de abajo hacia arriba: la fila 0 del archivo corresponde a la parte inferior de la imagen. Por lo tanto, en el código, el vecino llamado `arriba` es en realidad el vecino inferior en la imagen visible, y viceversa. Esto no modifica el resultado, ya que se utiliza el valor absoluto de la diferencia, que es el mismo en ambos sentidos.


## 12. Registro de operaciones

Cada función genera información de su ejecución en el archivo `output_log.txt`.

El registro incluye el nombre de la función, la imagen procesada y el número de localidades de píxeles leídas y escritas.

El archivo se abre en modo de adición:

```c
FILE *outputLog = fopen("output_log.txt", "a");
```

Esto permite conservar los registros de distintas transformaciones sin sobrescribir los anteriores.