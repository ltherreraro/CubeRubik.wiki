# RUBIK'S CUBE SOLVING ROBOT

## Integrantes del equipo de trabajo:

### 1 MARIA CAMILA TERESA ABRIL BUITRAGO (mtabrilb@unal.edu.co)
### 2 HAROLD FRANCISCO CAMPOS PATIÑO (hfcamposp@unal.edu.co)
### 3 SERGIO ANDRES LOZANO AVILA (sealozanoav@unel.edu.co)

## 1. DESCRIPCIÓN GENERAL DEL SISTEMA

Consiste en un robot con la capacidad para solucionar cubos Rubik automáticamente, este robot emplea 4 pinzas, 8 servo motores sg90 controlado por PWM, engranajes, una cámara OV2670DS de 2MP, inteligencia artificial, la cual se encargará de determinar los pasos necesarios para la solución del cubo Rubik. 

Utilizando la cámara OV2670DS se tomaran las fotos de las 6 caras del cubo, con las cuales al ser analizadas darán la información de las posiciones iniciales en las que se encuentra cada color de cada cuadricula del cubo.

Al ser tomada la fotografía por la cámara, la información será enviada a la memoria FIFO desde donde será enviada a la computadora para su análisis. 

Posteriormente esa información será enviada al programa Cube Explorer 5.13, que se encargara de arrojar el algoritmo de movimientos necesarios para resolver el cubo rubik, esta información es transmitida a los servomotores en su secuencia respectiva para que realicen los movimientos necesarios.

Para el diseño he implementacion de este sistema se utilizo el procesador Lattice Mico 32, el cual es ejecutado en una tarjeta Nexys4DDR de Xilinx.

## 2. MANUAL DEL USUARIO.

Este es un prototipo de robot capaz de solucionar el cubo rubik. A continuación encontrara la información necesaria sobre los requisitos necesarios para la implementación del sistema y su manual de uso.

## 2.I.  REQUISITOS DE SISTEMA

*  Descargar he instalar el procesador LM32 y toolchains. Puede consultarlo en: https://github.com/Fabeltranm/lm32_soc_HDL/wiki/Instalación--y-configuración-del-Toolchain-para-el-procesador-LM32 
*  Instalar GTKWave, iVerilog, Xilinx ISE DS 14.7, Python 2.7, Cutecom.
*  Instalar los drivers Adept y Runtime de Digilente para Nexys4.
*  Consultar y descargar el código fuente desde: https://github.com/ltherreraro/CubeRubik/tree/master/HW/03GRUPO3/02verilog
*  Los archivos para la impresión de la estructura 3D puede descargarlos desde: http://www.otvinta.com/download12.html

## 2.II. USO PASO A PASO.

a) Abrir el código fuente en la carpeta LM32.

b) Abrir consola desde esa carpeta y ejecutar el comando: djtgcfg prog -d Nexys4DDR -i 0 -f system.bit

c) Abrir el cutecom desde la consola.

d) Digite /dev/ttyUSB1  y de clic en OPEN DEVICE

e) Ingrese el comando FF FO para retraer los brazos del robot y ubique el cubo.

f) Ingrese el comando FE FO para que los brazos tomen el cubo.

g) Ingrese el comando FB FO inicia el proceso de fotografiado de las caras del cubo y genere el algoritmo de solución.

h) Ingrese el comando FS FO para que el robot inicie la solución del cubo.

# COMANDOS

FF = Home;  FE = Init;  FD = Movimiento individual;  FB = Tomar foto;  FS = Iniciar solución; FO = Finalización del comando.  

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/TABLA%20COMANDOS.png)

 
## DESCRIPCION PERIFERICOS Y ESPECIFICACIÓNES TECNICAS.

### CAMARA OV7670DS

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/CAMARA%20OV7670DS.jpg)

La cámara se encarga de la captura de imagen inicial de las 6 caras del cubo en su estado inicial para el posterior análisis de la posición de los colores.  

