En FreeCAD tenemos la oportunidad de dibujar croquis en 2D y realizar extrusiones para generar objetos en 3D. Este verano he estado intentando iniciarme en el diseño 3D con Fusion360 y esta es la manera en la que funciona, por lo que será interesante aprender a utilizar esta herramienta en FreeCAD.

# Retos propuestos

De igual manera que con la geometría constructiva, vamos a trabajar los retos de la asignatura para coger soltura con esta herramienta.

## Reto 1: Moneda Corazón SVG

Primero, necesitaremos hacer la moneda y el corazón en SVG. Utilizamos Inkscape para dibujarlo. Con la herramienta círculo creamos la moneda, y con la pluma de curvas de Bezier, el corazón. Una vez tenemos los nodos de la parte del corazon, podemos utilizar las herramientas de nodos para suavizar los nodos seleccionados. El resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-1-2.png)

Exportándolo a FreeCAD, podemos utilizar las herramientas de extrusión para ambos paths generados y crear dos piezas sólidas. Después, aplicamos una operación de resta del corazon a la ficha cilíndrica y el resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-1-1.png)

## Reto 2: Cabeza de robot

Primero, abrimos el sketcher y dibujaremos la cabeza del robot en el plano XY. Utilizando las herramientas de rectángulo y circunferencia creamos el contorno, la boca y los ojos. En este ejercicio no tenemos especificaciones de tamaños ni posiciones, por lo que la única restricción aplicada es la que coloca la cara del robot en el centro de los ejes:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-2-2.png)

Tras cambiar al menú parts y extruir, obtenemos el siguiente resultado:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-2-1.png)

## Reto 3: Pieza de mecano

Esta pieza de mecano ya la diseñamos en [uno de los retos anteriores](https://github.com/chuismiguel/Mecatronica-2022-2023/wiki/Work-3:-FreeCAD#reto-3-pieza-de-mecano), pero ahora debemos utilizar los croquis que, en mi opinión, facilitan mucho la creación de este tipo de piezas.

Primero, crearemos el boceto. En este las dimensiones sí son importantes, por lo que utilizaremos restricciones de todo tipo: tamaño, distancia, simetría, circunferencia...

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-3-2.png)

Como apreciamos en la imagen, realizamos restricciones de tamaño horizontal y vertical para el rectángulo. Una vez creada la primera circunferencia, la colocaremos en el centro del croquis, que también es el centro de la pieza gracias a la restricción de simetría. Hacemos su diámetro 3.3mm y la duplicamos cuatro veces a lo largo del mismo eje. Con restricciones de distancia las separamos 10cm entre ellas.

Ahora, pasamos al menú parts y extruimos, obteniendo el siguiente resultado:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-3-1.png)

## Reto 4: Soporte para móvil.

Para crear esta pieza hemos tenido que crear un sketch en el plano yz, ya que realizaremos la extrusión lateral. Para construir la figura, hemos utilizado la herramienta **polilínea**, y hemos realizado poco a poco el dibujo a mano alzada de lo requerido. Utilizando restricciones (simetría y distancia, prinipalmente) hemos colocado la figura de tal manera:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-4-3.png)

Añadiendo la última restricción de distancia para la altura de la pieza:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-4-2.png)

Y finalmente, cambiando al banco de trabajo **parts** y extruyendo:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-4-1.png)

## Reto 5: Ficha.

Para generar esta pieza, primero hemos creado el boceto en el plano XZ con las medidas especificadas. Hemos creado las líneas:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-3.png)

Para después ajustarlas usando restricciones de distancia, radio y de coincidencia:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-2.png)

Para conseguir el cuerpo completo alrededor del eje Z ha sido algo más complicado. Hemos tenido que utilizar la tool **Part Designer**, ya que esta incluye la herramienta revolución, que permite generar un cuerpo sólido a partir de un sketch girándolo y extruyéndolo sobre un eje. Para usar este banco de trabajo hemos tenido que crear un cuerpo activo, _body_, en el cual hemos arrastrado dentro el sketch para que perteneciera a él. Simplemente seleccionando el sketch en el menú lateral:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-menu.png)

podemos utilizar la herramienta revolute en el panel superior para crear la siguiente figura:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-5-1.png)

## Reto 6: Tope con tornillo y tuerca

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

# Trabajo personal

En este apartado veremos trabajo realizado con FreeCAD que no tiene nada que ver con los retos de la asignatura.

## Caja para baraja de naipes

