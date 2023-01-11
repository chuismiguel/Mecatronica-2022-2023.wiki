En esta página de la wiki vamos a ver el trabajo realizado con la FPGA. Todo este trabajo está realizado en conjunto junto con [@camilo-0715](https://github.com/camilo-0715/)

# Configuración de Icestudio

Siguiendo los pasos de la wiki de la asignatura he descargado Icestudio en su versión 0.9.1 y he instalado todos los toolkits que aparecen, obteniendo el siguiente entorno:

![Screenshot from 2023-01-11 18-42-06](https://user-images.githubusercontent.com/78983070/211879073-7454d873-a1cf-4dbc-af4d-ab6aa231257b.png)

Ahora, ya podemos comenzar a trabajar en los retos de la asignatura :)

# Domadores de Bits
## Reto 1: Encender un LED

Para este reto, hemos construido este simple circuito que enciende un LED en la placa:

![WhatsApp Image 2022-11-22 at 14 09 45](https://user-images.githubusercontent.com/78983070/211879607-3ed933d0-d632-46a8-9b46-19dcebace26d.jpeg)
![WhatsApp Image 2022-11-22 at 14 04 56](https://user-images.githubusercontent.com/78983070/211879664-e6a9c313-5842-4194-8f39-3581c874deef.jpeg)

## Reto 2: Encender 2 LEDs

Para hacer este reto, simplemente hemos tirado un cable extra del BIT generado para encender el segundo led:

![WhatsApp Image 2022-11-22 at 14 16 51](https://user-images.githubusercontent.com/78983070/211879894-39b08568-0a3a-45cd-a5a2-5ea860ed54b1.jpeg)

![Uploading WhatsApp Image 2022-11-22 at 14.17.08.jpeg…]()

### Reto 2.1: Encender 4 LEDs:

Para variar y no tirar todos los cables del mismo bit a 1, hemos creado un segundo bit al que hemos tirado 2 cables de la misma manera que en el reto anterior:

![WhatsApp Image 2022-11-22 at 14 22 09](https://user-images.githubusercontent.com/78983070/211880165-2246b87d-fea1-44b4-b06a-a47cf4fa1ea6.jpeg)
![WhatsApp Image 2022-11-22 at 14 22 16](https://user-images.githubusercontent.com/78983070/211880176-0acc76e9-245e-4e55-afbd-f99ea0a6b184.jpeg)

### Reto 2.2: Encender 8 LEDs:

De nuevo, sencillamente duplicamos los bloques que teníamos y cambiamos los LEDs de salida:

![WhatsApp Image 2022-11-22 at 14 24 35](https://user-images.githubusercontent.com/78983070/211880357-210a34f3-f7e8-492d-af5c-aa2b60d74f7d.jpeg)
![WhatsApp Image 2022-11-22 at 14 25 25](https://user-images.githubusercontent.com/78983070/211880366-10d95deb-1362-4582-973d-ae877965e4e5.jpeg)

## Reto 3: Encender un LED con etiquetas:

Para realizar este reto, hemos hecho que el bit a 1 se comunique con una etiqueta de la toolbox básica, y dicha herramienta enciende el LED conectándose al bloque de salida del LED 7:

![WhatsApp Image 2022-11-22 at 14 29 03](https://user-images.githubusercontent.com/78983070/211880460-6ed00eea-2f41-42fd-8643-3ad90919db1f.jpeg)

![WhatsApp Image 2022-11-22 at 14 33 09](https://user-images.githubusercontent.com/78983070/211880788-ff333575-d527-4ba9-b1ab-48d246c4e025.jpeg)

## Reto 4: Pulsador controlando un LED:

Para seguir utilizando las etiquetas, hemos hecho que el bloque de entrada conectado al pulsador SW1 se comunique con la etiqueta, que es la que enciende el LED:

![WhatsApp Image 2022-11-22 at 14 36 38](https://user-images.githubusercontent.com/78983070/211881049-8ee797a1-dc86-4e06-a67a-882638a2227e.jpeg)
![](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/ccb40ef305f4deadec16eb1284285854830b9e33/FPGAs/domador_de_bits/Reto_4_demo_AdobeExpress.gif)

## Reto 5: Dos pulsadores controlando un LED cada uno

Para este reto, simplemente copiaremos y pegaremos el reto anterior y duplicaremos los bloques, cambiando el pulsador de entrada, la etiqueta y el led del segundo bloque:

![WhatsApp Image 2022-11-22 at 14 44 53](https://user-images.githubusercontent.com/78983070/211882457-18070943-34c8-4f4b-bcea-4291201895c8.jpeg)

![](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_5_demo_AdobeExpress.gif)

### Ejercicio 5.1: Conectar un pulsador a los LEDs pares y otro a los impares:

Para hacer esto, hemos conectado a cada etiqueta cada pulsador. Dicha etiqueta se conecta a cada led correspondiente, encendiéndolo :)

![Screenshot from 2023-01-11 19-08-19](https://user-images.githubusercontent.com/78983070/211884844-bc11bc55-642d-45bb-a235-e4d395299d28.png)

![WhatsApp-Video-2023-01-11-at-19 07 52](https://user-images.githubusercontent.com/78983070/211884937-33e38da9-bbe0-41b4-b65d-4d7672194522.gif)

## Reto 6: Pulsador invertido

Este reto es muy sencillo, cogemos el reto 5 y añadimos una puerta not justo antes de enviar el input del botón por la etiqueta. 

![image](https://user-images.githubusercontent.com/78983070/211885157-eb6cad75-3717-45c4-a079-d340e4b82c31.png)

[](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_6_demo_AdobeExpress.gif)

### Ejercicio 6.1: Conectar el pulsador a otro LED sin el NOT:

Para realizar este ejercicio, hemos cogido el segundo pulsador, le hemos conectado a otra etiqueta y dicha etiqueta se comunica con otro led sin el not. En el vídeo se ve que mientras pulsamos el pulsador 2 para encender el primer led, el segundo se mantiene encendido y sólo se apaga cuando pulsamos el botón:

![image](https://user-images.githubusercontent.com/78983070/211885816-a41a19b7-cd97-4990-b488-ded315cd97b8.png)

![](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_6_demo_2_AdobeExpress.gif)

## Reto 7: Dos LEDs en oposición de fase

El pulsador que hemos creado se conecta a dos etiquetas diferentes. Una de estas etiquetas tiene una puerta NOT, por lo que siempre el contenido de una etiqueta será el contrario de la otra. Conectamos cada etiqueta a un LED y obtenemos el siguiente resultado:

![image](https://user-images.githubusercontent.com/78983070/211886264-dd7efa87-1b13-43ee-8bae-e40c35cd0491.png)

![](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_7_demo_AdobeExpress.gif)

Al levantar el dedo, se enciende un LED, mientras que al apretar el botón se enciende el otro.

### Encender los LEDS pares al apretar el pulsador y los impares al soltarlo.

Para este comportamiento, lo hacemos de una manera muy similar al ejercicio 5.1, pero esta vez creamos una etiqueta para cada LED, conectando la acción negada a los LEDS impares y la no-negada a los LEDS pares:

![image](https://user-images.githubusercontent.com/78983070/211886995-7cf06971-a95d-4b0d-965f-3d12046fc2d6.png)

![](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_7_demo_2_AdobeExpress.gif)

## Reto 8: Dos leds y dos pulsadores en buses

En este reto aprendemos a utilizar los buses y su verdadero potencial. Conectamos en el mismo bus, un pulsador con cada led, obteniendo el siguiente resultado:

![image](https://user-images.githubusercontent.com/78983070/211887552-d9f2e798-a6b5-4ec4-b220-7e970c0c8547.png)

![](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/e70f4bee5dd25b665d69b1c033f06b681a7d3cfa/FPGAs/domador_de_bits/Reto_8_demo_AdobeExpress.gif)

## Reto 9: Etiquetas y buses

En lugar de conectar el bus directamente a los LEDs de salida, los conectamos a la etiqueta que se indica en el enunciado:

![image](https://user-images.githubusercontent.com/78983070/211888292-39d5ca4b-5646-4fc9-9c66-9e6396d9f1ba.png)
![](https://github.com/camilo-0715/Mecatronica-2022-2023/raw/e70f4bee5dd25b665d69b1c033f06b681a7d3cfa/FPGAs/domador_de_bits/Reto_9_demo_AdobeExpress.gif)

El comportamiento es el mismo que en el anterior.
