![portada](https://github.com/hanaiga/Vision_Robotica/blob/main/portada.png?raw=true)

## Descripción 

La práctica consiste en resolver un problema de autolocalización utilizando una cámara (por ejemplo la webcam o la cámara del móvil) a partir de balizas o marcadores de Aruco. Por ello, Se tratará el problema del Perspective-n-Point. 

![](https://github.com/hanaiga/Vision_Robotica/blob/main/autolocalizacion3d/aruco.png)

## Enlaces de interés 

La información acerca de la asignatura y de la práctica se encuentra en el siguiente [enlace](https://jderobot.github.io/RoboticsAcademy/exercises/). Esta práctica se va a desarrollar en python.  

## Calibración cámara
Para poder realizar la autolocalización de la cámara, es imprescindible que la cámara esté calibrada para poder asociar los puntos 3D del espacio a los píxeles de la imagen, para ello, el primer paso consiste en calibrar la cámara. 

Para este primer paso se van a utilizar los apuntes de la asignatura Visión 3D del profesor **José Miguel Buenaposada Biencinto**.

Para poder calibrar la cámara se van a utilizar una serie de imágenes de plantillas de ajedrez de tamaño 9x6, tomadas desde distintos ángulos y posiciones. Las imágenes utilizadas se encuentran en el siguiente [enlace](https://github.com/hanaiga/Vision_Robotica/tree/main/autolocalizacion3d/pattern). 

Primero debemos crear un array que contenga las coordenadas 3D de las esquinas de los cuadrados, sabiendo que el tamaño de cada cuadrado es de 22.4mm. Una vez creadas las coordenadas 3D hay que encontrar las coordenadas 2D, para ello utilizamos la función `cv2.findChessboardCorners()`
OpenCV y posteriormente `cv2.cornerSubPix()` para refinar la búsqueda de las esquinas. 

Teniendo las coordenadas 2D y 3D, utilizamos la función `cv2.calibrateCamera()` de OpenCv para calibrar la cámara. Esta función nos devolverá los parámetros **K**, **R** y **T** que necesitamos y los cuales almacenaremos para poder cargar la matriz de calibración sin tener que calibrar constantemente.   


![](https://github.com/hanaiga/Vision_Robotica/blob/main/autolocalizacion3d/esquinas.jpg).


## Marcador Aruco

Una vez que la cámara ya está calibrada hay que generar el marcador de Aruco el cual vamos a utilizar para detectar. En este caso se ha generado utilizando la siguiente [página web](https://chev.me/arucogen/) un marcador de `7x7_100` con `identificador = 0`. 

Antes de detectar el marcador de Aruco hay que seguir los siguientes pasos: 

1. `cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_7X7_100)` - Devuelve un diccionario predefinido del marcador Aruco elegido
2. `cv2.aruco.DetectorParameters()` - Obtener los parámetros del marcador 

Para detectar el marcador de Aruco y pintar sobre el mismo los ejes de referencia:

3. cv2.aruco.detectMarkers(gris, aruco_dic, parameters=parametros_aruco) - Devuelve las esquinas detectadas y el identificador del marcador
4. cv2.aruco.drawDetectedMarkers(frame, esquinas, borderColor=(0, 255, 0))  - Dibuja el contorno del marcador y las esquinas
5. cv2.aruco.estimatePoseSingleMarkers(esquinas, 0.1, intrinsecos, coef_dist) - Encontrar la posición de la cámara respecto del marcador            
6. cv2.drawFrameAxes(frame, intrinsecos, coef_dist, rvecs, tvecs, 0.01) - Dibujar los ejes de referencia sobre el marcador