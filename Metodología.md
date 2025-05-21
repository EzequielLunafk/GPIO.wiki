1. Se realiza un código en Python en el cual incluimos la librería `RPi.GPIO` como GPIO para hacer uso de los pines GPIO. También se incluye la librería `time` debido a que necesitamos delays. 
Si no está instalada la librería en la Raspberry Pi, se instala con el siguiente comando en la terminal bash: `sudo apt-get install rpi.gpio`. 

2. Dentro de una función `def main()` en el que se encuentra todo el funcionamiento del código, se utiliza la función `GPIO.setmode(GPIO.BCM)`para definir el sistema de numeración de los pines GPIO. 

3. Definimos 7 variables de la 'a' a la 'g' las cuales a cada una le damos un valor dependiendo de que pin GPIO se va a usar de la Raspberry Pi para el display. Por ejemplo si para el segmento a queremos usar el pin GPIO 21, simplemente igualamos `a=21`. 

4. Se utiliza la función GPIO.setup() para definir el pin GPIO que se va a utilizar y si se va a utilizar como entrada o salida. Dentro de esta función, se escribe como primer argumento la letra del segmento y como segundo argumento se escribe `GPIO.OUT` debido a que es salida. Por ejemplo: `GPIO.setup(a, GPIO.OUT)`. Se debe escribir esta función para las 7 variables. 

5. Dentro de un `while True` el cual contiene un bucle `for` que se repetirá 16 veces, esta toda la lógica del programa. En este van varios condicionales `if` los cuales verifican si el valor de `i` del bucle `for` es igual al número que se quiere mostrar en el display, utilizamos la función `GPIO.output()` para cada pin para definir si este va a estar prendido o apagado. Por ejemplo si se quiere mostrar un 1, todos los pines van a estar apagados excepto el 'b' y el 'c'. 

6. Se aplica un delay de 1 segundo con la función `time.sleep()` de la librería `time` entre cada caso. 

7. Se llama a la función `main()` al final del código. 

8. Para el circuito, en el caso de un display de cátodo común, se alimentan los dos pines GND con resistencias de 220Ω las cuales están conectadas a la tierra de la protoboard. Los demás pines se utiliza jumpers macho-hembra los cuales la parte macho se conecta al pin del display y la parte hembra va conectado al respectivo pin GPIO de la Raspberry Pi. 

9. Dentro de la terminal de la Raspberry Pi, se escribe el comando `python nombre_del_archivo.py` para ejecutar el programa y ver los resultados. 
