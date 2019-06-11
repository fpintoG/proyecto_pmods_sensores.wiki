El diseño a alto nivel del sistema consiste en la implementación de un servidor TCP sobre el hardware de la FPGA, el cual mediante una interfaz, recibe información de los sensores. Luego, este servidor se comunica a través de la red para enviar los datos procesados al cliente que los solicite (cabe destacar que el servidor puede recibir multiples conexiones de forma concurrente).

![diagrama_general_proyecto](https://user-images.githubusercontent.com/6885419/59152844-659bc180-8a1a-11e9-9238-d148de9c8314.png)

### Secciones de la arquitectura

* [Interfaz con sensores](https://github.com/fpintoG/proyecto_pmods_sensores/wiki/Diseño-de-interfaz-con-sensores)
* [Módulo de procesamiento](https://github.com/fpintoG/proyecto_pmods_sensores/wiki/Módulo-de-procesamiento)
* [Implementación de servidor TCP](https://github.com/fpintoG/proyecto_pmods_sensores/wiki/Implementación-de-servidor-TCP)
* [Interfaz cliente](https://github.com/fpintoG/proyecto_pmods_sensores/wiki/Interfaz-para-cliente)