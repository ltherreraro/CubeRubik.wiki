# Rubik's Cube Assemble Machine

## Integrantes del equipo de trabajo:

### 1 Julian Andres Ferro Casas jaferroc@unal.edu.co

### 2 David Felipe Nieto dfnietoa@unal.edu.co


## Especificaciones
* Tener cuatro brazos controlados por servomotores, que puedan agarrar y soltar el cubo y girar individualmente cada cara de este, de izquierda a derecha.
* Por medio de comandos, enviados por puerto serial, controlar distintas funcinones del sistema, tales como, soltar el cubo, agarrar el cubo, mover un determinado brazo, de izquierda, derecha, centro, atras y adelante, calibrar la señal del pwm, y tomar una fotografia.
* A travez del comando tomar foto, enviar los datos de la imagen a travez del puerto serial y guardarlos en un archivo blanco.
* Usar los brazos del sistema con el fin tener una buena captura de cada cara individual del cubo.
* Por medio de un programa externo, procesar la imagen y obtener el algoritmo para resolver el cubo.
* Usar los comandos para mover el cubo, siguiento las instrucciones obtenidas por el algoritmo.

## Componentes usados.
### Servomotor
* Referencias SG90S
* Información técnica https://engineering.tamu.edu/media/4247823/ds-servo-mg90s.pdf
* Protocolo de comunicaciones PWM.
#### Diagrama estructural PWM.
El driver del servomotor consta de una señal pwm, esta señal de periodo t=20 ms, donde su ciclo útil varia dependiendo de la posción requerida, según la hoja de datos, para la posición 0 grados "middle" se requiere un ciclo util de 1.5 ms. Para la posición 90 grados se requiere un ciclo útil de 2 ms "right". Para la posición -90 grados se requiere un ciclo útil de 1 ms "left".\
Todos los servomotores requieren de alimentación de 5 V, con una fuente que pueda suministrarle a cada uno una corriente minima de 150 mA. 
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/pwm.png)

#### Mapa de memoria y Bus Wishbone para PWM 
##### Mapa de memoria
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/mappwm.png)
#### Bus wishbone
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/wbpwm.png)

### Camara
* Referencias OV767O
* Información técnica https://www.voti.nl/docs/OV7670.pdf
* Pagina de compra http://www.mactronica.com.co/camara-ov7670-52213866xJM
#### Descripción del módulo
Este módulo está basado en un sensor de imagen de Omnivision OV760 (resolución de 8 Bits) que mejora la calidad de imagen mediante la reducción o la eliminación de la óptica de electrónica o defecto, tales como fijo patrón de ruido, la cola- floreciente, claro y de color estable de la imagen, además del polvo flotante. Cuenta con una cámara VGA, siendo la más económica que se puede encontrar en el mercado. Se puede usar para proyectos en donde se requiera una buena resolución de la imagen (de manera económica). Las imágenes son capturadas a través del sensor OV760 almacenándose en la memoria FIFO, dando el tiempo necesario a la CPU externa, lo cual permite una disponibilidad a través de un bus SCCB (que prácticamente es un I2C-RawRGB), RGB (GRB4:02:02, RGB565/555/444), YUV (4:2:2 ) y YCbCr (4:2:2), como las lí­neas del OV7670 que informan del barrido vertical (VSYNC) y horizontal (HREF). Por el contrario, las lí­neas de datos del OV7670 están conectadas al AL422 para almacenar en él la imagen capturada.  Es la salida de esta memoria FIFO, así­ como las lí­neas necesarias para controlar la lectura de la misma, las que son accesibles desde el conector del módulo. El usuario puede controlar totalmente la calidad de la imagen, formato de datos y el modo de transmisión, el proceso de procesamiento de imagen de funciones incluyendo las curvas de gamma, balance de blancos, la saturación, tonalidades cromáticas. Esta cámara es comúnmente usada para el control automático de exposición, control automático de ganancia, balance de blancos automático, eliminación automática de las rayas, calibración del nivel de negro automático de luz. Control de la calidad de imagen incluyendo la saturación de color, tonalidad, gamma, nitidez ANTI_BLOOM-ISP la cual tiene una función de compensación para eliminar el ruido y los pí­xeles de soporte muertos para una imagen de escala cuando haya pérdida de la luz de la lente compensación 50/60Hz de detección automática de saturación, (ajuste UV). Ajuste del borde para una mejora automática de ajuste de reducción de ruido."Descripción tomada de la página de compra".

#### Diagrama estructural camara.
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/camara.png)
##### Diagrama estructural FIFO.
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/fifo.png)
#### Mapa de memoria y Bus whisbone
##### Mapa de memoria
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/mapcamara.png)
##### Wishbone camara
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/wbcamara.png)

### Puerto Serial
Se usa el puerto serial USB que posee la board Nexys4, el cual es un conversor serial a +12 -12.\
La comunicación serial en este caso se hace por protocolo Uart, el cual se configura para enviar datos a 115200 baud.
### Mapa de memoria.
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/mapauart.png)

## Descripción del procesador LM32
EL procesador LM32 es un procesador de 32 bits, que usa la interfaz esclavo-maestro. Se usa el lenguaje de programación C o C++ para el manejo de software, donde el procesador posee un compilador para este tipo de lengujaes.
### Esclavos
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/esclavos.png)
### Lista de puertos.
*	input             clk
*	output 	      led
*	input             rst
*       input             uart_rxd 
*	output            uart_txd
*	inout   [7:0]   gpio0_io
*	input camara_href
*	input camara_vsync
*	input camara_pclk
*	input [7:0] camara_data_in
*	output camara_pwdn
*	output camara_xclk
*	output camara_rst
*	output [7:0] pwm
### Diagramas UML
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/02GRUPO2/Documentos/clases.png)

## Descripción de usuario
El sistema es un robot con 4 brazos controlados por servomotores, que permiten movimientos individuales de izquierda, derecha, atras y adelante.\
Las diferentes funciones del sistema son controladas por diferentes comandos:
### FF0000F0
Permite regresar todos los brazos a un estado donde el cubo esté totalmente suelto.
### FE0000F0
Permite agarrar el cubo con los 4 brazos.
### FD{#brazo}{acción}F0
Permite hacer acciones con el cubo. #brazo seleccióna uno de los 4 brazos, solo se puede seleccionar un solo brazo a la vez. "acción" elige lo que se desee hacer con el cubo, 00 derecha, 01 izquierda, 02 centro, 03 adelante y 04 atraz.
### FC0000F0
Toma una captura de imagen por medio de la cámara cuyos datos son enviados por el puerto serial y guardado en un archivo blanco.
### FB0000F0
Envía una señal de reset a la camara.
### FA{arguments}F0.
Permite calibración a los motores que manejan los brazos.