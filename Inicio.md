> [!NOTE]
> La información de esta wiki corresponde a la versión `1.0.0` estable.

> [!TIP]
> Si necesita ayuda personalizada, envíe un correo a [damianastroza@gmail.com](mailto:damianastroza@gmail.com).

![DamiiawaLibs_BrainBox](https://cdn.discordapp.com/attachments/1346231374188642399/1346231392618676224/DamiiawaLibs_BrainBox.png?ex=67c76f2f&is=67c61daf&hm=5b196d17821d0e8df1fe714850e039310b276489d90fc2c61728502e0beeab87&)

<h3 align="center">
 <samp>Librería Arduino para BrainBox</samp>
</h3>

1. [¿Qué es y para que sirve?](https://github.com/damiiawa/brainbox/wiki/_new#qu%C3%A9-es-y-para-que-sirve)
2. [¿Cuál es el problema original?](https://github.com/damiiawa/brainbox/wiki/_new#cu%C3%A1l-es-el-problema-original)
3. [¿Qué se necesita para el uso?](https://github.com/damiiawa/brainbox/wiki/_new#qu%C3%A9-se-necesita-para-el-uso)
4. [Advertencias de uso.](https://github.com/damiiawa/brainbox/wiki/_new#advertencias-de-uso)
5. [Creación del Firmware de respaldo.](https://github.com/damiiawa/brainbox/wiki/_new#creaci%C3%B3n-del-firmware-de-respaldo)

## ¿Qué es y para que sirve?
En este repositorio se encuentra una Librería Arduino diseñada para funcionar con el robot Brainbox, fabricado por Seguel Robotics. La librería se crea con la finalidad de reducir tamaño de código y orientarse a un entorno educativo introductorio a la programación. La librería está orientada con funciones que permiten las acciones correspondientes al robot para relacionarse con su entorno. Entre estas están:
- Desplazar el robot en velocidades parejas o independientes.
- Realizar giros cerrados.
- Utilizar matriz de 25 leds + 1 a base de RGB o variables.
- Emitir notas con zumbador a base de frecuencias o variables.
- Lectura digital de botones programables.
- Lectura analógica de sensor ultrasonido.
- Lectura analógica de sensores de luz para seguimiento de línea.

## ¿Cuál es el problema original?
Seguel Robotics, empresa fabricante de Brainbox, entrega los robots, a los establecimientos y/o particulares, pensados para ser utilizados base a un sistema educativo estándar basado en bloques (arrastrar y soltar). Sin embargo, considero que es un sistema muy básico y limitado en ciertos aspectos de desarrollo y de visualización. Mi propuesta es que se pueda introducir a las personas de una manera más directa a la programación, además de sacar provecho a las características que ofrece el robot Brainbox, siguiendo completamente con el enfoque educativo que se busca efectuar.

![Sistema de bloques, Seguel Robotics.](https://cdn.discordapp.com/attachments/1346231374188642399/1346985831096778814/image.png?ex=67ca2dcf&is=67c8dc4f&hm=82d6a354f00372431b598054a67bda350c54897299a79246cf5a74b28eca09da&)

## ¿Qué se necesita para el uso?
En términos de Software en nuestro dispositivo, únicamente necesitaremos el entorno de desarrollo `Arduino IDE` en su versión `1.82` en adelante.

En términos de Hardware, los requisitos **mínimos** para el funcionamiento de la librería son:
```
Cerebro Central v1.8 (ESP32 WROVER-E)
Módulo de robótica v1.8
Cable MicroUSB
```
Cabe destacar que los requisitos estipulados son para la versión actual de la librería y su correcto uso. Más adelante se agregarán funciones para el uso del módulo de Inteligencia Artificial y el módulo de botánica que, sin embargo, funcionarán como extensiones y no necesariamente requieren estar presentes en el robot.

Para el correcto uso de esta librería, se requieren librerías adicionales, también llamadas complementos. Puedes obtenerlas directamente haciendo [clic aquí](https://drive.google.com/drive/folders/1QOnkuVHgM2dSqqA4jCEEKPT2CPpyml5S?usp=sharing).
```
ESP32MotorControl
Adafruit_NeoPixel
```

En el `Arduino IDE`, es recomendable que utilicemos la placa `ESP32 Dev Module` para la realización de todos nuestros proyectos.

## Advertencias de uso

> [!CAUTION]
> Es muy recomendable realizar un respaldo del Firmware de **CADA ROBOT INDEPENDIENTEMENTE**, ya que estos contienen información de conexión WiFi al sistema de bloques anteriormente mencionado, por lo que será necesario si deseas volver en algún punto a dicho sistema. Si no haces el determinado respaldo no podrás volver a poseer el Firmware original. Si no sabes como crear el Firmware revisa el [punto 5](https://github.com/damiiawa/brainbox/wiki/_new#creaci%C3%B3n-del-firmware-de-respaldo).

> [!WARNING]
> Algunas características podrían no funcionar correctamente, o directamente no funcionar, si los complementos no están instalados. Para más información vuelva al [punto 3](https://github.com/damiiawa/brainbox/wiki/_new#qu%C3%A9-se-necesita-para-el-uso).

> [!WARNING]
> Esta librería únicamente funcionará y estará adaptada para el robot BrainBox con los requisitos estipulados. Otras versiones podrían no funcionar. No compatible con STEMBot o HackerHand.

> [!WARNING]
> La wiki no considera efectuar aprendizajes de estructura en código, condicionales u otros aspectos básicos de la programación. Únicamente está orientada al uso específico de la librería. Si necesita ayuda para aprender más afondo, o quiere crear un plan de estudio, envíeme un correo a [damianastroza@gmail.com](mailto:damianastroza@gmail.com).

## Creación del Firmware de respaldo.
Crear un respaldo del Firmware original es altamente recomendable en caso de que queramos volver a utilizar los sistemas entregados por Seguel Robotics. Por ejemplo, a la versión actual de la librería aún no podemos utilizar directamente el módulo de Inteligencia Artificial ni el módulo de botánica, cosa que si es posible por el sistemade Seguel Robotics.

Para este proceso requerirá la instalación de Python y la herramienta [esptool](https://github.com/espressif/esptool). Esto debe ser instalado en el dispositivo que desee. Únicamente es para realizar los respaldos. Los respaldos deben ser realizados por **CADA ROBOT INDEPENDIENTEMENTE**, para mayor información vuelva al [punto 4](https://github.com/damiiawa/brainbox/wiki/_new#advertencias-de-uso).

### Instrucciones de creación
1. Conecte el Cerebro central al dispositivo por medio de USB.
2. En una carpeta, abra el terminal y ejecute el siguiente comando:

> [!IMPORTANT]
> Reemplace la `X` del `COMX` por el número de su puerto al que está conectado el USB del robot. _(Ejemplo: COM1, COM2, COM6...). Usted puede definir el nombre del archivo reemplazando `backup_firmware` por el nombre que desee, recuerde **NO** quitar la extensión `.bin`_

```bash
python -m esptool --port COMX read_flash 0x00000 0x400000 backup_firmware.bin
```
3. Espere el proceso y el archivo estará listo en la carpeta en que ejecutó la terminal.

### Instrucciones de importación
Esto nos permitirá insertar el Firmware de vuelta al robot. Se asume que comprendió los pasos anteriores.

1. Conecte el Cerebro central al dispositivo por medio de USB.
2. En una carpeta, abra el terminal y ejecute el siguiente comando:

```bash
python -m esptool --port COMX write_flash 0x00000 B04.bin
```

3. Espere el proceso y estará listo. El robot se reiniciará y emitirá el sonido del zumbador. Podrá volver a utilizar exactamente el mismo sistema que venía de fábrica con las mismas credenciales y número de serie.

_Con la comprensión de esta guía introductoria, usted podrá utilizar la librería de manera adecuada con todas las precauciones estipuladas._

**Escrito por:** [Damián Astroza Pérez](https://www.linkedin.com/in/damian-astroza/) _(Desarrollador de la librería)_

**La librería no está afiliada ni es parte oficial de Seguel Robotics.

> [!NOTE]
> Si usted es parte de la empresa **Seguel Robotics**, y le interesa trabajar juntos, contácteme personalmente a mi correo [damianastroza@gmail.com](mailto:damianastroza@gmail.com).