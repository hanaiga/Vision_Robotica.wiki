![portada](https://github.com/hanaiga/Vision_Robotica/blob/main/portada.png?raw=true)

## Descripción 

La práctica consiste en ejecutar un control reactivo PID que sea capaz de seguir una línea pintada en el circuito. Para ello, hay que programar un coche de Fórmula1 para que siga la línea pintada en el circuito. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/cabecero.png)

## Enlaces de interés 

La información acerca de la instalación y preparación del entorno se encuentra en el siguiente [enlace](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/follow_line/). La práctica se va a desarrollar en la página [Unibotics](https://unibotics.org/academy/) de JdeRoboot Organization.  

## Follow_line

Para poder comenzar con la práctica el primer paso es importar los módulos que vamos a utilizar para ejecutar nuestro programa. En este caso se han utilizado los siguientes módulos: 

`from GUI import GUI`

`from HAL import HAL`

`import cv2 as cv`

`import numpy as np`

Una vez importados los módulos comenzamos con el procesamiento de las imágenes y para ello hay que utilizar la instrucción: 

`img = HAL.getImage()`

La primera imagen que obtenemos es la que se se puede observar a continuación, donde se puede observar que la línea que tiene que seguir el coche destaca por tener color rojo. 

![img](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/img1.jpg)

Como lo que nos interesa es seguir la línea y esta destaca por su color en rojo vamos a utilizar un filtro de color para segmentar y quedarnos con la línea solo. Una manera es convertir la imagen al espacio HSV para poder filtrar por color, pero en este caso se ha optado por utilizar el espacio RGB. Para ello, lo primero que hay que hacer es convertir la imagen de BGR al RGB, ya que el módulo de OpenCV carga la imagen así por defecto y a nosotros nos interesa el RGB.

`img = cv.cvtColor(img, cv.COLOR_BGR2RGB)`  

Posteriormente, para extraer el color, vamos a utilizar la función _inRange()_ de OpenCV la cual recibe dos argumentos de entrada que sería el valor de intensidad mínimo y el valor de intensidad máximo y la imagen deseada y devuelve una imagen binaria donde los pixeles blancos corresponden a los pixeles que cumplen con el rango de color establecido (que corresponderían en este caso a la línea roja) y los píxeles negro al resto de pixeles que no están en el rango. 

`min_rgb = np.array([200, 0, 0], dtype=np.uint8)`
`max_rgb = np.array([255, 100, 100], dtype=np.uint8)`
`img_Segmentada = cv.inRange(img_interes, min_rgb, max_rgb)`