La librería facilita el uso de la matriz de leds por medio de funciones junto a variables locales. Todas las funciones de leds van en pueden funcionar en el `void setup` o `void loop`. A continuación, se presenta el uso para la matriz de leds.

# Limpiar la matriz
Si queremos eliminar todos los leds, de la matriz 25 + 1, presentes en nuestra placa podemos ejecutar:
```c++
 borrarLeds();
```

# Encender Leds con color
La matriz tiene capacidades RGB (Red, Green, Blue). Para utilizar deberemos indicar el número del led, entre `0` y `25`, junto al color en RGB.

Para encender el led `0`, en un color verde, podemos utilizar:
```c++
 ledColor(0,0,255,0);
```

Sin embargo, como la librería es con fines educacionales, he simplificado este proceso para los estudiantes, por lo que en vez de introducir el valor del RGB, podemos introducir directamente una variable local precargada en la librería.

Es decir, si yo ejecuto lo siguiente, automáticamente emitirá el color verde:
```c++
 ledColor(0,VERDE);
```

## Variables de colores

```c++
 ROJO
 VERDE
 AZUL
 AMARILLO
 NARANJA
 BLANCO
 NEGRO
```