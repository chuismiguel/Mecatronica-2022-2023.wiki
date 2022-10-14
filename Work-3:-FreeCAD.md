Gracias a FreeCAD podremos d!iseñar piezas en 3D. Dichas piezas pueden ser muy útiles para diseño mecánico o incluso ser impresas en 3D.

## Primeros diseños

Tras familiarizarme con el programa y sus vistas, cree mi primer objeto, muy simple. Para construirlo, utilicé la resta de un cubo achatado y un cilindro para crear un taladro. A dicho objeto le realicé una unión con un toroide, cuyo tamaño modifiqué. El resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/candado.png)

## Retos propuestos

Para continuar practicando vamos a realizar los retos propuestos en la [wiki de la asignatura](https://github.com/myTeachingURJC/Mecatronica/wiki/L3:-Dise%C3%B1o-3D.-FreeCAD#a-practicar).

### Reto 1: Vistas

Este reto nos ayuda a manejarnos con las vistas de FreeCAD. Se proponía cargar el fichero del domo y comprobar las vistas propuestas utilizando el cubo de la parte superior izquierda:

* Vista axonométrica

Para esta vista utilizaremos el cubo y girando con el ratón, clickaremos en la esquina que une las tres caras delanteras del cubo:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-1-1.png)

* Vista frontal

Para esta vista simplemente haremos click en la cara frontal del cubo.

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-1-2.png)

* Vista superior

Mismo procedimiento pero pulsando la cara superior del cubo.

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-1-3.png)

### Reto 2: Traslaciones y rotaciones

Este ejercicio nos ayuda a familiarizarnos con las rotaciones y translaciones. Pulsando click derecho en un objeto y utilizando la herramienta transformar podemos variar tanto su posición como su rotación en cualquiera de los tres ejes. Utilizando esa herramienta hemos colocado los objetos de referencia en la posición indicada:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-2-1.png)

### Reto 3: Pieza de mecano.

Para crear esta pieza hemos tenido que generar un cubo y varios cilindros para después realizar una operación booleana de resta. Adecuándonos a las dimensiones, hemos creado la siguiente figura:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-3-1.png)

Las dimensiones se han ajustado utilizando el panel inferior derecho de FreeCAD. Tras crear el primer cilindro, simplemente copiando y pegando hemos generado los otros 4. Gracias a la herramienta transformar hemos podido colocar los cilindros separados 10mm entre ellos, como indica el ejercicio. Ahora, vamos a realizar la operación de resta para crear los agujeros:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-3-2.png)

Hemos hecho la resta seleccionando la base y cada uno de los cinco cilindros uno a uno. Finalmente, renombramos la pieza para darle sentido y estaría terminada.

### Reto 4: Portapendrives

El portapendrives sigue una construcción similar a la pieza de mecano, con la diferencia en que los agujeros ya no son cilindros sino prismas, y que estos prismas no atraviesan completamente la pieza, por lo que tenemos que ajustar la posición inicial en el eje Z antes de realizar la operación de corte para poder asegurarnos que no la atraviesan completamente. Tras realizar un proceso similar al reto anterior, el resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-4-1.png)

### Reto 5: Castillo.

Sin duda este reto es visualmente el más complicado de todos, pero no deja de ser una repetición de operaciones y aplicar correctamente las transformaciones. Vamos a afrontar esta pieza desde una torre, para después duplicarla y colocarla en sus posiciones. 

La torre se compondrá de un bloque de 30x30 cm de anchura y largo, con 90mm de alto. Arriba del todo, colocaremos cuatro bloques de 10x10x10 en cada esquina para generar la parte superior:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-5-1.png)

Duplicaremos las cuatro torres y utilizando la herramienta de transformar, podemos ajustar la distancia que se moverán las torres al desplazar en el eje X. Ajustamos esa distancia en 150mm para asegurarnos que esta es la separación entre las 4 torres:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-transformation.png)

Y el resultado de duplicar y colocar es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-5-2.png)

Ahora, procederemos a realizar las paredes. Para ello, colocaremos uno de los cuatro muros utilizando un cubo y lo alargaremos hasta que distancia, altura y anchura sean ajustados y similares a los de la figura. Una vez lo tengamos, lo duplicamos y lo llevamos 150mm para colocarlo en las torres paralelas. Para crear los muros verticales, utilizamos la herramienta de rotación alrededor del eje Z y realizamos las transformaciones necesarias para dejarlo ajustado. De nuevo, una vez ajustado, copiamos y trasladamos 150mm para llevarlo a la paralela. De esta manera obtenemos el siguiente resultado:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-5-3.png)

