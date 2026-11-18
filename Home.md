# Interfaz gráfica para procesamiento paralelo de imágenes BMP

Wiki del desarrollo de una interfaz gráfica que procesa hasta **10 imágenes de gran formato** (más de 2000 px de ancho y alto) en paralelo, aplicando transformaciones implementadas en C.

## Cronograma de avances


## Transformaciones del proyecto

| Etapa | Transformación | Descripción breve |
|---|---|---|
| 1 | `inv_hor_color` | Inversión horizontal a color |
| 1 | `inv_hor_bn` | Inversión horizontal a escala de grises |
| 1 | `inv_ver_color` | Inversión vertical a color |
| 1 | `inv_ver_bn` | Inversión vertical a escala de grises |
| 2 | `blur_color` | Desenfoque a color con kernel definido  |
| 2 | `blur_bn` | Desenfoque a escala de grises con kernel definido  |
| 2 | Bordes en X | Detección de bordes, derivada parcial respecto a x |
| 2 | Bordes en Y | Detección de bordes, derivada parcial respecto a y  |