Mi madre me pidió hace tiempo que le imprimiera en 3D una caja para guardar su baraja de cartas de naipes, así que me puse a buscar por sitios como [thingiverse](https://www.thingiverse.com/) pero no encontré nada adecuado. Los conocimientos de diseño 3D que tenía antes no eran lo suficientemente amplios como para hacer algo chulo. Ahora con FreeCAD he podido diseñar algo decente que más tarde veremos impreso en 3D.

Lo primero era obtener las dimensiones de una baraja de cartas. Como este proyecto lo hice en clase y no tenía cartas a mano, busqué en internet las dimensiones. Lo más parecido que encontré fueron unas dimensiones en una tienda donde se vendía la baraja:

![Screenshot from 2022-10-19 10-37-26](https://user-images.githubusercontent.com/78983070/196651785-455db352-1212-426d-9d0d-7257de1c5886.png)

La idea de diseño era hacer una base donde se apoyaran las cartas y tuviera soportes en las esquinas para poder cerrarla usando una tapa.

Me ajusté a las dimensiones para comenzar a diseñar. Primero, simplemente extruí un rectángulo de un tamaño un pelín superior al de la baraja de cartas, para que no entrara justo, y con un grosor fino para que hiciera de base. Una vez extruida, seleccioné la cara superior donde iban a ir apoyados los soportes de la tapa superior y comencé a diseñarlos:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-1.png)

Utilizando restricciones de distancia, paralelismo, perpendicularidad e igualdad me aseguré de que la pieza estaba sólo restringida en los grados de libertad de movimiento para poder moverlo y colocarlo en la posición deseada:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-2.png)

Para poder ajustarlo a la esquina, pero dejar un pequeño espacio para que entrara la tapa, tuve que usar alguna triquiñuela. Como no es posible aplicar restricciones sobre los puntos de una cara extruida, tuve que crear diferentes puntos, colocados sobre los ejes, y restringiéndolos con distancias iguales a la mitad de la altura y anchura de la caja para poder utilizarlos como guía asegurándome así que estos se colocaban en el borde. Una vez creados, simplemente hice que la distancia desde esos puntos hasta la esquina fuera de 30mm (la mitad de la anchura de la caja es de 32'5mm) y de 47'5mm (la mitad de la altura era 50mm). Dejando esos 2'5mm de distancia al borde podremos asegurarnos de que la tapa encaja justo en ese hueco para cerrar la caja correctamente. Con estas restricciones, el croquis del tope queda totalmente restringido:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-4.png)

Para extruir el tamaño de los topes, busqué en internet el tamaño de un paquete de barajas de naipes. Conociendo la altura del paquete, más o menos es igual a la altura de la baraja de cartas sumándole el espesor que tenga el embalaje. En este [paquete que encontré en amazon](https://www.amazon.es/Fournier-Baraja-Espa%C3%B1ola-multicolor-F20992/dp/B0093I67FW), las cartas venían envueltas en un ligero plástico, por lo que tomé la altura del paquete como la altura total de la baraja de cartas.

![Screenshot from 2022-10-19 10-48-36](https://user-images.githubusercontent.com/78983070/196643361-b1a17bb2-d26b-4e7f-b306-bf96922099e2.png)

Una vez extruidas, las multipliqué por 3 y así teníamos las esquinas. Utilizando las herramientas de translación y rotación, coloqué cada una en su posición:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-5.png)

Para crear la tapa superior, lo hice de la misma manera. Esta vez, en vez de extruir una capa fina y colocar topes, extruí un bloque de las dimensiones de la baraja de cartas: ‎6.2 x 0.7 x 9.6 cm (en mi caso 65mm x 10mm x 100mm para tener algo de holgura). Una vez tenía este bloque, utilicé la herramienta **espesor** del bloque de trabajo Parts, que se encarga de vaciar un sólido y dejar como anchura el parámetro que le indiques: 

![Screenshot from 2022-10-19 11-09-44](https://user-images.githubusercontent.com/78983070/196648735-b3a773dd-0059-4726-9a1e-5e65e9a92cd5.png)

Una vez creada la tapa, creé un sketch de una circunferencia para después extruirla y crear un pequeño agujero, donde poder meter el dedo para levantar la tapa:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-6.png)

Extruyéndolo de manera simétrica 10mm para los dos lados y realizando una operación de corte, el resultado fue el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-7.png)

Colocando la caja sobre la base que habíamos puesto podemos ver el pequeño espacio que queda entre el tope y la caja, que permitirá que ajuste correctamente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-8.png)

La tapa parecía algo sosa, por lo que decidí hacer un patrón en la parte superior para que se pudieran ver las cartas desde fuera. Utilicé un boceto, de igual manera que en el apartado anterior, creé puntos de referencia utilizando las dimensiones de la tapa. Basándome en esas dimensiones, creé el siguiente diseño para la tapa:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-9.png)

