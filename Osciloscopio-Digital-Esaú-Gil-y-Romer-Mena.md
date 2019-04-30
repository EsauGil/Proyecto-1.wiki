
# Osciloscopio Digital.

Por: 

Esaú Gil 08-10436.
Romer Mena 12- 10254.

# Funcionamiento:

## Circuito de adquisición:

En la primera etapa tenemos el circuito de adquisición de nuestras señales, el cual consta de 4 canales, donde cada uno tiene las protecciones adecuadas para asegurarnos de que la señal que va a ser recibida por el DEMOQE128 para ser procesada esté entre 0 V y 3 V y garantizar así la protección de nuestro equipo y que no se vaya a dañar ante algún valor no deseado de voltaje.

![](https://github.com/EsauGil/Proyecto-1/blob/master/Circuito%20de%20acondicionamiento.jpg)

Circuito de acondicionamiento montaje

## Circuito regulador a 5V:

Este circuito de acondicionamiento consta de un circuito regulador de 5V, el cual viene dado por un LM2940-5, el cual puede ser alimentado con un voltaje DC de hasta 26 V. Su implementación se debe a que no contábamos con una fuente que nos permitiera alimentar alimentar los integrados LM324 y 7404, que tratan las señales de los canales analógicos y digitales, respectivamente, los cuales se alimentan con un VCC de 5V.

Esquemático del LM2940 N:

![](https://github.com/EsauGil/Proyecto-1/blob/master/LM2940-N.png)

Imagen fuente: tij.co.jp

A continuación, el circuito esquemático y la simulación del circuito regulador:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Regulador%205V.JPG)


Circuito regulador. Esquemático 


![](https://github.com/EsauGil/Proyecto-1/blob/master/Regulador%205V%20con%20osciloscopio.JPG)


Circuito regulador. Esquemático y voltaje obtenido a la salida


Como voltaje de entrada se utilizó una fuente de 7 VDC, mismo valor que se utilizó en el laboratorio al realizar el montaje. 

El archivo para la simulación en Multisim 12 del circuito regulador puede obtenerse [aquí](https://github.com/EsauGil/Proyecto-1/blob/master/Regulador%205v.ms12).

## Canales analógicos:

Luego, tenemos la sección del circuito donde se tratan o se adquieren las señales analógicas. El circuito integrado encargado de ello es el LM324, del cual se toman dos de sus entradas y dos de sus salidas para obtener ambos canales analógicos. La configuración de este circuito, con una resistencia de 200Ω y un diodo BZX55C en cada una de las dos salidas del LM324 empleadas, busca garantizar que las señales que se obtengan estén entre 0 y 3V, siendo 3V el mayor voltaje que pueden recibir las entradas del DEMOQE128, y así no dañar el DEMOQE128 por alguna carga mayor a la que pueda soportar.

Diagrama de pines del LM324:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Diagrama%20de%20pines%20lm324.jpg)

Imagen fuente: electronicoscaldas.com

 A continuación, el circuito esquemático para los canales analógicos:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Circuito%20canales%20analogicos.JPG)

Circuito esquemático - canales analógicos

![](https://github.com/EsauGil/Proyecto-1/blob/master/Circuito%20canales%20analogicos%20con%20osciloscopio.JPG)

Circuito esquemático - canales analógicos. Resultados obtenidos en la simulación

Importante destacar que, como señal de entrada, se utilizó una señal senoidal de 1,5 Vdc+2.04 Vpp a 40 hz.

El archivo para la simulación en Multisim 12 del circuito para los canales analógicos puede obtenerse [aquí](https://github.com/EsauGil/Proyecto-1/blob/master/Canales%20analogicos.ms12).

En la siguiente imagen podemos ver el resultado de las pruebas realizadas al montaje del circuito para los canales analógicos en el laboratorio. De igual forma se utilizó, como señal de entrada, una señal senoidal de 1,5 Vdc+2.04 Vpp a 40 hz.

Prueba para el canal analógico: 

![](https://github.com/EsauGil/Proyecto-1/blob/master/Prueba%20canal%20analogico.jpg)


## Canales digitales:

El tercer bloque de nuestro circuito de adquisición es el correspondiente a los canales digitales del osciloscopio. El integrado empleado para este segmento es el 7404, el cual es una compuerta lógica. De él se tomaron dos entradas y dos salidas. Luego se le colocó una doble protección a cada canal, dadas por el divisor de voltaje entre las resistencias 15kΩ y 22kΩ y la resistencia de 200Ω y el diodo BZX55C para garantizar que las señales que se obtengan estén entre 0 y 3V, siendo 3V el mayor voltaje que pueden recibir las entradas del DEMOQE128, y así no dañar el DEMOQE128 por alguna carga mayor a la que pueda soportar.

Diagrama de pines del 7404:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Diagrama%20de%20pines%207404.PNG)

Imagen fuente: aprendizdetecnologo.com


A continuación, el circuito esquemático para los canales digitales:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Circuito%20canales%20digitales.JPG)

Circuito esquemático - canales digitales

![](https://github.com/EsauGil/Proyecto-1/blob/master/Circuito%20canales%20digitales%20con%20osciloscopio.JPG)

Circuito esquemático - canales digitales. Resultados obtenidos en la simulación

Importante destacar que, como señal de entrada, se utilizó una señal cuadrada de 10 Vpp y 40 Hz.

El archivo para la simulación en Multisim 12 del circuito para los canales digitales puede obtenerse [aquí](https://github.com/EsauGil/Proyecto-1/blob/master/Canales%20digitales.ms12).

En la siguiente imagen podemos ver el resultado de las pruebas realizadas al montaje del circuito para los canales digitales en el laboratorio. De igual forma se utilizó, como señal de entrada, una señal cuadrada de 10 Vpp y 40 Hz.

Prueba para el canal digital:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Prueba%20canal%20digital.jpg)

Como se puede observar, tanto para el caso de los canales analógicos, como para los canales digitales, los resultados obtenidos fueron similares a los obtenidos en las simulaciones, es decir, se corresponden con los esperados.

Este circuito de adquisición funciona como un conversor bipolar a unipolar, lo que hace que las señales recibidas estén en un rango de voltaje que va entre 0 V y 3 V continuos, colocando el cero en 1,5 V, y en el caso de los canales analógicos, este cero es obtenido a través del offsett que se le coloca a la señal de entrada. 

# Programación del DEMOQE128: 

Las salidas del circuito anterior van conectadas a las entradas del DEMOQE128 para ser procesadas. Las señales correspondientes a los canales analógicos son tomadas y pasan a través del conversor analógico digital para ser enviadas por el puerto serial mediante un protocolo de comunicación a la computadora y de allí ser procesadas para ser separadas por canales siguiendo el protocolo y los requerimientos de la aplicación realizada con Processing.

Los archivos de la programación del DEMOQE128 realizados en Codewarrior pueden obtenerse en los siguientes enlaces:

[main.c](https://github.com/EsauGil/Proyecto-1/blob/master/main.c)

[Event.c](https://github.com/EsauGil/Proyecto-1/blob/master/Events.c)
 
DEMOQE128 

![](https://github.com/EsauGil/Proyecto-1/blob/master/DEMOQE128%2BMC9S08QE128.png)

En el caso de los canales digitales, al recibir valores decimales (entre 0 V y 3V) y tener que interpretarlos como cero (0) o uno (1), se asignó un valor para el cual se representaría el cero y otro para el 1. Luego, estos valores son enviados a través del puerto serial para su posterior desentramado y graficación en el osciloscopio en la aplicación realizada con Processing.

Diagrama de bloques de la interfaz de comunicación serial:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Diagrama%20de%20bloques%20interfaz%20de%20comunicaci%C3%B3n%20Serial.JPG)



Diagrama del conversor analógico digital del DEMOQE128:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Conversor%20ADC%20DEMOQE%20Diagrama%20Pines%20y%20diagrama%20de%20bloque.JPG)

# Protocolo de comunicación: 

El conversor analógico digital del DEMOQE128 es de 12 bits, sin embargo, nosotros estamos usando su salida en configuración de 8 bits, de allí tuvimos que configurar una trama que nos permitiera obtener los 4 canales del osciloscopio, los 2 analógicos y los 2 digitales. En total, debimos enviar, a través del puerto serial, 4 bytes los cuales iban a contener la información de los 4 canales. La frecuencia de muestreo empleada para hacer el envío de esos datos es de 2kHz (0.5ms), que sería nuestra tasa de muestreo. La configuración quedó de la siguiente manera:

32 bits, lo que equivale a 4 bytes.



Nuestra trama queda de la siguiente manera:

![](https://github.com/EsauGil/Proyecto-1/blob/master/Trama.JPG)
						

•	Los cuadros de arriba representan los 32 bits que forman los 4 bytes que contienen la información de los 4 canales de nuestro osciloscopio.

•	El 1 indica el comienzo de la trama. Indica que es el primer byte y a partir de ahí se empiezan a concatenar los otros bytes para poder recibir la cadena en orden a través del puerto serial. 

•	El cuadro rojo representa el bit del Canal Digital 1

•	Los 6 cuadros amarillos oscuro representan los 6 bits más significativos del Canal Analógico 1.

•	Estos 8 bits corresponden al primer byte.

•	Le sigue un cero en el siguiente bit, lo que indica que este no es el primer byte así que se une en orden a la cadena.

•	El cuadro morado representa al bit del Canal Digital 2

•	Los 6 cuadros amarillos claros representan los 6 bits menos significativos del Canal Analógico 1.

•	Estos 8 bits corresponden al primer byte.

•	Luego sigue otro cero, el cual indica que no estamos ante el primer byte, y seguimos el orden.

•	El siguiente cuadro, marcado con una L, indica que ese bit está libre, por lo cual, si hubiésemos querido, podíamos tener otro canal digital disponible.

•	Los 6 cuadros de color verde oscuro representan los 6 bits más significativos del Canal Analógico 2.

•	Estos 8 bits corresponden al tercer byte.

•	Luego sigue otro cero, el cual indica que no estamos ante el primer byte, y seguimos el orden.

•	El siguiente cuadro, marcado con una L, indica que ese bit está libre, por lo cual, si hubiésemos querido, podíamos tener otro canal digital disponible.
•	Los 6 cuadros verde claro representan los 6 bits menos significativos del Canal Analógico 2.

•	Estos 8 bits corresponden al cuarto byte.

# Aplicación hecha con Processing: Interfaz gráfica:

Una vez hemos enviado la información correspondiente a los 4 canales desde el DEMOQE128, esta es recibida a través del puerto serial de la computadora. 

Nuestra aplicación, realizada con Processing, recibe la información enviada a través del puerto serial por el DEMOQE128, el cual envía un byte a la vez, y para ello verifica que efectivamente el paquete que se vaya a mandar, se haya enviado y que quede el puerto serial libre para poder hacer el próximo envío de paquetes. 

Una vez comienza a recibir datos la aplicación, a través del puerto serial, verifica que el primer bit del byte recibido sea un uno, es decir, que el número recibido sea mayor que 127 en formato binario, debe ser mayor que 10000000, cuando esa condición se cumple, se comienza a recibir la trama de datos y se colocan en orden los 4 byte recibidos.

Tras la recepción de los datos, se realizan una serie de operaciones que permiten separar y agrupar el contenido de datos de cada canal del osciloscopio para su posterior graficación.

Para la adquisición de data en processing, al principio se definió un buffer de 400 bytes, lo que hace funcionar a la función SerialEvent(), la cual trabaja como interrupción entre cada vez que se haya llenado 400 bytes en el buffer definido. Al inicio, cuando el buffer se llena por primera vez y se entra a esta función, se usa un do - while para poder definir la cabecera de la trama (que el byte actual sea mayor a 127 o 01111112), cuando se cumple  esta condición, dicho byte es guardado en una variable auxiliar y se toman los siguientes 3 bytes para poder tener una trama completa de datos.

Luego de esto, se prosigue a la función de Desempaquetado(), la cual se encargar de extraer los paquetes de datos de esos 4 bytes (los 8 bits de cada uno de los 4 bytes) y obtener así la data para los valores de los canales analógicos y digitales, esto se realiza por medio del uso de operaciones lógicas: shifts (<<  o  >>), and (&) y or (|) y de operaciones matemáticas de multiplicación o división por una constante para escalar de manera correcta la data adquirida. Luego de esto la data para cada canal se guarda en un su respectivo arreglo de 1000 posiciones y se le suma +1 a una variable contadora, que sirve para ir llenando el arreglo para cada canal.

El proceso de adquisición de data y de desempaquetado se realiza unas 1000 veces y al llegar al 1000, una variable usada como flag se activa y se detiene la recepción de data para imprimir los arreglos de data obtenidos si alguno de estos canales se encuentra activado, luego de eso, se reinicia el contador de los arreglos a 0 y se habilita la recepción de data a través del puerto serial, se limpia el buffer  y se repite el proceso.

Nuestro osciloscopio cuenta, como ya mencionamos, con dos canales analógicos y dos digitales. Cada uno de ellos cuenta con un botón selector, que lo activa y desactiva, y también con un botón Volt/Div, el cual varía la configuración del valor del voltaje por cada división en la pantalla en el eje Y. En este caso, será de tres escalas para cada canal: 0.5 V, 1 V, 2 V y 5 V. Finalmente, también cuenta con un botón correspondiente al time/div, el cual varia la escala del eje X, correspondiente al eje del tiempo, en cinco posiciones: 500 us, 1 ms, 5 ms,10 ms y 50 ms.

El código de programación del osciloscopio realizado en Processing puede obtenerse [aquí](https://github.com/EsauGil/Proyecto-1/blob/master/Test_Final_Osciloscopio.pde).

# Resultados obtenidos:

En las siguientes imágenes podemos verificar los resultados obtenidos y el funcionamiento del osciloscopio:

Canales analógicos, onda senoidal 160 hz: 

![](https://github.com/EsauGil/Proyecto-1/blob/master/CHA_160Hz.JPG)

Canales analógicos, onda cuadrada 172 hz: 

![](https://github.com/EsauGil/Proyecto-1/blob/master/CHA_172Hz.JPG)

Canales analógicos, onda triangular 55 hz: 

![](https://github.com/EsauGil/Proyecto-1/blob/master/CHA_55Hz.JPG)

Canales analógicos, prueba de alta frecuencia 16.38 khz, onda senoidal:

![](https://github.com/EsauGil/Proyecto-1/blob/master/CHA_16.38kHz.JPG) 


Canales analógicos, prueba antiliasing 6.07 khz

![](https://github.com/EsauGil/Proyecto-1/blob/master/antiliasing_6.07kHz.JPG)

Prueba para dos puntos 880 hz:

![](https://github.com/EsauGil/Proyecto-1/blob/master/prueba_2%20puntos_880hz.JPG)

Canales digitales, onda a 55 hz:

![](https://github.com/EsauGil/Proyecto-1/blob/master/CHD_55Hz.JPG)




    