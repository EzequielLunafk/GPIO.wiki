Los pines GPIO (General Purpose Input/Output) en la Raspberry Pi son pines físicos que se encuentran ubicados en el conector de 40 pines de la placa. De estos pines, 26 son GPIO. Estos permiten la interacción directa con componentes electrónicos como sensores, LEDs, push button, motores, etc. 

![Pines GPIO Raspberry Pi](https://raw.githubusercontent.com/ProgramoErgoSum/Tutoriales/master/v1/introduccion-a-pines-gpio-en-raspbian/img/pines-gpio.jpg)

Estos pueden ser configurables para que funcionen como entrada o salida, de esta manera pueden leer señales como cuando se presiona un botón o un sensor detecta algo así como puede enviarlas como encender un LED. La salida máxima de voltaje que se proporciona para estos pines es de 3.3V debido a que un voltaje mayor puede dañar la Raspberry Pi

En este proyecto, se usaron 7 de los 26 pines GPIO para realizar un contador utilizando un display de 7 segmentos. Este display al tener 7 leds, se necesitan de estos pines que funcionarán como salida en el código Python para prender los leds que se necesitan dependiendo del número o la letra que se quiera mostrar.

![Pines display 7 segmentos](https://cdn.shopify.com/s/files/1/0020/8027/6524/files/3.0_1024x1024.png?v=1528483509)






