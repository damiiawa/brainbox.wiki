La librería facilita el uso de sensores por medio de funciones junto a variables locales. Todas las funciones de desplazamiento van en el `void loop` A continuación, se presenta el uso para el correcto desplazamiento del robot.

> [!CAUTION]
> Lamentablemente, el robot fue construido combinando los PIN con sensores de luz y algunos botones programables, lo que puede causar algunas dificultades en algunos proyectos.

## Leer Distancia
- Para obtener la distancia en centímetros desde el sensor ultrasonido.

> [!TIP]
> El sensor ultrasonido que incorpora el robot no es el más preciso, por lo que detectará de mejor manera en un rango de 2cm como mínimo y 400cm como máximo. Recuerda que entre mayor distancia, menos precisión.

```c++
  leerDistancia();
```

Podemos integrarlo en una variable y así facilitar su uso en condiciones:
```c++
 int ultrasonido= leerDistancia();
```

## Leer Linea Izquierda
- Para obtener el valor analógico del sensor de luz para seguimiento de líneas izquierdo.

> [!IMPORTANT]
> Este sensor comparte PIN con el botón rojo.

```c++
  leerLineaIzquierda();
```

Podemos integrarlo en una variable y así facilitar su uso en condiciones:
```c++
 int Linea_Izquierda = leerLineaIzquierda();
```

## Leer Linea Derecha
- Para obtener el valor analógico del sensor de luz para seguimiento de líneas derecha.

> [!IMPORTANT]
> Este sensor comparte PIN con el botón verde.

```c++
  leerLineaDerecha();
```

Podemos integrarlo en una variable y así facilitar su uso en condiciones:
```c++
 int Linea_Derecha = leerLineaDerecha();
```

## Botones
- Leer botones con estado presionado o desactivado.

Lo tradicional en un booleano es que `0` sea desactivado y `1` sea activado. En este caso **ÚNICAMENTE PARA LOS BOTONES**, `1` será desactivado y `0` será activado.

```c++
  leerBotonA(); // Botón Verde
  leerBotonB(); // Botón Rojo
  leerBotonC(); // Botón Azul
  leerBotonD(); // Botón Amarillo
```
No se incluye el botón táctil debido a que en muchos de los robots probados no es preciso.

Podemos integrarlos en una variable y así facilitar su uso en condiciones:
```c++
 int boton_verde = leerBotonA();
```

> [!IMPORTANT]
> El botón Verde y Rojo comparten PIN con los sensores de luz para seguimiento de línea.

