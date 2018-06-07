# Laser-Cut Rubik's Cube Solving Robot

## Integrantes del equipo de trabajo:
* Óscar Julian Umaña B. (ojumanab@unal.edu.co).
* Juan Diego Ocampo M. (jdocampom@unal.edu.co).
* Raúl Felipe Morales R. (rafmoralesri@unal.edu.co).

## Especificaciones

* Reconocimiento de color y posición de cada pieza para determinar el estado inicial del cubo.
* Aplicación del algoritmo para resolver el cubo de manera que no sea necesario registrar el estado actual del mismo después de cada movimiento.
* Desarrollo del mecanismo que permite aplicar los algoritmos al cubo girando 90º una cara a la vez.

## 1) Módulo de Cámara
![lsy201 picture](https://user-images.githubusercontent.com/24497588/36355300-125b8d52-14af-11e8-905d-5bcbfc8026aa.jpg)
* Referencia: LinkSprite LS-Y201 Serial Port Camera Module
* Protocolo de comunicación: UART
* Datasheet: https://www.sparkfun.com/datasheets/Sensors/Imaging/1274419957.pdf 
* Precio: COP 120,000
* Enlace de compra: https://www.amazon.com/gp/product/B016PZIP3C

### Diagrama de Caja Negra 

_Cámara LS-Y201:_
![camera_fifo](https://user-images.githubusercontent.com/24497588/38167424-668b5b6c-34fa-11e8-9d1b-6ca6810e3e35.jpeg)

_Diagrama (Wishbone):_

![fifo_wb](https://user-images.githubusercontent.com/24497588/38204511-d72bd4a4-3668-11e8-9d24-5219edef2c93.jpeg)

_FIFO:_
![fifo](https://user-images.githubusercontent.com/24497588/38167425-669fcca0-34fa-11e8-8e62-26dce5439efc.jpeg)

_Mapa de memoria:_

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/04GRUPO4/Documentation/Camera/Mapa%20FIFO1.png)

### Descripción Funcional

_Camera Initialisation:_

![lsy-201 initialisation](https://user-images.githubusercontent.com/24497588/36355575-3aa82730-14b3-11e8-93bf-a688afc41a3a.png)

_Capture a JPEG Picture:_

![lsy-201 picture taking process](https://user-images.githubusercontent.com/24497588/36355576-3daba056-14b3-11e8-9459-bea21a07c0cc.png)

_Communication Protocol:_

![communication protocol](https://user-images.githubusercontent.com/24497588/38167385-f088b856-34f9-11e8-8d48-33e5fd97f587.jpg)

### Mapa de Memoria

<img width="804" alt="camera mm" src="https://user-images.githubusercontent.com/24497588/38167271-2ecf8254-34f8-11e8-8481-7ba615129152.png">

## 2) Módulo de Servomotores (PWM/GPIO)

![0002238_towerpro-mg996r-metal-gear-servo-motor](https://user-images.githubusercontent.com/24497588/36211943-a5ea9406-1170-11e8-99f3-9719c79c2da6.jpeg)

* Referencia: MG996R
* Protocolo de comunicación: PWM/GPIO
* Datasheet: www.electronicoscaldas.com/datasheet/MG996R_Tower-Pro.pdf
* Precio (unidad): COP 23,200
* Enlace de compra: https://www.ardobot.com/servomotor-mg996r-pi-oneria-metalica.html?___store=english&gclid=EAIaIQobChMI2L2Qytml2QIVEwaGCh2XgQbnEAQYASABEgJPOvD_BwE

## 2.1) PWM

Es una técnica que consiste en variar el ancho de pulso de una señal cuadrada de tensión con el objetivo de controlar la cantidad de potencia administrada a los componentes o elementos electrónicos conectados. 

![pwm](https://user-images.githubusercontent.com/24497588/36634356-4c36d664-1971-11e8-9213-10e0203d5ebb.png)

### Diagrama de Caja Negra

![pwm](https://user-images.githubusercontent.com/24497588/38167427-66d6b648-34fa-11e8-9618-018032b4c44d.jpeg)

_Diagrama (Wishbone):_

![pwm_wb](https://user-images.githubusercontent.com/24497588/38167426-66b5700a-34fa-11e8-8b88-114bf9d94f08.jpeg)

### Mapa de Memoria

<img width="626" alt="pwm mm" src="https://github.com/ltherreraro/CubeRubik/blob/master/HW/04GRUPO4/Documentation/Servos/Mapa%20pwm.png">

## 2.2) GPIO

Un GPIO es un pin genérico en un chip, cuyo comportamiento es controlable por el usuario en tiempo de ejecución. Estos pines GPIO no tienen ningún propósito especial definido, y no se utilizan de forma predeterminada. 

### Diagrama de Caja Negra

<img width="523" alt="gpio bb diagram" src="https://user-images.githubusercontent.com/24497588/36355333-8bf055c6-14af-11e8-984e-75421aa79ba2.png">

### Mapa de Memoria

<img width="842" alt="gpio mm" src="https://user-images.githubusercontent.com/24497588/38167272-2ee529c4-34f8-11e8-98bb-4db35bef5179.png">

## 3) Módulo de comunicación inalámbrica por Bluetooth

![hc-06 picture](https://user-images.githubusercontent.com/24497588/36355417-d82ea266-14b0-11e8-8b5f-611d9828ebea.jpg)

* Referencia: HC-06 Bluetooth Module
* Protocolo de comunicación: UART
* Datasheet: www.electronicoscaldas.com/datasheet/HC-Serial-Bluetooth-Products-User-Instructional-Manual_Wavesen.pdf
* Precio: COP 15,000
* Enlace de compra: https://articulo.mercadolibre.com.co/MCO-453222494-modulo-bluetooth-hc-06-arduino-_JM

### Diagrama de Caja Negra

![uart bb rev1](https://user-images.githubusercontent.com/24497588/36355493-14328448-14b2-11e8-9052-7f08852c1674.png)

### Descripción Funcional

_UART Tx:_

![tx flow](https://user-images.githubusercontent.com/24497588/36355572-2ec609aa-14b3-11e8-9d65-a4eca2a05919.png)

_UART Rx:_

![rx flow](https://user-images.githubusercontent.com/24497588/36355573-36d75220-14b3-11e8-97a7-9ded3299ca49.png)

### Descripción Estructural

_UART Tx:_

![tx structural](https://user-images.githubusercontent.com/24497588/36355590-7e09aa76-14b3-11e8-86a3-72c4ea375a7a.png)

_UART Rx:_

![rx structural](https://user-images.githubusercontent.com/24497588/36355589-7d342ca2-14b3-11e8-9924-e701ccb19739.png)

### Mapa de Memoria

<img width="843" alt="uart mm" src="https://github.com/ltherreraro/CubeRubik/blob/master/HW/04GRUPO4/Documentation/Camera/Mapa%20uart1.png">

## 4) Módulo de Memoria: SSD Interna Nexys4 (SPI)

* Referencia: S25FL032S
* Protocolo de comunicación: SPI
* Datasheet: https://github.com/ltherreraro/CubeRubik/blob/master/HW/04GRUPO4/Documentation/External%20Memory/002-00650_S25FL032P_32-Mbit_3.0_V_Flash_Memory_Dat-933047.pdf

El protocolo SPI (Serial Peripheral Interface) es un estándar de comunicaciones, usado principalmente para la transferencia de información entre circuitos integrados en equipos electrónicos. Este protocolo es un estándar para controlar casi cualquier dispositivo electrónico digital que acepte comunicación sincrónica.

### Diagrama de Caja Negra

_Protocolo SPI:_

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/04GRUPO4/Documentation/External%20Memory/Time%20diagram.png)

<img width="946" alt="spi black box" src="https://user-images.githubusercontent.com/24497588/38167217-5e6264c4-34f7-11e8-9132-57b178988904.png">

_SSD Interna Nexys4:_

<img width="860" alt="artix 7 spi" src="https://user-images.githubusercontent.com/24497588/38167216-5e4e8f1c-34f7-11e8-9aea-151a13d1ccb0.png">

### Mapa de Memoria

<img width="842" alt="spi mm" src="https://user-images.githubusercontent.com/24497588/38167274-2f0d2cd0-34f8-11e8-931c-4d4beb725b6c.png">

## 5) Plan de trabajo

<img width="935" alt="workplan" src="https://user-images.githubusercontent.com/24497588/38167387-f09e6390-34f9-11e8-9270-6e664843d535.png">