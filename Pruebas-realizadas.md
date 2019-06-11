Se realizan distintas pruebas con la información recibida por el cliente conectado al servidor. En estas se puede observar un grafico en tiempo real por la distancia siendo monitoreada por desde el pc conectado, el cual recibe los datos a través de un enlace de 100mb/s sobre ethernet.

En la siguiente imagen se muestra el ambiente de pruebas utilizado. En este se levanta una plataforma sobre la cual se montan los sensores. Además se observa una placa de Arduino, sin embargo, esta solo es utilizada para alimentar al sensor de ultrasonido, que requiere 5V para funcionar, mientras que la FPGA solo entrega 3.3V.

<img src="https://user-images.githubusercontent.com/6885419/59172301-4f266080-8b15-11e9-9e9e-b6b73391960e.jpg" alt="imagen_pruebas" width="400"/>

### Tipos de pruebas

* [Buffer de 100 muestras sin limitar tiempo de muestreo](https://github.com/fpintoG/proyecto_pmods_sensores/wiki/Buffer-de-100-muestras-sin-limitar-tiempo-de-muestreo)
* [Buffer de 100 muestras sin limitar tiempo de muestreo](https://github.com/fpintoG/proyecto_pmods_sensores/wiki/Buffer-de-1000-muestras-sin-limitar-tiempo-de-muestreo) 
* [Buffer de 1000 muestras sin limitar tiempo de muestreo](https://github.com/fpintoG/proyecto_pmods_sensores/wiki/Prueba-de-enlace-de-comunicación)