![portada](https://github.com/hanaiga/Vision_Robotica/blob/main/portada.png?raw=true)

## Descripción 

La práctica consiste en ejecutar un control reactivo PID que sea capaz de seguir una línea pintada en el circuito. Para ello, hay que programar un vehículo de Fórmula1 para que siga la línea pintada en el circuito. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/cabecero.png)

## Enlaces de interés 

La información acerca de la instalación y preparación del entorno se encuentra en el siguiente [enlace](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/follow_line/). La práctica se va a desarrollar en la página [Unibotics](https://unibotics.org/academy/) de JdeRoboot Organization.  

## Pre-Procesamiento

Para poder comenzar con la práctica el primer paso es importar los módulos que se van a utilizar para ejecutar el programa. En este caso se han utilizado los siguientes módulos: 

`from GUI import GUI`

`from HAL import HAL`

`import cv2 as cv`

`import numpy as np`

`import math`


Una vez importados los módulos comenzamos con el procesamiento de las imágenes y para obtener las mismas hay que utilizar la siguiente instrucción: 

`img = HAL.getImage()`



La primera imagen que obtenemos es la que se se puede observar a continuación, donde se puede observar que la línea que tiene que seguir el vehículo destaca debido a su color rojo. 

![img](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/img1.jpg)

Dado que el objetivo es seguir la línea en la imagen, optaremos por utilizar un filtro de color para segmentar la línea. Aunque una opción común es convertir la imagen al espacio de color HSV, en este caso se ha optado por utilizar el espacio de color RGB.

Antes de aplicar el filtro de color, es necesario convertir la imagen del formato BGR (que es el formato predeterminado utilizado por OpenCV) al formato RGB, ya que se va a trabajar con este último.

Una vez que la imagen está en el formato RGB, se define un rango de valores que representen el color rojo en el espacio RGB. Luego, se aplica este filtro de color sobre la imagen para segmentar la región que contiene la línea roja.

Tras experimentar con el rango de color hasta dar con el adecuado, la imagen resultante se puede observar a continuación, donde se ha conseguido eliminar todos los otros elementos y mantener solo los píxeles pertenecientes a la línea.

![img_segmentada](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/img_segmentada.jpg)



Para la tarea de seguimiento de la línea, es necesario encontrar el centro de dicha línea para usarlo de guía para el vehículo, para ello se puede utilizar la función _findContours()_ de OpenCV. 

`contornos, _ = cv.findContours(img_Segmentada, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE)`



Una vez calculados los contornos hay que encontrar el contorno más grande y posteriormente calcular su momento para quedarnos con las coordenadas del centroide, el cual representaremos sobre la imagen para que sirva como guía. 

`cv.circle(img, (cord_x_contorno, cord_y_contorno), 5, (0, 255, 0), -1)`

`cv.drawContours(img, [contorno_grande], -1, (0, 255, 0), 2)`


![centroide linea](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/centroide.jpg)


Una vez obtenido el centroide de la línea, hay determinar el centro de la imagen para compararlo continuamente con el centroide de la línea. Esto nos permitirá asegurarnos de que el vehículo permanezca en la línea. En este caso, la imagen tiene un tamaño de 640x480 píxeles, por lo tanto, el centro de la imagen se encuentra en las coordenadas (320, 240). Estas coordenadas se utilizan como referencia constante del centro de la imagen, lo que nos ayuda a guiar el vehículo y mantenerlo en la trayectoria correcta.

`img = HAL.getImage()`

`alto = img.shape[0]`

`ancho = img.shape[1]`

`cv.circle(img, (ancho/2, alto/2), 5, (255, 0, 0), -1)`

![centro_imag](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/centr_img.jpg)

Para asegurar una conducción adecuado del vehículo, nos enfocaremos en el punto más alejado de la línea, es decir, en el horizonte. De esta manera, podremos anticipar las trayectorias del vehículo y tomar las decisiones apropiadas. Para centrar nuestra atención en una zona específica de la imagen, utilizaremos una Región de Interés (ROI). La ROI nos permitirá delimitar y enfocarnos en la parte de la imagen que contiene la información relevante para el seguimiento de la línea, lo que facilitará el control y la toma de decisiones del vehículo.


## Ejecución y Simulación

Para asegurar que el vehículo siga una línea recta y complete el circuito con éxito, es crucial abordar diversos aspectos. En primer lugar, el preprocesamiento desempeña un papel fundamental al detectar la línea, lo cual es esencial para que el vehículo mantenga su trayectoria. Además, aspectos como la velocidad de los controladores son igualmente importantes para garantizar un desplazamiento continuo y óptimo.

Durante el desarrollo, se llevaron a cabo numerosas pruebas con el objetivo de lograr una conducción óptima y eficiente. Estas pruebas implicaron la implementación y evaluación de diversas soluciones, así como la experimentación con diferentes parámetros, incluyendo los valores de ganancia proporcional \( Kp \), ganancia derivativa \( Kd \), velocidad lineal \( v \) y velocidad angular \( w \).

El proceso de optimización consistió en encontrar el equilibrio entre estos parámetros, con el fin de lograr una conducción fluida y precisa que permitiera al vehículo mantener su trayectoria a lo largo del circuito.


### Controlador Proporcional

Para comenzar con la resolución del problema, se implementó un controlador proporcional básico. Se comenzó experimentando con la velocidad lineal y la ganancia proporcional, ajustándolas gradualmente hasta lograr que el vehículo siga la línea sin generar oscilaciones. Con este enfoque se estableció una base para el control del vehículo y permitió avanzar hacia soluciones más refinadas. En el siguiente vídeo se pueden observar los resultados obtenidos.

[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/video_simulacion.png)](https://youtu.be/vEL75EiP_2E)


### Control en Curvas y Rectas 

Una vez implementado el control proporcional, se decidió aumentar la velocidad lineal para reducir el tiempo total de recorrido del vehículo en el circuito. Para ello, en tramos rectos, se fijó la velocidad angular en 0 para mantener una trayectoria recta y constante mientras que la velocidad lineal aumentó. Sin embargo, en las secciones curvas del circuito, se utilizó el control proporcional para ajustar la velocidad angular pero manteniendo la velocidad lineal constante. Esta estrategia permitió al vehículo adaptarse más al circuito y reducir un poco el tiempo total de recorrido. 

[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/video_simulacion.png)](https://youtu.be/A4QVVyf76nM)


### Controlador Proporcional y Derivativo
 
Con el objetivo de reducir aún más el tiempo total de recorrido y lograr una conducción más rápida y estable, se optó por implementar un control derivativo adicional al control proporcional ya establecido. Se llevaron a cabo varios experimentos ajustando tanto la ganancia proporcional \( Kp \) como la ganancia derivativa \( Kd \) hasta encontrar los valores óptimos. El siguiente vídeo muestran los resultados obtenidos.

[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/video_simulacion.png)](https://youtu.be/FKSe9lCcfGE)


### Control de Obstáculos

Para abordar el problema de los obstáculos o la pérdida de la línea, se implementó una solución que permite al vehículo recuperarse de manera más robusta. Para ello, cuando el vehículo no detecta la línea, se establece la velocidad lineal en cero y se utiliza la velocidad angular en la dirección almacenada en la iteración anterior para girar hasta que se vuelva a encontrar la línea y el vehículo pueda reanudar su trayectoria en el circuito. Esta estrategia mejora la robustez de la conducción, permitiendo al vehículo seguir con su trayectoria incluso después de enfrentarse a obstáculos o pérdidas momentáneas de la línea de seguimiento.


[![Watch the video](https://github.com/hanaiga/Vision_Robotica/blob/main/Follow_line/video_simulacion.png)](https://youtu.be/N87plIdhK9o)



## Conclusiones 


Como se puede observar en los anteriores videos, gracias a las diversas implementaciones realizadas, se ha logrado el vehículo continúe circulando incluso cuando se enfrenta a obstáculos, retomando su trayectoria de manera efectiva y en un tiempo total de 45 segundos. Aunque este progreso es significativo, el tiempo de recorrido podría reducirse aún más mediante experimentación adicional con la velocidad lineal, angular y las constantes de ganancia. Además, otra posibilidad sería implementar el control integral junto con los otros controles ya implementados para mejorar aún más el rendimiento del vehículo en el circuito.


## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
_Para más información visita el siguiente_ [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/).
