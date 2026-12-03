# Manual de uso — Display de geometría

## Requisitos

Instale Logisim-evolution 3.9.0, la versión registrada en el circuito. Abra el archivo `display.circ` con Archivo → Abrir.

## Probar el display

1. En el panel de circuitos seleccione **Probador**. Este circuito contiene un pin de entrada de cinco bits, el bloque `main` y una matriz de puntos configurada por filas.
2. Active la simulación (menú Simular). Seleccione la herramienta Poke (mano) y haga clic en los bits del pin para cambiar la entrada. La matriz de LEDs se actualiza según las salidas del circuito.
3. Pruebe `00000`, `00001`, `00010` y `00011`. La documentación original asigna patrones para los números 0, 2, 4 y 6 respectivamente. Si la matriz no coincide, revise el orden de los bits y el circuito `main`.
4. Para examinar el funcionamiento interno, seleccione `main`; allí están las compuertas y las salidas de cinco bits para las filas. Use el zoom para recorrer el esquema. Evite mover los buses o cables al probarlo.

## Patrón de referencia

La primera entrada, `00000`, tiene este patrón de filas según la columna de patrones de la tabla original (`1` = encendido):

```text
01110
10001
10011
10101
11001
10001
01110
```

La documentación original presenta discrepancias entre algunos patrones y las columnas de salida de la tabla, así como entre el número declarado de símbolos y el rango indicado. Por eso no se afirma que todos los códigos estén validados. La lista de combinaciones y la simulación completa deben comprobarse en Logisim antes de presentar una versión como verificada.

El circuito es una demostración digital, no un montaje físico. No necesita Arduino ni una placa electrónica.

## Ejemplo de comprobación

Probar 00000, 00001, 00010 y 00011; los patrones documentados corresponden a 0, 2, 4 y 6.

Para requisitos y comandos de ejecución consulte el [README](../README.md). Para conocer los límites de las pruebas consulte [Pruebas](PRUEBAS.md).
