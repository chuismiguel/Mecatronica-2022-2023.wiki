InkScape es un programa para generar dibujos **vectoriales**. En esta pagina de la wiki veremos el trabajo que se ha realizado en esta aplicación.

## Pre-InkScape: Imágenes vectoriales

Para entender InkScape necesitamos entender las imágenes vectoriales: **NO** son mapas de bits, sino que se componen de relaciones matemáticas. Para entenderlo, hemos usado el siguiente fichero:

```
<svg viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg" >
  <title>Estructura basica del SVG</title>
  <style>
      .circle {fill: red}
  </style>
  <circle class="circle" cx="50" cy="10" r="40" />
</svg>
```

En este fichero se distinguen diferentes parámetros. Es una manera simple de dibujar un círculo. Podemos cambiar la posición del centro, el color o el radio siendo programadores. Pero esto es un poco aburrido. Pasemos directamente al barro, a dibujar.

## InkScape: Primeras pruebas.

Gracias a lo que hemos aprendido en clase, sabemos hacer líneas, curvadas y que al conectarlas se rellena. Este fichero SVG lo he creado a base de probar diferentes formas abstractas utilizando esta herramienta. En alguna otra carrera, se consideraria arte abstracto. Inicialmente era un circuito, se me fue de las manos y me dejé llevar.

![](https://github.com/chuismiguel/Mecatronica-2022-2023/blob/main/3-inkscape/circuito.svg)

## Dibujando Circuitos.

Para practicar el uso de las líneas, he creado varios circuitos. Para ello, simplemente creaba un círculo y utilizando la herramienta de añadir nodos, iba añadiendo diferentes nodos para darle más y más detalle a los circuitos. He elegido dos de mis circuitos favoritos como buen frikifan de la F1: Mónaco y Spa. 

En Github, al estar los circuitos dibujados en negro, no se apreciaban bien. Para ello, he añadido un rectángulo blanco y lo he mandado a la capa del fondo utilizando el atajo CTRL+SHIFT+L. Arrastré el rectángulo hasta abajo del todo para que se viera en la capa inferior y se viera el fondo blanco al subirlo a Github. El resultado es el siguiente:

![](https://raw.githubusercontent.com/chuismiguel/Mecatronica-2022-2023/73b52ebaa065190735ec2fe49826ce7eb9d2e11a/3-inkscape/tracks.svg)