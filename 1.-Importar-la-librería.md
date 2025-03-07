> [!NOTE]
> En estos ejemplos se estará utilizando `Arduino IDE` en su versión `2.3.4` en sistema `Windows 11`.

## Descargar la librería
El primer paso, y más importante, es descargar la librería. Puedes descargar la última versión disponible en la sección de [Releases](https://github.com/damiiawa/brainbox/releases) y dando clic en `DamiiawaLibs_BrainBox.zip`.

## Descargar dependencias
Es necesario descargar otras librerías para el correcto uso, puedes descargarlas haciendo [clic aquí](https://drive.google.com/drive/folders/1QOnkuVHgM2dSqqA4jCEEKPT2CPpyml5S?usp=sharing)

## Importar a Arduino IDE
### Opción 1
1. Busca la carpeta `Arduino` en tu computadora, en donde deberá encontrarse la carpeta `libraries`. Generalmente se encuentra en `Documentos`.
2. Ingresa a la carpeta `libraries`.
3. Introduce los archivos comprimidos a esa carpeta.
4. Si tenías abierto `Arduino IDE`, reinícialo.

### Opción 2
1. Abre `Arduino IDE`.
2. Ve a `Sketch`, en la parte superior.
3. Busca `Incluir biblioteca`.
4. Presiona `Añadir biblioteca .ZIP...`
5. Selecciona las librerías e importalas.

## Utilizar librería
1. En Arduino IDE, ve a `Sketch`, en la parte superior.
2. Busca `Incluir biblioteca`.
3. Busca la librería `DamiiawaLibs_Brainbox`.
4. Ya estaría listo.

> [!TIP]
> No es necesario incluir las demás librerías en el código, ya que `DamiiawaLibs_Brainbox` ya las importa internamente.

Nuestro código inicial debería lucir algo así:

```c++
#include <DamiiawaLibs_Brainbox.h>

void setup() {
  // Código que se ejecuta una sola vez.
}

void loop() {
  // Código que se repite en bucle.
}
```