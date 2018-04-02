# CUBO

## Integrantes del equipo de trabajo:

### 1 Lisseth Tatiana Herrera Rosero ltherrerar@unal.edu.co

### 2 Daniel Antonio Clavijo Sierra daclavijos@unal.edu.co

### 3 Daniel Alejandro Barreiro Herrera dabarreiroh@unal.edu.co
## Funcion general del sistema:
- Por medio de la cámara OV2640 se tomara las 6 caras del cubo rubik, con estas imágenes se determinara el color y ubicación de cada una de las piezas del cubo.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cubeclean.gif)

- Esta información se grabaría en una memoria SD.

- La información se enviará por medio de WIFI (MRF24WG0MA-MB) a un computador.

- La información llegará a un computador y se ingresará a el programa Cube explorer 5.13, este programa arrojará un algoritmo (archivo de texto) para resolver el cubo. Se enviaría esta información de regreso a al sistema.

- La información con los movimientos se guardaran en la memoria SD, es decir se almacenará alrededor de 480 bits.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Memoria.PNG)

- Finalmente esta información se enviara a los servo motores que realizarán los movimientos correspondientes.

## Descripción de perifericos del sistema
- Servomotor: Se escogió un servomotor futaba 3003 de continua rotación (180°). Los servos se controlan aplicando una señal PWM por su cable de control. Para posicionar el servo hay que aplicar una señal periódica, de 50Hz (20ms de periodo). La anchura del pulso determina la posición del servo. Si la anchura es de 2.3ms, el servo se sitúa en un extremo y si la anchura es de 0.3ms se sitúa en el opuesto.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/controlservo.jpg)

- Camara: Se escogió una camara OV7670 una camara de 2MP que provee una salida de 8 bits en 6 diferentes formatos (UXGA, SVGA,CIF, RAW, RGB 565/555 ) y  se comunica a través de puerto serial siendo una Serial Camera Control Bus (SCCB)
## Descripción Diagrama estructural  (in/out)
SERVOMOTOR FUTABA 3003

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/bloqueservos.jpg)

CAMARA MOSFET OV2640

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Funcionalcamara.png)

FIFO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/fifo.png)

## Descripción de la caja Funcional  (in/out)

SERVOMOTOR FUTABA 3003

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/servo.png)

CAMARA MOSFET OV2640

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/camara.png)


WIFI: MRF24WG0MA/MB

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Bloques%20Wifi%20Interno.JPG)

Micro SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Bloqmemory.png)
## Mapa de memoria:

Camara


![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MEMORIAC.png)

Servo Motores

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MEMOP.png)




WIFI: MRF24WG0MA/MB

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MapaMemoria%20WIFI.JPG)


Micro SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/mapamemoria.PNG)

Conexion mediante puente Wishbone
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/wishbourne.PNG)


## Cronograma De Trabajo
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cronograma.JPG)
