En FreeCAD tenemos la oportunidad de dibujar croquis en 2D y realizar extrusiones para generar objetos en 3D. Este verano he estado intentando iniciarme en el diseño 3D con Fusion360 y esta es la manera en la que funciona, por lo que será interesante aprender a utilizar esta herramienta en FreeCAD.

## Retos propuestos

De igual manera que con la geometría constructiva, vamos a trabajar los retos de la asignatura para coger soltura con esta herramienta.

### Reto 1: Moneda Corazón SVG

Primero, necesitaremos hacer la moneda y el corazón en SVG. Utilizamos Inkscape para dibujarlo. Con la herramienta círculo creamos la moneda, y con la pluma de curvas de Bezier, el corazón. Una vez tenemos los nodos de la parte del corazon, podemos utilizar las herramientas de nodos para suavizar los nodos seleccionados. El resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-1-2.png)

Exportándolo a FreeCAD, podemos utilizar las herramientas de extrusión para ambos paths generados y crear dos piezas sólidas. Después, aplicamos una operación de resta del corazon a la ficha cilíndrica y el resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-1-1.png)

### Reto 2: Cabeza de robot

Primero, abrimos el sketcher y dibujaremos la cabeza del robot en el plano XY. Utilizando las herramientas de rectángulo y circunferencia creamos el contorno, la boca y los ojos. En este ejercicio no tenemos especificaciones de tamaños ni posiciones, por lo que la única restricción aplicada es la que coloca la cara del robot en el centro de los ejes:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-2-2.png)

Tras cambiar al menú parts y extruir, obtenemos el siguiente resultado:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-2-1.png)

### Reto 3: Pieza de mecano

Esta pieza de mecano ya la diseñamos en [uno de los retos anteriores](https://github.com/chuismiguel/Mecatronica-2022-2023/wiki/Work-3:-FreeCAD#reto-3-pieza-de-mecano), pero ahora debemos utilizar los croquis que, en mi opinión, facilitan mucho la creación de este tipo de piezas.

Primero, crearemos el boceto. En este las dimensiones sí son importantes, por lo que utilizaremos restricciones de todo tipo: tamaño, distancia, simetría, circunferencia...

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-3-2.png)

Como apreciamos en la imagen, realizamos restricciones de tamaño horizontal y vertical para el rectángulo. Una vez creada la primera circunferencia, la colocaremos en el centro del croquis, que también es el centro de la pieza gracias a la restricción de simetría. Hacemos su diámetro 3.3mm y la duplicamos cuatro veces a lo largo del mismo eje. Con restricciones de distancia las separamos 10cm entre ellas.

Ahora, pasamos al menú parts y extruimos, obteniendo el siguiente resultado:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-3-1.png)

### Reto 4: Soporte para móvil.

Para crear esta pieza hemos tenido que crear un sketch en el plano yz, ya que realizaremos la extrusión lateral. Para construir la figura, hemos utilizado la herramienta **polilínea**, y hemos realizado poco a poco el dibujo a mano alzada de lo requerido. Utilizando restricciones (simetría y distancia, prinipalmente) hemos colocado la figura de tal manera:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-4-3.png)

Añadiendo la última restricción de distancia para la altura de la pieza:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-4-2.png)

Y finalmente, cambiando al banco de trabajo **parts** y extruyendo:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-4-1.png)

### Reto 5: Ficha.

Para generar esta pieza, primero hemos creado el boceto en el plano XZ con las medidas especificadas. Hemos creado las líneas:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-3.png)

Para después ajustarlas usando restricciones de distancia, radio y de coincidencia:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-2.png)

Para conseguir el cuerpo completo alrededor del eje Z ha sido algo más complicado. Hemos tenido que utilizar la tool **Part Designer**, ya que esta incluye la herramienta revolución, que permite generar un cuerpo sólido a partir de un sketch girándolo y extruyéndolo sobre un eje. Para usar este banco de trabajo hemos tenido que crear un cuerpo activo, _body_, en el cual hemos arrastrado dentro el sketch para que perteneciera a él. Simplemente seleccionando el sketch en el menú lateral:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-menu.png)

podemos utilizar la herramienta revolute en el panel superior para crear la siguiente figura:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-1.png)

### Reto 6: Tope con tornillo y tuerca

Para esta pieza deberemos seguir varios pasos, realizar varios croquis y extrusiones junto con cortes. Primero, creamos el croquis para la base con el agujero central, aplicando las restricciones y medidas necesarias:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-6-7.png)

Procedemos a extruirla:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-6-6.png)

En la imagen anterior vemos como hemos seleccionado la cara donde vamos a hacer el agujero. De esta manera, al hacer un croquis, podemos utilizar como plano la cara de la figura, asegurándonos de que la circunferencia se realizará exactamente en el sitio donde la deseamos. Creamos las restricciones indicadas:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-6-5.png)

Y extruimos un cilindro hacia el centro de la pieza, para despues realizar la operación de corte:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-6-4.png)

Una vez hemos extruido el cilindro, cortamos:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-6-3.png)

Ahora, de nuevo seleccionaremos la cara superior de la pieza para poder crear el agujero de la tuerca en el sitio que lo necesitamos. Para restringir esta pieza hemos tenido que usar únicamente restricciones de distancia, ya que no funcionaba con restricciones de simetría alrededor de un eje. Creamos el rectángulo con las dimensiones adecuadas y lo separamos del centro de la pieza. Para realizar la simetría, hacemos que la distancia al eje desde uno de sus lados sea igual a la mitad de la longitud del bloque:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-6-2.png)

Y aplicando una técnica igual al del agujero del tornillo podemos crear el hueco de la tuerca. Como la tuerca va a estar incrustada ahi, es importante que la extrusión no sea mayor de 10mm, ya que crearía un agujero. El resultado de la pieza completa ha sido el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-6-1.png)


### Impresión 3D del soporte de tornillo.

De igual manera que hicimos con los retos de FreeCAD con geometría constructiva, vamos a imprimir la última pieza que hemos diseñado y probar si sus medidas son acordes a los de un tornillo y tuerca de métrica 4. Primero, lo añadimos al software de impresión 3D Cura:

![image](https://user-images.githubusercontent.com/78983070/195983281-85b4a98d-1530-40c8-bd78-9bb055936681.png)

Y tras 25 minutos de impresión, el resultado es el siguiente:

![WhatsApp Image 2022-10-15 at 14 33 16 (1)](https://user-images.githubusercontent.com/78983070/195986616-b36fff4c-3665-4b7f-a9fa-22e26011aacd.jpeg)

En esta foto vemos como la tuerca ha entrado perfectamente. Aquí lo vemos con el tornillo de 12mm incrustado:

![WhatsApp Image 2022-10-15 at 14 33 16](https://user-images.githubusercontent.com/78983070/195986636-2b58f78c-0322-4108-8d5a-3d5d93eb60c1.jpeg)





