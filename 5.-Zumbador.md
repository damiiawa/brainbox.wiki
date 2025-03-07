La librería facilita el uso del zumbador pasivo por medio de funciones junto a variables locales. Todas las funciones del zumbador pueden ir en el `void setup` o `void loop` A continuación, se presenta el uso del zumbador del robot.

La función consta naturalmente con 2 variables, `frecuencia` y `duración`. La `frecuencia` nos indicará el tipo de nota a emitir en el zumbador. La `duración` será el tiempo en milisegundos en que se emite esta nota.

```c++
  emitirNota(frecuencia, duracion);
```

Un ejemplo para emitir la nota DO sería:
```c++
  emitirNota(261.6,500);
```

Sin embargo, como la librería es con fines educacionales, he simplificado este proceso para los estudiantes, por lo que en vez de introducir un valor flotante para la variable `frecuencia`, podemos introducir directamente una variable local precargada en la librería.

Es decir, si yo ejecuto lo siguiente, automáticamente emitirá la nota DO:
```c++
  emitirNota(DO,500);
```
Puedo interpretar la misma nota, pero en agudo:
```c++
  emitirNota(DO_AGUDO,500);
```

## Variables de notas

```c++
 // Graves
 DO_GRAVE
 RE_GRAVE
 MI_GRAVE
 FA_GRAVE
 SOL_GRAVE
 LA_GRAVE
 SI_GRAVE

 // ESTÁNDAR
 DO
 RE
 MI
 FA
 SOL
 LA
 SI
 
 // AGUDAS
 DO_AGUDO
 RE_AGUDO
 MI_AGUDO
 FA_AGUDO
 SOL_AGUDO
 LA_AGUDO
 SI_AGUDO
```