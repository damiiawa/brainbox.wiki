# ¿Qué es?
Son funciones que permitirán iniciar el uso de ciertos aspectos del robot. En Arduino nativo lo frecuente es utilizar `pinMode(3, INPUT)`, pero aquí lo haremos de una forma más fácil y manteniendo los fines educativos.

# Uso
Podemos inicializar individualmente los elementos y no es necesario activarlos todos. Esto también sirve para el ahorro de memoria y energía de nuestro robot. Las funciones para inicializar van únicamente en el `void setup`, debido a que solo queremos indicar que las vamos a utilizar.

```c++
usoMovimiento(); // Activa motores de desplazamiento.
usoSensores(); // Activa elementos para leer el entorno.
usoLeds(); // Activa la matriz de leds 25 + 1
```

A pesar de que el robot posea más funcionalidades, solo debemos inicializar aquellos mencionados. Las demás funciones son generalmente de un solo uso o se activan mediante el llamado en el `void loop`.

## ¿Qué se activa?
### usoMovimiento
- Comandos de desplazamiento.
- Motores Izquierdo y Derecho.

### usoSensores
- 2 Sensores de luz para seguimiento de línea.
- Sensor ultrasonido.
- Botones programables.

### usoLeds
- Matriz de leds 25 + 1.

> [!NOTE]
> La matriz de leds se activa en un nivel de brillo de `30` para evitar el sobrecalentamiento, además de ser más agradable para la vista cercana.

## Ejemplo de uso
Aquí se utilizan todas las funciones.

```c++
#include <DamiiawaLibs_Brainbox.h>

void setup(){

   usoMovimiento();
   usoSensores();
   usoLeds();

}

void loop(){
   // Código que se repite en bucle.
}
```
