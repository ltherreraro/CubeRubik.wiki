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
#Servomotor: Se escogió un servomotor AR-3606HB por ser un motor de rapida (71RPM) y continua rotación (360°) que además posee una fuerza considerable para este tipo de aplicaciones (0.66 N-m).

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/specificationservo.png)
 

Camara: Se escogió una camara OV2640 una camara de 2MP que provee una salida de 8 bits en 4 diferentes formatos y que se comunica a traves de puerto serial siendo una Serial Camera Control Bus (SCCB)

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/specificationcamera.png)


Diagrama de bloques camara.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Diagramadebloquescamara.png)

## Descripción de la caja Funcional  (in/out)

SERVOMOTOR AR-3606HB
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/servo.png)

CAMARA MOSFET OV2640
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/CAMERAOV2640.png)
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/CAMERA20.png)


WIFI: MRF24WG0MA/MB

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/WIFI-diagrama%20bloques.JPG)

Micro SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Bloqmemory.png)
## Mapa de memoria:

Camara

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MAPACAM.png)




WIFI: MRF24WG0MA/MB

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/WIFI-mapa%20memoria.JPG)


Micro SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/mapamemoria.PNG)

Servo Motores

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/memoriaServo.png)


## Cronograma De Trabajo
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cronograma.JPG)
