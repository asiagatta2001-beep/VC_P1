Gatta Asia, CA24005D

Para esta tarea he utilizado las siguientes librerías:
• numpy → para la gestión y manipulación de matrices y arrays numéricos (píxeles de las imágenes).
• matplotlib.pyplot → para la visualización de imágenes y gráficos en Python.
• cv2 (OpenCV) → para el procesamiento de imágenes y videos, lectura/escritura, dibujo y manipulaciones de color.

Nota: En OpenCV (cv2) los colores se representan en BGR (Azul–Verde–Rojo), mientras que en matplotlib los colores están en RGB (Rojo–Verde–Azul).

1.	Crear una imagen con la textura de un tablero de ajedrez
Este programa genera y muestra un tablero de ajedrez de 8x8 usando las librerías numpy y matplotlib. La imagen se representa como una matriz de 800x800 píxeles, inicialmente toda blanca. Con dos bucles anidados se dibujan las casillas negras, alternando blanco y negro como en un tablero real. Cada casilla tiene un tamaño de 100x100 píxeles. Finalmente, el tablero se muestra en escala de grises con los ejes ocultos para una mejor visualización.
2.	Crear una imagen estilo Mondrian
Este programa genera una imagen inspirada en las obras de Piet Mondrian utilizando numpy, OpenCV y matplotlib. La imagen es un lienzo de 800x800 píxeles, inicialmente blanco. Con la función cv2.rectangle se rellenan varios recuadros con colores típicos (rojo, amarillo, negro, azul), mientras que cv2.line dibuja líneas negras gruesas que separan los recuadros, reproduciendo el estilo geométrico de Mondrian. La imagen se convierte de BGR a RGB y se muestra con matplotlib sin ejes.
3.	Hacer uso de las funciones de dibujo de OpenCV
Este programa genera una imagen inspirada en Mondrian usando numpy, OpenCV y matplotlib. La imagen es un lienzo blanco de 800x800 píxeles, sobre el cual se dibujan rectángulos principales de colores, círculos dispersos y líneas negras gruesas que separan las zonas. La imagen final se visualiza con matplotlib, convirtiendo los colores de BGR a RGB para su correcta visualización.
4.	Modificar un plano de la imagen
Este programa muestra cómo modificar canales de color individuales de una imagen usando numpy y OpenCV. La imagen inicial es de 200x200 píxeles completamente negra. Primero se muestra la imagen negra, luego el canal azul se ajusta a 255, haciendo la imagen completamente azul, y finalmente el canal rojo se ajusta a 255 combinándose con el azul para obtener magenta. Cada modificación se visualiza en un subplot, convirtiendo la imagen de BGR a RGB.
5.	Destacar tanto el píxel con el color más claro como con el color más oscuro de una imagen
Este programa utiliza OpenCV y matplotlib para encontrar y resaltar los píxeles más oscuros y más claros de una imagen. La imagen se carga en escala de grises para tener un solo valor de luminosidad por píxel. La función cv2.minMaxLoc identifica el píxel más oscuro y el más claro. La imagen se convierte a BGR para poder dibujar a color: los píxeles más oscuros se destacan con un círculo azul y los más claros con un círculo rojo usando cv2.circle. Finalmente, la imagen se muestra con matplotlib convirtiendo los colores a RGB.
6.	Hacer una propuesta pop art con la entrada de la cámara web o vídeo
Este programa crea un collage 3x3 al estilo Pop Art en tiempo real desde la cámara web usando OpenCV y numpy. La webcam se abre con cv2.VideoCapture(0) y el frame capturado se redimensiona para colocarlo en los nueve recuadros del collage. Cada recuadro aplica diferentes efectos sobre los canales de color (rojo, verde, azul) usando cv2.merge, creando variaciones típicas del estilo Pop Art. El collage se muestra en tiempo real con cv2.imshow, y al presionar ESC el programa termina liberando la cámara y cerrando todas las ventanas.
