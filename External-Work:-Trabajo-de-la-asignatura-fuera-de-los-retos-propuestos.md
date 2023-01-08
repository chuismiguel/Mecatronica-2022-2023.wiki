En esta página de la wiki veremos algunas cosas frikis que hago por casa y que tienen que ver con la asignatura, al igual que ayudarán en la realización del proyecto.

# FreeCAD e impresión 3D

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

## Pegboard de pared: cuelgaherramientas

Compré en Ikea una tabla pegboard para colgar cosas en la pared. Estas tablas se usan en la cocina para colgar especias y recipientes, pero yo queria utilizarlo para ordenar las herramientas de mi habitacion que están todas desperdigadas todo el rato.

![image](https://user-images.githubusercontent.com/78983070/211209666-293a7da3-eee7-41e9-beb3-4d4458c70452.png)

Los accesorios eran bastante caros y decidí que podría ser una buena idea para ordenar la tabla diseñarlos yo mismo e imprimirlos.

### Cuelga destornillador

Utilizo mucho un [juego de destornilladores](https://www.amazon.es/gp/product/B07P39LJDR/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1) que siempre me gusta tener a mano y que estorba mucho por la mesa, por lo que me pareció interesante colgarlo en la tabla. Ojeando Thingiverse buscando algun diseño que pudiera imitar encontré una [colección de diseños](https://www.thingiverse.com/thing:2853261) en la que aparecen unos colgantes que se pueden utilizar como base para colgar literalmente cualquier cosa con dos agujeros en la pared:

![Screenshot from 2023-01-08 18-21-56](https://user-images.githubusercontent.com/78983070/211209970-0a54bb03-b778-4e7d-a2e7-4ce90694d604.png)

Para la pieza y el agarre me he basado en un diseño que utilizo para [colgar mi multímetro](https://www.thingiverse.com/thing:4976705) en el que se utilizan estas pinzas:

![Screenshot from 2023-01-08 18-24-15](https://user-images.githubusercontent.com/78983070/211210056-7e14d4ef-4f02-4c49-8f06-8baee9bc38f0.png)

Los colgantes se clavan en los agujeros de la pieza y despues se clavan en la pieza. El primer paso para crear el soporte del destornillador era recrear esta parte. No solo nos servirá para el cuelgadestornillador, sino que podremos utilizarla de base más adelante para crear más accesorios para la tabla. 

Utilizando un calibre y la pieza del multímetro, medí las dimensiones y las repliqué en un Sketch de freeCAD:

![Screenshot from 2023-01-08 18-28-09](https://user-images.githubusercontent.com/78983070/211210241-a9bc4376-351e-44d8-a35f-7bc54fa14004.png)

Extruí esta pieza los centímetros medidos:

![Screenshot from 2023-01-08 18-30-10](https://user-images.githubusercontent.com/78983070/211210258-0b61e433-7504-46e2-bde0-098d7d4f8bd5.png)

Ahora, teníamos que extruir un bloque que no tuviera los agujeros de abajo y tuviera los huecos arriba para clavar el agarre de los cuelga de thingiverse:

![Screenshot from 2023-01-08 18-31-19](https://user-images.githubusercontent.com/78983070/211210326-7993be66-9d89-479a-a738-b8fdd43334b6.png)

Extruyendo y uniendo ambas piezas, obtenemos el siguiente bloque:

![Screenshot from 2023-01-08 18-32-42](https://user-images.githubusercontent.com/78983070/211210370-1ed70e79-34e8-45c7-af0b-97ea8a69dd8b.png)

Exportamos el bloque a un fichero .step para poder utilizarlo en el diseño del soporte para la caja del destornillador.

La idea será hacer un pequeño bloque más ancho que la caja de destornillador en la que se inserte la caja y se quede de pie, sujeta por unas paredes. Primero, importamos el bloque recientemente creado y ahora, creamos el sketch para las paredes de la pieza. Midiendo la caja del destornillador, me midió 6.5cm x 1.5cm, por lo que realicé el siguiente sketch para las paredes:

![Screenshot from 2023-01-08 18-37-17](https://user-images.githubusercontent.com/78983070/211210597-2d08becc-9b5b-44cc-9d49-55236767f723.png)

Extruyéndolo los centímetros adecuados para crearlo como una pared, junto a la pieza importada:

![Screenshot from 2023-01-08 18-38-48](https://user-images.githubusercontent.com/78983070/211210673-bba79b39-4756-462c-ae9d-d50727f70fc6.png)

Ahora, hacemos otro sketch para crear el suelo, de las dimensiones del exterior de las paredes:

![Screenshot from 2023-01-08 18-39-42](https://user-images.githubusercontent.com/78983070/211210706-098660b8-721e-4012-a2d5-9e4a5d24a968.png)

Extruimos y unimos la pieza:

![Screenshot from 2023-01-08 18-40-24](https://user-images.githubusercontent.com/78983070/211210736-c7b12d3e-f568-4df8-b94a-0d1b6d0ac57a.png)

También la hemos movido un poco para que se junte con el bloque. El resultado, después de imprimirla y acoplarle las pinzas en los agujeros es el siguiente:

![WhatsApp Image 2023-01-08 at 18 42 06](https://user-images.githubusercontent.com/78983070/211210823-2aa69ba8-31bd-4097-9bb8-8e370d225aa8.jpeg)

Como puede apreciarse, se cuelga de maravilla en la pared y la cajita de destornilladores se queda en su posición :)


