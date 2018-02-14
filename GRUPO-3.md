# CUBO

## Integrantes del equipo de trabajo:

### 1 MARIA CAMILA TERESA ABRIL BUITRAGO (mtabrilb@unal.edu.co)

### 2 HAROLD FRANCISCO CAMPOS PATIÑO (hfcamposp@unal.edu.co)

### 3 SERGIO ANDRES LOZANO AVILA (sealozanoav@unel.edu.co)



**DESCRIPCIÓN GENERAL DEL SISTEMA** 


El proyecto consiste en un robot con la capacidad para solucionar cubos Rubik automáticamente, este robot emplea 4 pinzas, 8 servo motores sg90 controlado por PWM, engranajes, una cámara OV2640DS de 2MP, un servo controlador pololu mini de 12 canales, una memoria sd e inteligencia artificial, la cual se encargará de determinar los pasos necesarios para la solución del cubo Rubik. 


**DESCRIPCION GENERAL DE LOS PERIFERICOS**  


*CAMARA OV2640DS: La cámara se encarga de la captura de imagen inicial de las 6 caras del cubo en su estado revuelto para el posterior análisis de la posición de los colores.   

*MEMORIA SD: Esta memoria se empleará para el almacenamiento de las imágenes tomadas por la cámara o para almacenar la información necesaria para la solución del cubo Rubik, emplea protocolo SCCB (serial camera control bus).   

*SERVOMOTORES sg90: Se encargan del movimiento de los brazos o pinzas del robot para el armado del cubo Rubik.   

*SERVOCONTROLADOR POLOLU MINI DE 12 CANALES: Se encarga de controlar los servomotores.  

*MODULO BLUETOOTH: Se empleara para intercambiar informacion entre el modulo bluetooth y la FPGA utilizando el protocolo de comunicación UART.

*UART: Son las siglas en inglés de Universal Asynchronous Receiver-Transmitter, en español: Transmisor-Receptor Asíncrono Universal, se encarga de controlar los puertos y dispositivos serie.

  
**DESCRIPCION CAJAS FUNCIONALES (IN/OUT)** 

PROTOCOLO SPI

El protocolo SPI se compone de un bus de cuatro lineas las cuales son:

-Reloj (CLK).

-Master-Out, Slave-In (MOSI).

-Master-In, Slave-Out (MISO).

-Chip Select (CS).

La linea de reloj CLK es generada por el dispositivo maestro para sincronizar el intercambio de datos. La linea marcada como MOSI es la linea por medio de la cual el dipositivo maestro le envia datos al esclavo. La linea marcada como MISO permite el envio de datos desde el esclavo hacia el maestro. CS suspende o permite la comunicación entre el Maestro y el Esclavo.

MEMORIA MICRO SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/sd.png)
  
CAMARA OV2640SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/camara.png)

MODULO BT

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/bluetooth%201.png)

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/bluetooth%202.png)

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/bluetooth%203.png)

UART

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/UART.png)
 
**PLAN DE TRABAJO**

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/Plan%2520de%2520Trabajo.pdf.png)