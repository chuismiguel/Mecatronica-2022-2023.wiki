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