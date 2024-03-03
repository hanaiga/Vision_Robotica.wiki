![portada](https://github.com/hanaiga/Vision_Robotica/blob/main/portada.png?raw=true)

## Descripción 

La práctica consiste en ejecutar un control reactivo PID que sea capaz de seguir una línea pintada en el circuito. Para ello, hay que programar un coche de Fórmula1 para que siga la línea pintada en el circuito. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/cabecero.png)

## Enlaces de interés 

La información acerca de la instalación y preparación del entorno se encuentra en el siguiente [enlace](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/follow_line/). La práctica se va a desarrollar en la página [Unibotics](https://unibotics.org/academy/) de JdeRoboot Organization.  

## Pre-Procesamiento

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





En este caso, se hicieron experimentos con el rango de color hasta dar con el adecuado. La imagen resultante se puede observar a continuación, donde se ha conseguido eliminar todos los otros elementos y mantener solo los píxeles pertenecientes a la línea.

![img_segmentada](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/img_segmentada.jpg)



Para la tarea de seguimiento de la línea, nos interesa encontrar el centro de dicha línea para usarlo de guía para el coche. Para ello vamos a utilizar la función _findContours()_ de OpenCV la cual recibe como entrada la imagen deseada y los métodos que se desean utilizar. En este caso utilizaremos el modo _cv.RETR_EXTERNAL_ ya que solo nos interesa encontrar los contornos externos de la línea y el modo _cv.CHAIN_APPROX_SIMPLE_ que sería el método de búsqueda de contornos simple. 

`contornos, _ = cv.findContours(img_Segmentada, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE)`



Una vez calculados los contornos debemos buscar el contorno más grande, para ello utilizamos la función max() de OpenCV pasándole como argumentos los contornos calculados y que encuentre el contorno que tenga mayor área. Posteriormente, a ese contorno calculamos su momento para quedarnos con las coordenadas del centroide. 


Apartir del momento del contorno más grande obtenemos las coordenadas de su centroide y las representamos sobre la imagen para que nos sirvan como guía. 


`cv.circle(img, (cord_x_contorno, cord_y_contorno), 5, (0, 255, 0), -1)`

`cv.drawContours(img, [contorno_grande], -1, (0, 255, 0), 2)`



![centroide linea](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/centroide.jpg)

Ya tenemos el centroide de la línea pero debemos encontrar el centro de la imagen para poder comparar continuamente el centro de la línea con el centro de la imagen y hacer que coincidan para que el coche no se salga de la línea. Para obtener el centro de la imagen utilizamos la función shape() de OpenCV, la cual nos devuelve el alto y ancho de la imagen. En este caso la imagen tiene un tamaño de 640 x 480 por lo tanto, el centro será 320 x 240. Estas coordenadas las usamos para representar el centro de la imagen constantemente y que nos sirva como guía tambien. 

`img = HAL.getImage()`

`alto = img.shape[0]`

`ancho = img.shape[1]`

`cv.circle(img, (ancho/2, alto/2), 5, (255, 0, 0), -1)`

![centro_imag](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/centr_img.jpg)

Para poder conseguir que el coche mantenga un comportamiento adecuado, se va a centrar la atención en el punto más alejado de la línea, es decir en el horizonte, de esta manera nos podemos anticipar a las trayectorias del coche. Por lo tanto, para poder centrar la atención en una zona concreta de la imagen se utiliza la ROI, de esta manera se consigue algo parecido a la siguiente imagen. 


## Ejecución
Ya que queremos que el coche siga uba linea recta que no se salga y que termine el circuito, hay muchas coas que se tienen que tener en cuenta. Primero la parte de pre-procesamiento es muy importante que se encuentre la linea ya que va a ser pripordial para que el coche pueda mantener la trayectoria, luego otros cosos que tienen un papel muy importante son la velocidad de los controladores. 
En esta sección se van a presentar algunas de las muchas pruebas realizadas para conseguir una conducción continua, limpia y óptima. Las pruebas consistieron en implementar distintas soluciones y en probar distintas soluciones y parámetros, entre ellos el kp, kd, v y w.   


### Controlador Proporcional
en que consiste el copntrolador proporcila --> 


### Control de curvas y rectas 

--> se ha hecho lo siguiente para bla bla y mejorar el tiempo y bla bla 

### Controlador proporcional y derivativo

--> se añadid control derivativo 

### Control de choque

--> para mantener el coche siempre circulando hay que tener en cuenta cuando choca y así poder seguir con el cercuito y no tener q andar ejecutando 
constantemente


## Conclusiones 

como se puede observar en los resultados, gracias a las distintas implementaciones hemos conseguido reducir el tiempo de tal a tal y además hemos conseguido que el coche siga circulando aunque se tope con obstaculos y retome su trayectoria.


[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/gazebo_sim.jpg)](https://youtu.be/vEL75EiP_2E)
