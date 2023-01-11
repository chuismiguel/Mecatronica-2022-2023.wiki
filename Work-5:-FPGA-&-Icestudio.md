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
