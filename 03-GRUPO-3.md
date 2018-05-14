# RUBIK'S CUBE SOLVING ROBOT

## Integrantes del equipo de trabajo:

### 1 MARIA CAMILA TERESA ABRIL BUITRAGO (mtabrilb@unal.edu.co)
### 2 HAROLD FRANCISCO CAMPOS PATIÑO (hfcamposp@unal.edu.co)
### 3 SERGIO ANDRES LOZANO AVILA (sealozanoav@unel.edu.co)

## DESCRIPCIÓN GENERAL DEL SISTEMA

El proyecto consiste en un robot con la capacidad para solucionar cubos Rubik automáticamente, este robot emplea 4 pinzas, 8 servo motores sg90 controlado por PWM, engranajes, una cámara OV2670DS de 2MP, un servo controlador pololu mini de 12 canales, una memoria sd e inteligencia artificial, la cual se encargará de determinar los pasos necesarios para la solución del cubo Rubik. 

## DESCRIPCION PERIFERICOS 

### CAMARA OV7670DS
 La cámara se encarga de la captura de imagen inicial de las 6 caras del cubo en su estado revuelto para el posterior análisis de la posición de los colores.   

CAJA FUNCIONAL (IN/OUT) Camara_Driver

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/Diagrama%20driver%20camara.jpg)

CAJA /IN/OUT) FIFO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/FIFO%20diagrama.jpg)

### MEMORIA SD
 Esta memoria se empleará para el almacenamiento de las imágenes tomadas por la cámara como informacion necesaria para conocer la posicion inicial de los colores en el cubo y poder procedes a su solución.

La comunicación de la micro SD esta basada en la interfaz de 8 pines(reloj, línea de comandos/ Master Out Slave In (MOSI), líneas 4xData / Master In Slave Out (MISO) y 3xPower). El protocolo SPI (Serial Peripheral Interface) es el protocolo de comunicación que admite la tarjeta para la inicialización. El funcionamiento del sistema se basa en 5 módulos: módulo de inicialización de tarjetas (CINM), módulo de lectura de tarjetas (CRM), módulo inactivo (IM),  módulo de escritura de tarjetas (CWM) y módulo de decisión (DM). Junto a los módulos hay una CU (unidad de control) que supervisar y controlar las actividades de cada módulo. Una microSD responde a una serie de comandos de 48 bits, para un almacenamiento dado de un solo bloque o multi-bloques, un solo bloque de almacenamiento posee un ancho de 512 bytes. 

_CAJA (IN/OUT) Driver micro SD_

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/driver%20SD.png)

_CAJA FUNCIONAL (IN/OUT) micro SD_

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/Diagrama%20funcional%20MICRO%20SD.png)

**_PROTOCOLO SPI_**

El protocolo SPI se compone de un bus de cuatro lineas las cuales son:

-Reloj (CLK).
-Master-Out, Slave-In (MOSI).
-Master-In, Slave-Out (MISO).
-Chip Select (CS).

La linea de reloj CLK es generada por el dispositivo maestro para sincronizar el intercambio de datos. La linea marcada como MOSI es la linea por medio de la cual el dipositivo maestro le envia datos al esclavo. La linea marcada como MISO permite el envio de datos desde el esclavo hacia el maestro. CS suspende o permite la comunicación entre el Maestro y el Esclavo.  

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/estructura%20general%20del%20protocolo%20spi.png)

Existen cuatro modos en el cual se puede enviar información dependiendo de dos párametros basados en la señal de reloj. El primer de ellos es la polaridad y el segundo es la fase.


* Modo 0: CPOL = 0 y CPHA = 0. Modo en el cual el estado del reloj permanece en estado lógico bajo y la información se       envía en cada transición de bajo a alto, es decir alto activo.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/spi%20modo%200.png)    

* Modo 1: CPOL = 0 y CPHA = 1. Modo en el cual el estado del reloj permanece en estado lógico bajo y la información se envía en cada transición de alto a bajo, es decir bajo activo.
    
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/spi%20modo%201.png)

