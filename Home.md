# Procesamiento paralelo de imágenes BMP con OpenMP

Wiki del proyecto que procesa **10 imágenes BMP de gran formato** (más de 2000 px de ancho y alto) aplicando transformaciones implementadas en C. Cada transformación se ejecuta en versión secuencial y en versión paralela con OpenMP para comparar su rendimiento.

## Transformaciones del proyecto

| Etapa | Transformación | Descripción breve |
|---|---|---|
| 1 | `inv_hor_color` | Inversión horizontal a color |
| 1 | `inv_hor_bn` | Inversión horizontal a escala de grises |
| 1 | `inv_ver_color` | Inversión vertical a color |
| 1 | `inv_ver_bn` | Inversión vertical a escala de grises |
| 2 | `blur_color` | Desenfoque a color con kernel definido |
| 2 | `blur_bn` | Desenfoque a escala de grises con kernel definido |
| 2 | `bordes_x` | Detección de bordes, derivada parcial respecto a x |
| 2 | `bordes_y` | Detección de bordes, derivada parcial respecto a y |

## Contenido de la wiki

- [Equipo Origin](Equipo): integrantes y especificaciones de los equipos de prueba.
- [Transformaciones](Transformaciones): funcionamiento de cada transformación en C.
- [Paralelización](Paralelizacion): implementación con OpenMP en cada etapa.
- [Resultados](Resultados): benchmark secuencial contra paralelo.
- [Conclusiones](Conclusiones): hallazgos de ambas etapas.
