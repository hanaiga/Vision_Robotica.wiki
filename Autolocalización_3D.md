![portada](https://github.com/hanaiga/Vision_Robotica/blob/main/portada.png?raw=true)

## Descripción 

La práctica consiste en resolver un problema de autolocalización basada en balizas utilizando una cámara (por ejemplo la webcam o la cámara del móvil) a partir de marcadores de Aruco. Por ello, Se tratará el problema del Perspective-n-Point. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/autolocalizacion3d/aruco.png)

## Enlaces de interés 

La información acerca de la asignatura y de la práctica se encuentra en el siguiente [enlace](https://jderobot.github.io/RoboticsAcademy/exercises/). Esta práctica se va a desarrollar en python.  

## Calibración cámara
Para poder realizar la autolocalización de la cámara, es imprescindible que la cámara esté calibrada para poder asociar los puntos 3D del espacio a los píxeles de la imagen, para ello, el primer paso consiste en calibrar la cámara y para ello se van a utilizar los apuntes de la asignatura Visión 3D del profesor **José Miguel Buenaposada Biencinto**.

Para poder calibrar la cámara se van a utilizar una serie de imágenes de plantillas de ajedrez de tamaño 9x6, tomadas desde distintos ángulos y posiciones.  

Primero debemos crear un array que contenga las coordenadas 3D de las esquinas de los cuadrados, sabiendo que el tamaño de cada cuadrado es de 22.4mm. Una vez creadas las coordenadas 3D hay que encontrar las coordenadas 2D, para ello utilizamos la función _cv2.findChessboardCorners()_
OpenCV y posteriormente _cv2.cornerSubPix()_ para refinar la búsqueda de las esquinas.

Teniendo las coordenadas 2D y 3D, utilizamos la función _cv2.calibrateCamera()_ de OpenCv para calibrar la cámara. Esta función nos devolverá los parámetros **K**, **R** y **T** que necesitamos y los cuales almacenaremos para poder cargar la matriz de calibración sin tener que calibrar constantemente.

Por lo tanto, los pasos a seguir para calibrar la cámara son los siguientes: 

1. `Obtener las coordenadas 3D y 2D                                                                                                                    `
2. `cv2.findChessboardCorners()  - Búsqueda de las esquinas                                                                                            `
3. `cv2.cornerSubPix()  - Refinar la búsqueda de esquinas                                                                                              `
4. `cv2.findChessboardCorners() - Calibrar la cámara                                                                                                   ` 

En la siguiente imagen se pueden observar las esquinas que ha encontrado la función de _cv2.findChessboardCorners()_ usando la función _cv2.drawChessboardCorners()_ para dibujar las mismas. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/autolocalizacion3d/esquinas.jpg).


## Marcador Aruco