El problema es que para poder extruirlo, necesitaba que el dibujo fueran solo perímetros exteriores e interiores. Como el hueco que se iba a quedar dibujado en la caja eran los cuatro triángulos que aparecen por fuera de la equis, utilicé la herramienta **recortar arista** del banco de trabajo Sketch para poder eliminar las aristas que definían el dibujo y quedarme solo con los polígonos. El resultado fue el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-10.png)

Tras realizar la extrusión y algunos cuantos cambios en las dimensiones para ajustar mejor a la baraja, este fue el resultado final:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/caja-naipes-11.png)

Que colocados uno encima del otro forman el siguiente patrón:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/mount.gif)

### Impresión en 3D.

Ahora tocaba valorar de verdad si el resultado del diseño es correcto. Tocaba imprimir las piezas.

Tras unas horitas, estos fueron los primeros resultados:

![image](https://user-images.githubusercontent.com/78983070/197063262-8bfa351e-86b7-494e-a4c0-8830a70d8229.png)
![image](https://user-images.githubusercontent.com/78983070/197063283-4e9cac01-abf1-47f5-991f-b3c80f7fcbab.png)

Como podemos ver, la caja quedó demasiado pequeña :(. No todo iban a ser siempre éxitos a la primera. Para arreglarlo, primero me fijé que los topes de la caja quedaron algo pequeños así que los extruí 10mm en vez de 7. El problema del tamaño de la caja tenía fácil solución. Para no tener que cambiar y ajustar de nuevo todos los sketchs (sobre todo el de la tapa superior, que tenía algún grado de libertad de movimiento y no quedaría cuadrado correctamente), decidí simplemente aumentar el tamaño del objeto en el slicer Cura. Pasé de un 100% a un 105%. De esta manera, la caja es un poquito más grande y veremos si así caben las cartas. Imprimimos y...

![image](https://user-images.githubusercontent.com/78983070/197063702-4419bab8-afd0-4740-a004-13ccfab77198.png)
![image](https://user-images.githubusercontent.com/78983070/197063724-e164bef5-363a-4653-b9f4-8844c21d42f8.png)

Las cartas entran perfectamente! Seguro que mi madre va a estar muy contenta con la cajita...

## Clips para fijar un cable

A la hora de imprimir, utilizo el software [Octoprint](https://octoprint.org/) que ayuda muchísimo para controlar los archivos, visualizar la impresión en tiempo real, etc. Se puede utilizar usando una raspberry PI, pero a día de hoy el stock es muy pequeño y los precios son disparatados. Yo lo utilizo conectando la impresora a mi PC con un cable USB.

Este cable USB es muy molesto: la impresora y el ordenador están en las dos puntas de la mesa y siempre le tengo por ahi danzando. Para colmo, cuando quiero estudiar en el lado de la mesa y está la impresora funcionando, el cable se me cae, se enreda, molesta. UN ASCO.

Gracias al diseño 3d he pensado en diseñar unos cuantos clips para fijar el cable a la mesa. De esta manera, no me molestará más. Vamos a ver cómo lo hemos hecho en Freecad:

### Diseño

La pieza tenía que ser muy simple. Medí el diametro de mi cable con un calibre y me puse manos a la obra. El cable tenía 3.6 mm de diámetro, por lo que diseñé la siguiente pieza en Freecad:

![Screenshot from 2022-12-05 10-40-16](https://user-images.githubusercontent.com/78983070/205604442-fb8536c8-547b-4802-89f9-3726f433dd44.png)

El arco tenía el hueco para que entrara el cable y los dos extremos eran algo más alargados para poder hacer los agujeros para los tornillos. Lo extruimos lateralmente y utilizando dos cilindros de 3mm de diametro y una resta, hicimos los agujeros:

![Screenshot from 2022-12-05 10-41-22](https://user-images.githubusercontent.com/78983070/205604711-9adc0766-53ae-410f-8b1d-efd8f490678b.png)

Ahora, toca imprimirlo y esperar que funcione...

### Impresión

Lo exportamos a STL con Freecad y lo mandamos al slicer Cura. Imprimí 5 piezas y tardó apenas 10 minutos.

### Montaje

Para montarlo, utilicé una herramienta de mano para hacer pequeños agujeros en la mesa que me sirvieran de guía a la hora de atornillar. Utilicé unos tornillos de métrica 3 que tenía por casa. El resultado fue el siguiente:

![image](https://user-images.githubusercontent.com/78983070/205605406-f89299a1-c25f-4e96-9fa2-32a548cc0d4d.png)

Manda hu**** que lo mas ordenado de la mesa ahora sea el cable.

Happy printing!









