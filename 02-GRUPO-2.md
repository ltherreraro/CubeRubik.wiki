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

