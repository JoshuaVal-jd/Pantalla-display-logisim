# Display de geometría y caracteres

> Logisim-evolution · Lógica digital

**Propósito:** Circuito combinacional que convierte una entrada de cinco bits en patrones para una matriz LED 7×5.

## Funcionamiento general

Cambiar entrada en Probador → evaluar compuertas en main → observar matriz.

## Conocimientos aplicados

Tablas de verdad, simplificación booleana, compuertas y representación binaria.

## Ejemplo de uso

Probar 00000, 00001, 00010 y 00011; los patrones documentados corresponden a 0, 2, 4 y 6.

## Descripción y alcance del proyecto

Este proyecto lo desarrollé en el curso de Fundamentos de Organización de Computadoras. Consiste en un circuito digital que toma una entrada binaria de 5 bits y la convierte en una representación de letras, números y figuras en una matriz LED de 7 filas y 5 columnas.

Para crear el circuito utilicé tablas de verdad, mapas de Karnaugh y compuertas AND, OR y NOT. La idea es que al cambiar el código de entrada se pueda observar cómo cambia la figura en la matriz, sin tener que utilizar un microcontrolador.

## Cómo usarlo

Se ocupa Logisim-evolution 3.9.0. Abra `display.circ`, seleccione el circuito **Probador**, active la simulación y cambie los bits con la herramienta de interacción. Consulte el [manual de uso](docs/MANUAL.md).

El archivo `.circ` conserva el diseño original; se preparó la documentación para mostrarlo como proyecto de portafolio. La revisión estructural no sustituye una simulación de todas las entradas.

## Comprobación realizada

El XML del archivo se pudo leer sin errores. El circuito `main` contiene 474 componentes y 2.389 segmentos de cable; `Probador` contiene 3 componentes y 18 segmentos. Se confirmó que el archivo conserva exactamente los bytes del circuito original. No se dispuso de Logisim-evolution para simularlo, así que la validación de las 32 entradas queda pendiente.

## Documentación complementaria

- [Manual de usuario](docs/MANUAL.md)
- [Documentación técnica](docs/DOCUMENTACION_TECNICA.md)
- [Pruebas y limitaciones](docs/PRUEBAS.md)

**Estado de verificación:** XML verificado; simulación de las 32 entradas pendiente.
