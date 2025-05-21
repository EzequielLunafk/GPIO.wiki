1. Se realiza un código en Python en el cual incluimos la librería `RPi.GPIO` como GPIO para hacer uso de los pines GPIO. También se incluye la librería `time` debido a que necesitamos delays. 
Si no está instalada la librería en la Raspberry Pi, se instala con el siguiente comando en la terminal bash: `sudo apt-get install rpi.gpio`. 

2. Dentro de una función `def main()` en el que se encuentra todo el funcionamiento del código, se utiliza la función `GPIO.setmode(GPIO.BCM)`para definir el sistema de numeración de los pines GPIO. 

3. Definimos 7 variables de la 'a' a la 'g' las cuales a cada una le damos un valor dependiendo de que pin GPIO se va a usar de la Raspberry Pi para el display. Por ejemplo si para el segmento a queremos usar el pin GPIO 21, simplemente igualamos `a=21`. 

4. Se utiliza la función GPIO.setup() para definir el pin GPIO que se va a utilizar y si se va a utilizar como entrada o salida. Dentro de esta función, se 
