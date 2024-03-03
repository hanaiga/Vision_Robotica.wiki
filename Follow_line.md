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

Para asegurar que el vehículo siga una línea recta y complete el circuito con éxito, es crucial abordar diversos aspectos. En primer lugar, el preprocesamiento desempeña un papel fundamental al detectar la línea, lo cual es esencial para que el vehículo mantenga su trayectoria. Además, aspectos como la velocidad de los controladores son igualmente importantes para garantizar un desplazamiento continuo y óptimo.

Durante el desarrollo, se llevaron a cabo numerosas pruebas con el objetivo de lograr una conducción óptima y eficiente. Estas pruebas implicaron la implementación y evaluación de diversas soluciones, así como la experimentación con diferentes parámetros, incluyendo los valores de \( Kp \) (ganancia proporcional), \( Kd \) (ganancia derivativa), \( v \) (velocidad lineal) y \( w \) (velocidad angular).

El proceso de optimización consistió en encontrar el equilibrio entre estos parámetros, con el fin de lograr una conducción fluida y precisa que permitiera al vehículo mantener su trayectoria a lo largo del circuito.


### Controlador Proporcional

Para empezar a abordar el problema se utilizó un controlador proporcional simple, donde en principio se fueron experimentando con la velocidad lineal \( v \)  y la ganancia proporcional \( Kp \)  hasta que el coche se estableció sobre la linea y no se poducían oscilacones. 

Para comenzar con la resolución del problema, se implementó un controlador proporcional básico. Se comenzó experimentando con la velocidad lineal \( v \) y la ganancia proporcional \( Kp \), ajustándolas gradualmente hasta lograr que el vehículo siga la línea sin generar oscilaciones. Con este enfoque se estableció una base para el control del vehículo y permitió avanzar hacia soluciones más refinadas. En el siguiente vídeo se pueden observar los resultados obtenidos.

[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/gazebo_sim.jpg)](https://youtu.be/vEL75EiP_2E)


### Control de curvas y rectas 

Una vez implementado el control proporcional, se decidió aumentar la velocidad lineal para reducir el tiempo total de recorrido del vehículo en el circuito. Para ello, en tramos rectos, se fijó la velocidad angular en 0 para mantener una trayectoria recta y constante mientras que la velocidad lineal aumentó. Sin embargo, en las secciones curvas del circuito, se utilizó el control proporcional para ajustar la velocidad angular pero manteniendo la velocidad lineal constante. Esta estrategia permitió al vehículo adaptarse más al circuito y reducir un poco el tiempo total de recorrido. 

[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/gazebo_sim.jpg)](https://youtu.be/A4QVVyf76nM)


### Controlador proporcional y derivativo
 
Con el objetivo de reducir aún más el tiempo total de recorrido y lograr una conducción más rápida y estable, se optó por implementar un control derivativo adicional al control proporcional ya establecido. Se llevaron a cabo varios experimentos ajustando tanto la ganancia proporcional \( Kp \) como la ganancia derivativa \( Kd \) hasta encontrar los valores óptimos. El siguiente video muestra los resultados obtenidos.

[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/gazebo_sim.jpg)](https://youtu.be/FKSe9lCcfGE)


### Control de obstáculos

Para abordar el problema de los obstáculos o la pérdida de la línea, se implementó una solución que permite al vehículo recuperarse de manera más robusta. Para ello, cuando el vehículo no detecta la línea, se establece la velocidad lineal en cero y se utiliza la velocidad angular en la dirección almacenada en la iteración anterior para girar hasta que se vuelva a encontrar la línea y el vehículo pueda reanudar su trayectoria en el circuito. Esta estrategia mejora la robustez de la conducción, permitiendo al vehículo seguir con su trayectoria incluso después de enfrentarse a obstáculos o pérdidas momentáneas de la línea de seguimiento.


[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/gazebo_sim.jpg)](https://youtu.be/N87plIdhK9o)

## Conclusiones 

Como se puede observar en los anteriores videos, gracias a las diversas implementaciones realizadas, se ha logrado el vehículo continúe circulando incluso cuando se enfrenta a obstáculos, retomando su trayectoria de manera efectiva y en un tiempo total de 45 segundos. Aunque este progreso es significativo, el tiempo de recorrido podría reducirse aún más mediante experimentación adicional con la velocidad lineal, angular y las constantes de ganancia. Además, otra posibilidad sería implementar el control integral junto con los otros controles ya implementados para mejorar aún más el rendimiento del vehículo en el circuito.

## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
_Para más información visita el siguiente_ [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/).
