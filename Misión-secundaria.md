Nuestra misión secundaria es la **estimación del riesgo de incendio** en la zona sobre la que lanzamos nuestro CanSat. Esto lo conseguimos usando dos métodos que, combinados nos dan una estimación del riego de incendio muy precisa.

El **primer método es gráfico** y utilizamos para ello una técnica mundialmente reconocida: el análisis del índice de Exceso de Varde Normalizado(NExV), 
a partir del cual obtenemos el riesgo de incendio visualmente, gracias a fotos tomadas en una mini cámara con una SD de 32GB. El segundo método se basa
en la obtención de medidas in situ de la humedad del combustible fino muerto en la zona registrada por la cámara.

Para la realización del primer método, antes del lanzamiento del CANSAT al aire, encendemos la cámara en modo de video, para posteriormente, 
después del aterrizaje leer el contenido de la tarjeta mediante un lector usb. Después en el programa gratuito VLC, sacamos fotogramas en formato .TIFF 
que pasamos por un código en Python diseñado por el miembro del equipo-David Flores Díaz, algoritmo que ejecutamos dentro de la consola de Python de QGIS 
puesto que utiliza extensiones de este programa. Este código lo que hace es extraernos el NExG de la imagen .tiff, que nos devuelve una imagen una escala de grises específica. A esto le ponemos la paleta cromática de análisis forestal RdYlGn que va de rojo a verde. Y finalmente activamos el histograma para marcar más las diferencias de colores. Todo esto dentro del programa QGIS.De esta manera el usuario en la estación de tierra puede visualizar de manera sencilla en la imagen real el riesgo de incendio desde el rojo pasando al verde.

**Fotograma de la zona de estudio:**
![Fotograma de la zona de estudio](https://github.com/DavidFloresDiazz/CANSATStratosense/assets/167525138/c049ac37-df80-4b06-8c59-5e8837434c97)

**Imagen anterior procesada mediante nuestro algoritmo, extracción del NExG y aplicada paleta RdYlGn**
![Imagen anterior procesada mediante nuestro algoritmo, extracción del NExG y aplicada paleta RdYlGn](https://github.com/DavidFloresDiazz/CANSATStratosense/assets/167525138/571cf6dc-a5e4-4b63-b0e6-207cb34c4282)

El **segundo método de estimación del riesgo de incendio** en la zona objeto de estudio es el siguiente: nuestro CanSat una vez que aterriza actúa como una sonda midiendo y 
emitiendo en tiempo real datos de humedad del aire y temperatura a ras de suelo, esos datos son el input de nuestro algoritmo (escrito por otro miembro 
del equipo-Carlos Casas) para estimar la humedad del combustible fino muerto computando a través de los datos ofrecidos por el Ministerio 
de Medio Ambiente y corrigiendo los valores dependiendo de la hora del dia, mes, exposición y orientación del lugar (estos datos los coge automáticamente del equipo del usuario o estación de tierra). Esto, sumado a unos cálculos (muy largos para este documento), nos dan ese índice. 
A continuación las tablas del INIA que utiliza el Ministerio de Medio Ambiente que hemos usado para computar nuestros datos.

![CombFinoMuerto](https://github.com/DavidFloresDiazz/CANSATStratosense/assets/167525138/2274eab6-9896-4ebb-b965-ec81c35677cf)