Una vez que la cámara ya está calibrada hay que generar el marcador de Aruco que vamos a detectar. En este caso, se ha generado un marcador de `7x7_100` con `identificador = 0` utilizando la siguiente [página web](https://chev.me/arucogen/). 

Antes de detectar el marcador de Aruco hay que seguir los siguientes pasos: 

1. `cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_7X7_100) - Devuelve un diccionario predefinido del marcador Aruco elegido                          ` 
2. `cv2.aruco.DetectorParameters() - Obtener los parámetros del marcador                                                                                `  

Para detectar el marcador de Aruco, obtener su identificador y dibujar su contorno y esquinas:

3. `cv2.aruco.detectMarkers(gris, aruco_dic, parameters=parametros_aruco) - Devuelve las esquinas detectadas y el identificador del marcador            ` 
4. `cv2.aruco.drawDetectedMarkers(frame, esquinas, borderColor=(0, 255, 0)) - Dibuja el contorno del marcador y las esquinas                            ` 

**poner foto del aruco con la deteccion de contorno y esquinas**

## Perspective-n-Point

Una vez detectado el marcador de Aruco, hay que estimar la pose (posición y orientación) de la cámara en relación con la baliza, para ello se utiliza la técnica Perspective-n-Point (PnP) implementada en la función `cv2.solvePnP()` de OpenCV. A esta función se le tiene que proporcionar las coordenadas 3D del marcador, las esquinas detectadas del marcador `esquinas`, los parámetros intrínsecos de la cámara `intrinsecos` y los coeficientes de distorsión `coef_dist`. Se obtendrán los vectores de rotación `rvecs` y traslación `tvecs` que proporcionan la información de la posición y orientación de la cámara en relación con la baliza.

Una vez estimada la posición y orientación de la cámara podemos dibujar los ejes de referencia sobre el marcador utilizando la función `cv2.drawFrameAxes()`. Estos ejes representan la posición y orientación de la cámara en relación con la baliza.


Por lo tanto, para estimar la posición y orientación y dibujar los ejes de referencia sobre el marcador usas las siguientes funciones:

5. `cv2.solvePnP() - estimar la posición y orientación de la cámara                                                                                     `
6. `cv2.drawFrameAxes() - dibujar los ejes de referencia sobre el marcador                                                                              `

Finalmente, hay que representar el centro óptico de la cámara respecto del marcador en el espacio 3D. Para obtener el centro óptico de la cámara hay que recurrir a los vectores `rvecs` y `tvecs` que hemos obtenido al resolver el problema de PnP. El centro óptico se calcularía de la siguiente manera:

7. `R = cv2.Rodrigues(rvec) - Conversión de Rodrigues de la matriz de rotación                                                                          `
8. `centro_optico = (-R[0].T @ tvec) - cálculo del centro óptico                                                                                        `
   
   
## Resultados Autolocalización 3D

Una vez que la cámara está calibrada y se ha obtenido la posición y orientación de la misma con respecto al marcador, es importante visualizar el centro óptico en el espacio 3D en cada frame. Esto se logra representando el centro óptico como un punto negro en el espacio 3D. Además, para visualizar la perspectiva de la cámara, se proyecta una pirámide que tiene en cuenta la orientación de la cámara.

Además de representar el centro óptico, es útil visualizar la trayectoria de la cámara a medida que se mueve alrededor del marcador. Esto proporciona una comprensión visual de cómo cambia la posición de la cámara con el tiempo y cómo se relaciona con el marcador en el espacio 3D.


**añadir el video **

## Ejecutar algoritmo

Para ejecutar el algoritmo de autolocalización hay que utilizar el siguiente comando: 

` python .\autoLocalization.py --calibrate=True --camera=ip --ipid=http://192.168.1.144:8080/video                                                    `

* En `--calibrate` hay que especificar **True** que indicaría calibrar cámara o **False** que indicaría lo contrario. 

* En `--camera` hay que especificar **webCam** para utilizar la webcam del portátil o **ipCam** para utilizar una cámara IP. 

* En `--IPid` si se ha seleccionado webcam hay que introducir el **identificador** de la cámara, en caso contrario, introducir la ** Dirección IP y puerto** de la cámara IP. 


# Conclusiones

Parte de la complejidad de esta práctica radica en la calibración precisa de la cámara, lo cual requiere una cantidad significativa de imágenes de la plantilla de ajedrez. Aumentar el número de imágenes de la plantilla podría mejorar la precisión de la calibración, pero también aumentaría el costo computacional del proceso.

Otra parte desafiante de la práctica es la representación de la pirámide de proyección de la cámara. Esta representación debe mantener una relación precisa con los cambios de orientación de la cámara para reflejar con precisión la perspectiva de la cámara en el espacio 3D.

Además, es importante actualizar y gestionar adecuadamente las representaciones visuales de la trayectoria de la cámara. Esto implica actualizar continuamente la representación de la trayectoria a medida que la cámara se mueve alrededor del marcador, así como borrar las representaciones anteriores para evitar la acumulación de elementos visuales en la escena. Este proceso debe realizarse de manera eficiente para evitar un exceso de consumo de recursos computacionales.


## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
_Para más información visita el siguiente_ [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/).

