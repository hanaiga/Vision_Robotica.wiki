![portada](https://github.com/hanaiga/Vision_Robotica/blob/main/portada.png?raw=true)

## Descripción 

La práctica consiste en programar toda la lógica necesaria para permitir al robot Kobuki realizar la reconstrucción 3D a partir de un par de imágenes stereo, es decir, imagen derecha y izquierda. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/portada.png)

## Enlaces de interés 

La información acerca de la instalación y preparación del entorno se encuentra en el siguiente [enlace](https://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/3d_reconstruction). La práctica se va a desarrollar en la página [Unibotics](https://unibotics.org/academy/) de JdeRoboot Organization.


## Pre-procesamiento

Para empezar a realizar la practica es necesario obtener las imágenes de la camara derecha y izquierda. Para ello se puede utilizar el siguiente comando:

` imagen_L = HAL.getImage('left') `

` imagen_R = HAL.getImage('right') ` 

En la siguiente imagen se puede observar el resultado obtenido de la cámara izquierda y de la cámara derecha.

![stereo](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/stereo.png)


Lo primero que hay que hacer es obtener los bordes de la imagen sobre la que vamos a trabajar, en este caso, la imagen de la izquierda. Existen diversos filtros para obtener los bordes, en este caso se probó el filtro de Sobel y el filtro de Canny. Se ha optado por utilizar finalmente el filtro de Canny puesto que da como resultado unos bordes mas finos y más continuos mientras que el filtro de Sobel mantiene otra información aparte de los bordes. 

![sobel](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/sobelvscanny.png)



## Conclusiones 


Como se puede observar en los anteriores videos, gracias a las diversas implementaciones realizadas, se ha logrado el vehículo continúe circulando incluso cuando se enfrenta a obstáculos, retomando su trayectoria de manera efectiva y en un tiempo total de 45 segundos. Aunque este progreso es significativo, el tiempo de recorrido podría reducirse aún más mediante experimentación adicional con la velocidad lineal, angular y las constantes de ganancia. Además, otra posibilidad sería implementar el control integral junto con los otros controles ya implementados para mejorar aún más el rendimiento del vehículo en el circuito.


## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
_Para más información visita el siguiente_ [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/).
