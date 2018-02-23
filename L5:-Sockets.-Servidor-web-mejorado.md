# Introducción

El objetivo de esta **sesión de laboratorio** es poner en práctica los conocimientos sobre el **protocolo HTTP**. Se mejorará el **servidor web** creado en la sesión anterior para que procese las **peticiones de los clientes**, y que devuelva la página solicitada

Esta práctica ya **NO será guiada**, como las anteriores. Se proponen tres enunciados, en orden creciente de complejidad, que deberás resolver por tu cuenta

# Ejercicio 1: Servidor web de un fichero

En la [práctica anterior](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L4:-Sockets.-Mi-primer-servidor-web) comenzamos con un servidor web que enviaba siempre el mismo contenido HTML, almacenado en el propio **código python** del servidor. Lo modificamos para leer este contenido desde fichero **index.html**

El **objetivo** es poner en marcha ese servidor, configurarlo para que funcione en nuestro ordenador, y asegurarnos de que funciona correctamente

El **código** lo puedes bajar de aquí: [server_web_file.py](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L5/Descarga/server_web_file.py), así como el fichero [index.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/blob/master/wiki/L5/Descarga/index.html)

Una vez que lo tengas funcionando, **estudia el código** y asegúrate de que lo entiendes. Fíjate en **cómo se genera el mensaje de respuesta** y contrástalo con lo que ya sabes sobre el **formato de los mensajes de respuesta HTTP**

# Ejercicio 2: Servidor web con procesamiento básico de las solicitudes

El servidor anterior es bastante tonto. Siempre envía el mismo fichero html le pida el cliente lo que le pida. En este ejercicio se pide **programar un servidor web** capaz de atender **tres URLs** diferentes:

* Las URLs **http://IP:Puerto/** y **http://IP:Puerto/index.html** deberán devolver el fichero **index.html** (que pone el fondo verde)

* La URL **http://IP:Puerto/blue** devolverá el fichero **blue.html** (que tendrá el fondo azul)

* Si se recibe **cualquier otra URL** se enviará el fichero **error.html** (con el fondo rojo)

Se tendrán en cuenta también las **siguientes consideraciones**:

* Sólo se atenderán **peticiones GET**. Si se recibe cualquier otra petición, no se atenderá, ni se enviará mensaje de respuesta. Simplemente se ignorará el mensaje recibido

* No se tendrán en cuenta, a la hora de programar, los error relacionados con la lectura de los ficheros, o índices fuera de rango (para hacer más fácil el procesamiento del mensaje recibido). Se dará por sentado que el mensaje recibido es **sintácticamente correcto**

## Claves

La clave de este ejercicio es **procesar el mensaje del cliente**. De todo lo recibido en la petición, deberemos quedarnos sólo con la parte que nos interesa (el resto la descartamos). Dado que el mensaje recibido es una **cadena de texto**, deberemos buscar los **métodos** necesarios para separar este mensaje en líneas, y de las líneas que nos interesen obtener los "trocitos" que necesitaremos para procesar la petición

# Ejercicio 3: (Avanzado) Servidor web, con índice dinámico de ficheros html disponibles

