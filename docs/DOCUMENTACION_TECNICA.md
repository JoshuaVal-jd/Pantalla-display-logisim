# Documentación técnica — Display de geometría y caracteres

## Propósito y alcance

Circuito combinacional que convierte una entrada de cinco bits en patrones para una matriz LED 7×5.

## Arquitectura y organización

display.circ conserva dos circuitos: main implementa la lógica combinacional y Probador conecta entrada, bloque y matriz. Los mapas de Karnaugh se utilizaron en el diseño académico.

## Flujo de ejecución

Cambiar entrada en Probador → evaluar compuertas en main → observar matriz.

## Conceptos aplicados

Tablas de verdad, simplificación booleana, compuertas y representación binaria.

## Ejemplo para revisar el comportamiento

Probar 00000, 00001, 00010 y 00011; los patrones documentados corresponden a 0, 2, 4 y 6.

## Límites y verificación

XML verificado; simulación de las 32 entradas pendiente.

Para ejecutar el proyecto consulte el [manual](MANUAL.md) y el [README](../README.md).
