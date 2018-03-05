# Introducción

Python incluye la [biblioteca HTTP](https://docs.python.org/3/library/http.html) para implementar **servidores web**, y **clientes**, más fácilmente. En la práctica anterior hicimos un [servidor web usando directamente sockets](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L5:-Sockets.-Servidor-web-mejorado). En esta practicaremos haciendo servidores con esta biblioteca

# Servidor web de la biblioteca HTTP

La biblioteca HTTP incluye un **ejemplo de servidor web**. Lo lanzaremos y lo configuraremos para servir páginas

## Ejercicio 1: Lanzar servidor y ponerlo en marcha

* Crear un directorio nuevo que se llame **server_web**
* Copiar en él las páginas web que queremos servidor. Aquí hay tres de ejemplo: [green.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/Download/green.html), [blue.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/Download/blue.html), [pink.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/Download/pink.html)
* Lanzar el servidor desde el directorio **server_web**:
```bash
$ python3 -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
```
* Abrir el navegador y conectarse a la URL: **http://0.0.0.0:8000/** Sería equivalente usar **http://localhost:8000** así como nuestra dirección IP y el puerto 8000:  **http://10.1.144.74:8000**

Nos aparecerá un listado con todos los ficheros disponibles en el directorio **server_web**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-01.png)

Si pinchamos por ejemplo en la página **pink.html**, nos aparecerá esto

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-02.png)

## Ejercicio 2: Conectarse a los servidores de otros compañeros

Modificar las páginas HTML, o añadir nuevas y conectarse a los servidores web de nuestros compañeros de la misma fila

# ddd

TODO


https://docs.python.org/3/library/http.server.html#module-http.server

[PNE: Http protocol](https://github.com/Obijuan/URJC-Gsyc-2018-PNE-Programming-in-network-environment/wiki/HTTP-Protocol)