* Modo 2: CPOL = 1 y CPHA = 0. Modo en el cual el estado del reloj permanece en estado lógico alto y la información se envía en cada transición de bajo a alto, es decir alto activo.
    
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/spi%20modo%202.png)

* Modo 3: CPOL = 1 y CPHA = 1. Modo en el cual el estado del reloj permanece en estado lógico alto y la información se envía en cada transición de alto a bajo, es decir bajo activo.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/spi%20modo%203.png)

La mayoría de los dispositivos SPI pueden soportar al menos 2 modos de los 4 antes mencionados.

La manera en la cual estos dispositivos se conectan pueden ser de dos tipos: encadenado o paralelo. El de tipo encadenado las entrada del mosi de cada esclavo va conectada con el mosi del master para el primer caso o de su esclavo anterior para el resto. Además, se utiliza un único de selección de esclavo proveniente del maestro en forma paralela hacia cada esclavo.

Por otro lado, en el tipo paralelo se utiliza un único mosi proviente del maestro en forma paralela hacia cada esclavo. Además, se adiciona una línea de selección de esclavo proveniente del maestro por cada esclavo que exista en el sistema.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/spi%20tipo%20encadenado%20y%20paralelo.png)


### SERVOMOTORES MG90S

 Se encargan del movimiento de intrada y salida de los brazos, ademas de los giros de 90 - 0 - (-90) grados de las pinzas del robot para el armado del cubo Rubik.   

Todos los servos disponen de tres cables, dos para alimentación Vcc y Gnd (4.8 a 6 [V]) y un tercero para aplicar el tren de pulsos de control, que hace que el circuito de control diferencial interno ponga el servo en la posición indicada.

La frecuencia usada para mandar la secuencia de pulsos al servomotor es de 50 Hz esto significa que cada ciclo dura 20 ms, Las duraciones de cada pulso se interpretan como comandos de posicionamiento del motor, mientras que los espacios entre cada pulso son despreciados.

Los servomotores funcionan por medio de la modulación por ancho de pulsos (también conocida como PWM, siglas en inglés de pulse-width modulation) de una señal o fuente de energía es una técnica en la que se modifica el ciclo de trabajo de una señal periódica (una senoidal o una cuadrada, por ejemplo), ya sea para transmitir información a través de un canal de comunicaciones o para controlar la cantidad de energía que se envía a una carga.

El ciclo de trabajo de una señal periódica es el ancho relativo de su parte positiva en relación con el período. Expresado matemáticamente:

                                                  D = τ/T 
    * D = es el ciclo de trabajo
    * τ = tao es el tiempo en que la función es positiva (ancho del pulso)
    * T = es el período de la función 

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/servomotores.png)

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/servo%20sg90%20y%20pwm.png)

DIAGRAMA DE FLUJO SERVOMOTOR

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/DIAGRAMA%20FLUJO%20SERVOMOTOR.png)

CAJA DRIVER SERVOMOTORES

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/driver%20servo.png)


### MODULO BLUETOOTH
 Se empleara para intercambiar información entre el modulo bluetooth y la FPGA utilizando el protocolo de comunicación UART (Universal Asynchronous Receiver-Transmitter, en español: Transmisor-Receptor Asíncrono Universal, se encarga de controlar los puertos y dispositivos serie)

_MODO DE TRANSMISION BT_

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/bluetooth%201.png)

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/bluetooth%202.png)

_CAJA FUNCIONAL (IN/OUT) BT_

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/bluetooth%203.png)

### GPIO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/gpio.png)


## MAPAS DE MEMORIA

A continuación se presentarán los mapas de memoria para los periféricos mostrados previamente:

Memoria SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/mapa%20sd.png)

Bluetooth

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/mapa%20bt.png)

Servomotores

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/mem_pwm.png)
 
## PLAN DE TRABAJO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/Plan%2520de%2520Trabajo.pdf.png)

## REFERENCIAS

SPI - http://panamahitek.com/como-funciona-el-protocolo-spi/

SERVOMOTOR - http://www.ingmecafenix.com/electricidad-industrial/servomotor/