![portada](https://github.com/hanaiga/Vision_Robotica/blob/main/portada.png?raw=true)

## Descripción 

La práctica consiste en programar toda la lógica necesaria para permitir al robot Kobuki realizar la reconstrucción 3D a partir de un par de imágenes stereo, es decir, imagen derecha y izquierda. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/portada.png)

## Enlaces de interés 

La información acerca de la instalación y preparación del entorno se encuentra en el siguiente [enlace](https://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/3d_reconstruction). La práctica se va a desarrollar en la página [Unibotics](https://unibotics.org/academy/) de JdeRoboot Organization.


## Puntos de interés

Para empezar a realizar la practica es necesario obtener las imágenes de la camara derecha y izquierda. Para ello se puede utilizar el siguiente comando:

` imagen_L = HAL.getImage('left') `

` imagen_R = HAL.getImage('right') ` 

En la siguiente imagen se puede observar el resultado obtenido de la cámara izquierda y de la cámara derecha.

![stereo](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/stereo.png)


Lo primero que hay que hacer es obtener los bordes de la imagen sobre la que vamos a trabajar, en este caso, la imagen de la izquierda. Existen diversos filtros para obtener los bordes, en este caso se probó el filtro de Sobel y el filtro de Canny. Se ha optado por utilizar finalmente el filtro de Canny puesto que da como resultado unos bordes mas finos y más continuos mientras que el filtro de Sobel mantiene otra información aparte de los bordes. 

![sobel](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/sobelvscanny.png)

Una vez obtenidos los bordes de la imagen, hay que almacenar dichos pixeles puesto que van a ser nuestros puntos de interés. En este caso se recorre la imagen y se almacenan en un array los pixeles que sean mayores de cero puesto que pertenecerían a los bordes. 

Para reducir además el tiempo de cómputo, se van a seleccionar de manera aleatoria una serie de esos puntos, que son los que se van a utilizar en la reconstrucción 3D. 

**meter foto donde se ven los puntos **

## Proyección del rayo

Una vez seleccionados los puntos de interés, el siguiente paso es obtener el rayo de proyección de la cámara sobre la que estamos trabajando, es decir, la izquierda en este caso. Este rayo es el que se va a proyectar sobre la otra cámara y establecerá la línea epipolar. 
Algunos de los comandos utilizados son los siguientes:

`HAL.getCameraPosition('left') #Obtener la posición de la cámara`
 
`HAL.graficToOptical('left', punto_3d) #Pasar de coordenadas imagen a coordenadas cámara`

` HAL.backproject('left', punto_camara) #Retroproyección`
 

## Línea epipolar 

El término de "línea epipolar", relacionado con la geometría epipolar,  se refiere a la línea en la imagen de una cámara donde se proyecta el rayo desde un punto en el espacio 3D que se está observando con otra cámara.

La geometría epipolar describe la relación geométrica entre dos cámaras que están observando la misma escena desde distinto ángulo y se basa en el plano epipolar, que es el plano que contiene la línea que ven de ambas cámaras. 

Por lo tanto, dado el rayo de proyección de una cámara, se calcula la línea epipolar correspondiente en la imagen de la otra cámara (cámara derecha). Dicha línea epipolar representa todas las posibles posiciones en las que el punto observado en la cámara izquierda podría aparecer en la imagen de la cámara derecha.

En este caso, una vez obtenido el rayo de proyección de la cámara izquierda, lo vamos a utilizar para obtener la línea epipolar en la otra cámara, puesto que sobre la misma se van a encontrar los puntos homólogos. Para ello, lo primero que hay que hacer es obtener dos puntos de la cámara izquierda y posteriormente encontrar la línea recta que une esos puntos. Esa línea recta será nuestra máscara la cual aplicaremos a la imagen de la cámara derecha para obtener los pixeles de la imagen que estén solo en esa franja. 

Como se puede observar en la siguiente imagen, para cada punto se utiliza el rayo obtenido de la cámara izquierda para encontrar la máscara de la línea epipolar. 

![mascara](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/mascara_linea.png)

En la siguiente imagen se puede observa el resultado de aplicar la máscara de la línea a la imagen obtenida de la cámara derecha, obteniendo así la línea epipolar sobre la cual se van a buscar los puntos homólogos de los puntos seleccionados de manera aleatoria en la imagen de la cámara izquierda. 

![mascara](https://github.com/hanaiga/Vision_Robotica/blob/main/imags_reco3D/linea_epipolar_punto.png)

_Para obtener la línea final se utilizó finalmente el algoritmo cv.bitwise_and de OpenCV pero también se obtuvo la máscara utilizando np.where de Numpy y aunque la línea se obtiene perfectamente, los resultados finales sorprendentemente se ven afectados._

**# decir algo de la franja epipolar**

## Conclusiones 


Como se puede observar en los anteriores videos, gracias a las diversas implementaciones realizadas, se ha logrado el vehículo continúe circulando incluso cuando se enfrenta a obstáculos, retomando su trayectoria de manera efectiva y en un tiempo total de 45 segundos. Aunque este progreso es significativo, el tiempo de recorrido podría reducirse aún más mediante experimentación adicional con la velocidad lineal, angular y las constantes de ganancia. Además, otra posibilidad sería implementar el control integral junto con los otros controles ya implementados para mejorar aún más el rendimiento del vehículo en el circuito.


## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
_Para más información visita el siguiente_ [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/).
