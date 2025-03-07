La librería facilita el uso del desplazamiento por medio de funciones junto a variables locales. Todas las funciones de desplazamiento van en el `void loop` A continuación, se presenta el uso para el correcto desplazamiento del robot.

Entandamos como **vel = Velocidad**, **velIzq = Velocidad motor Izquierdo**, **velDer = Velocidad motor Derecho**. Reemplace según corresponda.

> [!WARNING]
> La velocidad de los motores depende exclusivamente del estado de estos. Se recomienda empezar las velocidades desde `40` como mínimo y `100` como máximo.

## Avanzar
- Para desplazarse hacia adelante en línea recta.
- Para desplazarse hacia adelante con giros abiertos.

Ambos motores a la misma velocidad:
```c++
  avanzar(vel);
```

Motores a velocidades independientes:
```c++
  avanzar(velIzq,velDer);
```

## Retroceder
- Para desplazarse hacia atrás en línea recta.
- Para desplazarse hacia atrás con giros abiertos.

Ambos motores a la misma velocidad:
```c++
  retroceder(vel);
```

Motores a velocidades independientes:
```c++
  retroceder(velIzq,velDer);
```

## Girar Izquierda
- Para realizar giro cerrado a la izquierda. (Ejerce al motor derecho)

```c++
  girarIzquierda(vel);
```

## Girar Derecha
- Para realizar giro cerrado a la derecha. (Ejerce al motor izquierdo)

```c++
  girarDerecha(vel);
```

## Detenerse
- Para quedarse quieto sin ningún movimiento.

```c++
  detenerse();
```