La librería incluye 2 acciones para facilitar el uso a los estudiantes.

## Pausa
Conocido en Arduino nativo como `delay`, nos permitirá ejecutar la acción anterior por un tiempo en milisegundos.

Para utilizar es muy sencillo:
```c++
 pausa(tiempo_ms);
```

### Ejemplo de pausa

Si queremos hacer que el robot avance por 1 segundo y medio, luego se detenga por 2 segundos, y al final retroceda por 1 segundo y medio sería:
```c++
 avanzar(50);
 pausa(1500); // Tiempo en milisegundos.
 detenerse();
 pausa(2000);
 retroceder(50);
 pausa(1500);
```

## Finalizar
Si queremos que el robot termine el programa, y no vuelva a hacer nada más, utilizamos lo siguiente.

```c++
 finPrograma();
```

### Ejemplo de Finalizar
Basándonos en el mismo ejemplo de la función de pausa...

```c++
 avanzar(50);
 pausa(1500); // Tiempo en milisegundos.
 detenerse();
 pausa(2000);
 retroceder(50);
 pausa(1500);
 finPrograma(); // Se acaba aquí y el ciclo no se repite.
```