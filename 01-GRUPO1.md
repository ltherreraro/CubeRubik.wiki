# CUBO

## Integrantes del equipo de trabajo:

### 1 Lisseth Tatiana Herrera Rosero ltherrerar@unal.edu.co

### 2 Daniel Antonio Clavijo Sierra daclavijos@unal.edu.co

### 3 Daniel Alejandro Barreiro Herrera dabarreiroh@unal.edu.co
## Descripcion general del sistema:

## Funcion general del sistema:
- Por medio de la cámara OV2640 se tomara las 6 caras del cubo rubik, con estas imágenes se determinara el color y ubicación de cada una de las piezas del cubo.
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cubeclean.gif)

- Esta información se grabaría en una memoria SD.

- La información se enviará por medio de WIFI (MRF24WG0MA-MB) a un computador.

- La información llegará a un computador y se ingresará a el programa Cube explorer 5.13, este programa arrojará un algoritmo (archivo de texto) para resolver el cubo. Se enviaría esta información de regreso a al sistema.

- La información con los movimientos se guardaran en la memoria SD, es decir se almacenará alrededor de 480 bits.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Memoria.PNG)

- Finalmente esta información se enviara a los servo motores que realizarán los movimientos correspondientes.


 
## Descripción de la caja Funcional  (in/out)

SERVOMOTOR AR-3606HB/MB
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/servomotor.png)

CAMARA MOSFET OV2640/MB
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/image.png)


WIFI: MRF24WG0MA/MB

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/WIFI-diagrama%20bloques.JPG)

Micro SD

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Bloqmemory.png)
## Mapa de memoria:
WIFI: MRF24WG0MA/MB
##
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/WIFI-mapa%20memoria.JPG)

## Cronograma De Trabajo
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cronograma.JPG)