Para realizar la puerta, vamos a colocar un cubo de nuevo, con dimensiones similares a los de una puerta. Para asegurarnos que está centrado vamos a utilizar la herramienta de medición. Tras colocarlo en el centro a ojo, con esta herramienta podemos corregir el error que tengamos:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-5-4.png)

Como se puede ver, para que estuviera totalmente centrado deberemos moverla 0.05mm a la izquierda. Tras aplicar esta translación, queda totalmente centrada y podemos realizar la operación de corte:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-5-6.png)

El resultado del castillo es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-5-7.png)

### Reto 6: Anillo osito

Para generar este anillo podemos utilizar dos cilindros y realizar la operación de resta. Se ha intentado asemejar las dimensiones a las de un anillo (La talla L de anillo europea tiene unos 20mm de diámetro) en el círculo exterior, y luego el interior tiene algo menos para poder dejar el borde:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-6-1.png)

Realizamos la operación de resta y obtenemos el anillo. Para crear las orejas podemos utilizar de nuevo dos cilindros de la misma altura pero de menor radio, y colocarlos formando las orejas en las posiciones de los lados con la herramienta transformar. Una vez colocado uno, duplicamos y lo movemos alrededor del eje Y:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-6-2.png)

Realizamos la unión y conseguimos el anillo. Viendo el anillo mostrado, queda algo más fino y con menos 'anillo', por lo que modificamos estos parámetros. A pesar de haber realizado una unión, podemos acceder a los polígonos individuales, y cambiando sus dimensiones obtenemos el siguiente resultado:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-6-3.png)


### Reto 7: Anillo de diablillo

Para realizar este anillo partimos del anillo de osito que acabamos de crear. Las orejas de diablillo no son más que un circulo cortado por otro en la posición adecuada, de esta manera generamos la curva que necesitamos:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-7-1.png)

Tras la operación de corte, el resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-7-2.png)

### Reto 8: Pieza retro: marcianito del space invaders.

Esta pieza sin duda parece la más dificil, pero con la gran cantidad de herramientas que nos proporciona FreeCAD no deja de ser más que crear cubitos y colocarlos donde se necesita. Eligiendo un tamaño de ficha de 22mm de radio, el tamaño de cubito que mejor se adecuaba era de 3x3mm. Utilizando ese cubo como pixel, podemos ir copiándolo y pegándolo a nuestro antojo para generar la figura:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-1.png)

Poco a poco vamos a ir colocando cada cubo generando el pixel-art:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-2.png)

Si nos damos cuenta, la figura tiene una simetría entre los dos ojos, por lo que al llegar a este punto

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-3.png)

podemos realizar la unión de todas las piezas, duplicarla y rotándolo alrededor del eje z podemos colocarlo en la posición opuesta. Tenemos que ajustar una pequeña translación. El resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-4.png)

Ahora, simplemente completamos la línea del medio utilizando cubitos. Como no quedaba perfectamente alineado, aumentamos un poco el tamaño del cilindro. La altura la habíamos cuadrado por la parte superior y abajo se quedó un poco de altura:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-5.png)

Para eliminarlo, utilizamos un cilindro mayor colocado a ras de la ficha y hacemos una operación de corte, y llegamos al siguiente resultado:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-6.png)
![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-7.png)
![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/freecad-reto-8-8.png)

### Impresión de la ficha.

Aprovechando que tengo una impresora 3D en casa, creo que estaría chulo imprimir esta ultima ficha que hemos realizado. Para ello, utilizamos la opción exportar de FreeCAD y lo exportamos a STL, fichero imprimible que podemos utilizar en el slicer CURA:

![image](https://user-images.githubusercontent.com/78983070/195839225-b5e2c815-cad2-4778-be14-c6b63fbd4690.png)

Con el software OctoPrint realizamos la impresión y tras 45 minutos, el resultado es el siguiente:

![image](https://user-images.githubusercontent.com/78983070/195848775-c7753732-62d2-4d35-8a4e-9b7ff745a4a2.png)

Happy printing!

















