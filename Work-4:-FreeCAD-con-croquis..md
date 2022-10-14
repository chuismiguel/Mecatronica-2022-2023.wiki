En FreeCAD tenemos la oportunidad de dibujar croquis en 2D y realizar extrusiones para generar objetos en 3D. Este verano he estado intentando iniciarme en el diseño 3D con Fusion360 y esta es la manera en la que funciona, por lo que será interesante aprender a utilizar esta herramienta en FreeCAD.

## Retos propuestos

De igual manera que con la geometría constructiva, vamos a trabajar los retos de la asignatura para coger soltura con esta herramienta.

### Reto 1: Moneda Corazón SVG

Primero, necesitaremos hacer la moneda y el corazón en SVG. Utilizamos Inkscape para dibujarlo. Con la herramienta círculo creamos la moneda, y con la pluma de curvas de Bezier, el corazón. Una vez tenemos los nodos de la parte del corazon, podemos utilizar las herramientas de nodos para suavizar los nodos seleccionados. El resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-1-1.png)

Exportándolo a FreeCAD, podemos utilizar las herramientas de extrusión para ambos paths generados y crear dos piezas sólidas. Después, aplicamos una operación de resta del corazon a la ficha cilíndrica y el resultado es el siguiente:

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/wiki-images/croquis-reto-1-2.png)
