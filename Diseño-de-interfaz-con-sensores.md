Se busca leer dos sensores orientados a medir distancia.

#### Sensor  SHARP GP2Y0A02YK0F

<img src="https://user-images.githubusercontent.com/6885419/59152999-f2944a00-8a1d-11e9-9633-cc5c80acd938.jpg" alt="drawing" width="200"/>

El primero es un sensor infrarrojo, cuya entrada es análoga, por lo que es necesario utilizar un ADC de 12 bits para recibir la señal digital en la FPGA (en el proyecto actual se habilita el **pmod B** para conectar el adc externo). La señal obtenida es transformada a distancia utilizando la curva de distancia/voltaje proporcionada por el fabricante.


**En el proyecto actual se debe arreglar  la calibración del sensor al momento de transformar desde voltaje a distancia (ver curva de voltaje/distancia en datasheet).**

#### Sensor HC-SR04

<img src="https://user-images.githubusercontent.com/6885419/59153046-0c825c80-8a1f-11e9-9226-131cb57604fb.jpg" alt="drawing" width="200"/>

Por otra parte, se agrega un sensor de ultrasonido digital. Sin embargo, para medir distancia, es necesario generar un pulso de ancho igual a 8 us. Este pulso es generado por un pin configurado como salida (pin 1 de **pmod A**) en  en uno de los pmods disponibles en la fpga. Luego, en otro pin designado como "echo" se recibe la respuesta del sensor (pin 2 de **pmod A**), que consiste en un pulso de ultrasonido generado por la señal reflejada frente a un obstaculo. Finalmente, para obtener distancia se mide el ancho del pulso recibido y se realiza la conversión necesaria.