Las fotografías serán tomadas en formato YUV y resolución 640x480 para un total de 307.200 pixeles; su velocidad de funcionamiento estara determinado por la frecuencia de la señal de reloj XCLK, la cual determinara la frecuencia de la señal PCLK, HREF, VSYN.

Esta cámara no cuenta con memoria FIFO, por lo cual esta será implementada y diseñada con la ayuda de un computador.
 
La camara OV7670DS es un sensor de imagen CMOS de bajo voltaje que ofrece la funcionalidad completa de una cámara VGA de un solo chip y un procesador de imágenes en un paquete de tamaño pequeño.

la cámara proporciona imágenes de 8 bits de fotograma completo, submuestreados o en ventana en una amplia gama de formatos, controlados a través de la interfaz de bus de cámara en serie (SCCB).

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/especificaciones%20camara.png)

#                  Diagrama de bloques funcional.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/Diagrama%20de%20bloques%20funcional%20CAMARA.png)


CAJA FUNCIONAL (IN/OUT) Camara_Driver

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/diagrama%20de%20bloques%20camara.png)

# MEMORIA FIFO

La memoria FIFO es un tipo de memoria First Input First Output, cuya velocidad de almacenamiento de entrada sera determinada por la señal PCLK y la velocidad de lectura de la información sera determinada por la señal rd.

CAJA /IN/OUT) FIFO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/FIFO%20diagrama.jpg)

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/mapa%20memoria%20camara.png)

### SERVOMOTORES SG90

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/SG90.png)

 Se encargan del movimiento de intrada y salida de los brazos, ademas de los giros de 90 - 0 - (-90) grados de las pinzas del robot para el armado del cubo Rubik.   

Todos los servos disponen de tres cables, dos para alimentación Vcc y Gnd (4.8 a 6 [V]) y un tercero para aplicar el tren de pulsos de control, que hace que el circuito de control diferencial interno ponga el servo en la posición indicada.

La frecuencia usada para mandar la secuencia de pulsos al servomotor es de 50 Hz esto significa que cada ciclo dura 20 ms, Las duraciones de cada pulso se interpretan como comandos de posicionamiento del motor, mientras que los espacios entre cada pulso son despreciados.

Los servomotores funcionan por medio de la modulación por ancho de pulsos (también conocida como PWM, siglas en inglés de pulse-width modulation) de una señal o fuente de energía es una técnica en la que se modifica el ciclo de trabajo de una señal periódica (una senoidal o una cuadrada, por ejemplo), ya sea para transmitir información a través de un canal de comunicaciones o para controlar la cantidad de energía que se envía a una carga.

El ciclo de trabajo de una señal periódica es el ancho relativo de su parte positiva en relación con el período. Expresado matemáticamente:

                                                  D = τ/T 
    * D = es el ciclo de trabajo
    * τ = tao es el tiempo en que la función es positiva (ancho del pulso)
    * T = es el período de la función 

MOVIMIENTO SERVOMOTORES.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/servomotores.png)

DIAGRAMA DE TIEMPOS DEL SERVOMOTOR

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/DIAGRAMA%20DE%20TIEMPOS%20SERVO.png)

DIAGRAMA DE FLUJO SERVOMOTOR

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/DIAGRAMA%20FLUJO%20SERVOMOTOR.png)

CAJA DRIVER SERVOMOTORES

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/driver%20servomotor.png)


## MAPAS DE MEMORIA



Servomotores

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/mem_pwm.png)
 
## WISHBONE

Wishbone es la interfaz que permite la comunicación maestro-esclavo utilizada por el procesador LM32. Esta arquitetctura está diseñada para facilitar el tratamiento de los distintos periféricos del SoC. A continuación se muestra el esquema de conexión general de la interfaz; ésta fue implementada para los periféricos PWM y Cámara, además de la comunicación por UART.


![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/wishbone.png)
Conexiones del bus wishbone [Tomado de Datasheet]

## PLAN DE TRABAJO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/Plan%2520de%2520Trabajo.pdf.png)




