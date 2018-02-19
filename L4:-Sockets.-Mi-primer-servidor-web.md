# Contenido

* [Introducción](#introducci%C3%B3n)
* [La web](#la-web)
  * [Paso 1: Establecimiento de la conexión](#paso-1-establecimiento-de-la-conexi%C3%B3n)
  * [Paso 2: Cliente envía mensaje de solicitud de página web](#paso-2-cliente-env%C3%ADa-mensaje-de-solicitud-de-p%C3%A1gina-web)
  * [Paso 3: El servidor web lee la página web del disco](#paso-3-el-servidor-web-lee-la-p%C3%A1gina-web-del-disco)
  * [Paso 4: El servidor envía un mensaje de respuesta](#paso-4-el-servidor-env%C3%ADa-un-mensaje-de-respuesta)
  * [Paso 5: El navegador visualiza la página en la pantalla](#paso-5-el-navegador-visualiza-la-p%C3%A1gina-en-la-pantalla)
  * [Protocolo HTTP](#protocolo-http)
  * [Ejercicios](#ejercicios)
* [Mi primer servidor web](#mi-primer-servidor-web)
  * [Ejercicio 5: Probando el servidor "Verde"](#ejercicio-5-probando-el-servidor-verde)
  * [Ejercicio 6: Estudia el código](#ejercicio-6-estudia-el-c%C3%B3digo)
  * [Ejercicio 7: Modifica el texto y el color de la página web del servidor](#ejercicio-7-modifica-el-texto-y-el-color-de-la-p%C3%A1gina-web-del-servidor)
  * [Ejercicio 8: Lanza los dos servidores a la vez (server1.py y server2.py)](#ejercicio-8-lanza-los-dos-servidores-server1py-y-server2py)
  * [Ejercicio 9: Conéctate a los servidores web de los compañeros de tu fila
](#ejercicio-9-con%C3%A9ctate-a-los-servidores-web-de-los-compa%C3%B1eros-de-tu-fila)
 * [Páginas HTML](#p%C3%A1ginas-html) 
   * [Ejercicio 10: Crea tu primera página web](#ejercicio-10-crea-tu-primera-p%C3%A1gina-web)
   * [Ejercicio 11: Modifica la página web](#ejercicio-11-modifica-la-p%C3%A1gina-web)
* [Sirviendo ficheros HTML](#sirviendo-ficheros-html) 
   * [Ejercicio 12: Servidor web con lectura de fichero html desde disco](#ejercicio-12-servidor-web-con-lectura-de-fichero-html-del-disco)
   * [Dos servidores web simultáneos](#ejercicio-13-dos-servidores-web-simultaneos)
* [Creando nuestra pequeña world wide web](#creando-nuestra-peque%C3%B1a-wold-wide-web)
   * [Ejercicio 14: Creando enlaces entre los dos servidores](#ejerciio-14-crea-enlaces-entre-los-dos-servidores)
   * [Ejercicio 15: Página con enlaces a servidores de toda la fila](#ejercicio-15-p%C3%A1gina-con-enlaces-a-los-servidores-de-toda-la-fila)
   * [Ejercicio 16: Página con enlaces a los servidores de las filas delanteras y traseras](#ejercicio-16-p%C3%A1gina-con-enlaces-a-los-servidores-de-las-filas-delanteras-y-traseras)
   * [Ejercicio 17: Páginas con enlaces entre bloques](#ejercicio-17-p%C3%A1ginas-con-enlaces-entre-bloques)


# Introducción

Ya conocemos el modelo **cliente-servidor** por la [práctica de la semana pasada](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor). Hemos programado un servidor que devuelve datos a un cliente (el precio de un servicio en €, moneda china y $), utilizando los **sockets** para hacer esta conexión

![Dibujo cliente-servidor con sockets](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L4/src/client-server-sockets.svg?sanitize=true)

En estas prácticas seguiremos **practicando con los sockets**. Pondremos en marcha un **servidor web**: es un programa que envía **páginas web** (HTML) a los clientes. Empezaremos por uno muy básico, construido a partir de lo que ya sabemos

# La web

La **web** sigue el **modelo cliente-servidor**. En internet hay unas máquinas, los **servidores web**, cuya misión es enviar las **páginas web** a los clientes que se conecten. Estos clientes son habitualmente nuestros **navegadores**

El **esquema original** es este:

![Dibujo del cliente-servidor web. Situación inicial](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L4/src/client-server-sockets-web-0.svg?sanitize=true)

Partimos de una máquina donde se ha arrancado el cliente (un **navegador**, por ejemplo Firefox). Tenemos otra máquina donde se ejecuta el **servidor web**, tiene almacenadas las pginas web (ficheros HTML) en el disco. Este servidor tiene un **socket** por donde escucha las **peticiones** que le llegan de los clientes. **El puerto por defecto para la web es el 80**

## Paso 1: Establecimiento de la conexión

Cuando escribimos la **URL** en el navegador, estamos solicitando una página web del servidor. En el cliente se crea un socket y se establece la **conexión con el servidor**. El servidor crea un nuevo **socket** de **envío/recepción** de datos para  **comunicarse** con el cliente. El socket original sigue permaneciendo a la escucha para recibir nuevas peticiones

![Paso 1: Establecimiento de la conexión](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L4/src/client-server-sockets-web-1.svg?sanitize=true)

Ahora el servidor y el cliente pueden **comunicarse** a través de sus "sockets azules". Al **escribir** envían datos y al leer los **reciben**. Hay una **comunicación bidireccional** establecida

## Paso 2: Cliente envía mensaje de solicitud de página web

El cliente toma la iniciativa (siempre) y envía un **mensaje de solicitud**, para obtener la página web que quiere ver

![Paso 2. Envío del mensaje de solicitud](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L4/src/client-server-sockets-web-2.svg?sanitize=true)

## Paso 3: El servidor web lee la página web del disco

El servidor recibe la **solicitud** y accede a su **disco** para leer la **página html** desde un **archivo**. Si se solicita una página que no está disponible, se devolverá un mensaje de error 

![Figura: Paso 3](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L4/src/client-server-sockets-web-3.svg?sanitize=true)

## Paso 4: El servidor envía un mensaje de respuesta

El servidor construye un **mensaje de respuesta**, que está formado por varios campos. Y al final incluye el contenido web solicitado. Se lo envía al cliente y cierra la conexión. Se queda esperando a atender a nuevos clientes

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L4/src/client-server-sockets-web-4.svg?sanitize=true)

## Paso 5: El navegador visualiza la página en la pantalla

El cliente ha recibido el **fichero html** con la página web. Se lo muestra al usuario en la **pantalla**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L4/src/client-server-sockets-web-5.svg?sanitize=true)

## Protocolo HTTP

Este intercambio entre cliente y servidor se realiza mediante el [protocolo HTTP](https://es.wikipedia.org/wiki/Protocolo_de_transferencia_de_hipertexto). En este protocolo se especifica el **formato de los mensajes** y todos los detalles para que la comunicación se realice correctamente. El protocolo permite que tanto cliente como servidor hablen "el mismo idioma" y se puedan entender. Lo veremos en más detalle más adelante

## Ejercicios

* **Ejercicio 1**: Conectarse al ordenador del profesor a través del navegador. Introducir la dirección IP directamente en el navegador ¿Qué sucede?

* **Ejercicio 2**: El profesor lanzará un servidor web en una IP y un puerto. Conectarse por el navegador. ¿Qué sucede ahora?

* **Ejercicio 3**: Conectarse desde el móvil o desde un portátil externo (conectados a Eduroam). ¿Qué sucede?


* **Ejercicio 4**: Conectarse a esta otra IP/Puerto con el móvil (a través de Eduroam) y desde el ordenador del laboratorio


# Mi primer servidor web

Ahora pasamos a la acción. Vamos a probar nuestro propio servidor web. Este es el código python del **servidor web verde** que habéis probado antes. Cuando te conectas a él a través del navegador, muestra una **mini-página web** con el fondo verde y un texto

```python
# Un servidor web muy basico, usando sockets directamente
import socket

# Configuracion del servidor: IP, Puerto
IP = "10.1.136.55"
PORT = 8097
MAX_OPEN_REQUESTS = 5


def process_client(clientsocket):
    """Funcion que atiende al cliente. Lee su peticion (aunque la ignora)
       y le envia un mensaje de respuesta en cuyo contenido hay texto
       en HTML que se muestra en el navegador"""

    # Leemos a traves del socket el mensaje de solicitud del cliente
    # Pero no hacemos nada con el. Lo descartamos: con independencia de
    # lo que nos pida, siempre le devolvemos lo mismo
    mensaje_solicitud = clientsocket.recv(1024)

    # Empezamos definiendo el contenido, porque necesitamos saber cuanto
    # ocupa para indicarlo en la cabecera
    # En este contenido pondremos el texto en HTML que queremos que se
    # visualice en el navegador cliente
    contenido = """
      <!doctype html>
      <html>
      <body style='background-color: blue'>
        <h1>Hola!</h2>
        <p>Soy el servidor Azul!!</p>
      </body>
      </html>
    """

    # Creamos el mensaje de respuesta. Tiene que ser un mensaje en
    # HTTP, o de lo contrario el navegador no lo entendera
    # (Hay que hablar HTTP)
    # Un mensaje HTTP esta compuesto de
    # Linea inicial
    # cabecera
    # Linea en blanco
    # Cuerpo (contenido a enviar)

    # -- Indicamos primero que todo OK. Cualquier peticion, aunque sea
    # -- incorrecta nos va bien (somos un servidor cutre...)
    linea_inicial = "HTTP/1.1 200 OK\n"
    cabecera = "Content-Type: text/html\n"
    cabecera += "Content-Length: {}\n".format(len(str.encode(contenido)))

    # -- Creamos el mensaje uniendo todas sus partes
    mensaje_respuesta = str.encode(linea_inicial + cabecera + "\n" + contenido)
    clientsocket.send(mensaje_respuesta)
    clientsocket.close()


# -----------------------------------------------
# ------ Aqui comienza a ejecutarse el servidor
# -----------------------------------------------

# Crear un socket para el servidor. Es por el que llegan las
# peticiones de los clientes. Sentido: Cliente -> Servidor
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

try:
    # Asociar el socket a la direccion IP y puertos del servidor
    serversocket.bind((IP, PORT))

    # Se trata de un socket de servidor, sobre el que escucharemos
    # Se permiten MAX_OPEN_REQUESTS solicitudes que se encolan antes
    # El resto se rechazan
    serversocket.listen(MAX_OPEN_REQUESTS)

    # Bucle principal del servidor. El servidor se queda escuchando
    # el "socket" hasta que llegue una conexion de un cliente
    # En ese momento la atiende. Para ello recibe otro socket que le
    # permite comunicarse con el cliente
    while True:
        # Esperar a que lleguen conexiones del exterior
        # Cuando llega una conexion nueva, se obtiene un nuevo socket para
        # comunicarnos con el cliente. Este sockets
        # contiene la IP y Puerto del cliente
        print("Esperando clientes en IP: {}, Puerto: {}".format(IP, PORT))
        (clientsocket, address) = serversocket.accept()

        # Ahora procesamos la peticion del cliente, pasandole el
        # socket como argumento
        # now do something with the clientsocket
        # in this case, we'll pretend this is a non threaded server
        print("  Peticion de cliente recibida. IP: {}".format(address))
        process_client(clientsocket)

except socket.error:
    print("Problemas usando el puerto {}".format(PORT))
    print("Lanzalo en otro puerto (y verifica la IP)")
```

El **código** está **comendado**. Para entender los detalles leerlo detenidamente. Aquí va un **resumen**:

* El **servidor** crea un **socket** y lo **configura**. Será el usado para recibir las conexiones de los clientes
* Se queda **bloqueado**, esperando a que le lleguen conexiones de clientes. Mientras no hay ningún cliente conectado no hace nada. **Sólo espera**
* Cuando se **conecta un cliente** se obtiene otro **socket** por el que se realizará la **comunicación con el cliente**. El socket anterior es para **atender las peticiones de conexión**, mientras que el nuevo es para en **envío y recepción de datos**
* Se llama a la función **process_client()**, pasándole el socket como argumento, para **atender al cliente**
* Esta función se encarga de leer el **mensaje de solicitud** del cliente y crear uno nuevo de **respuesta**, que incluye como **contenido** la mini-página web a entregar al cliente, que está escrita en **HTML**
* Se **cierra el socket** de conexión con el cliente y se retorna al **bucle principal**
* Se queda **esperando** la llegada de más clientes y se **repite el proceso**

## Ejercicio 5: Probando el servidor verde

 **Lanza** el servidor web en tu ordenador y conéctate desde el **navegador**. Sigue los siguientes pasos

* Escribe el programa y **grábalo** en el fichero **server1.py**
* Configura el servidor: pon la IP de tu máquina y elige un puerto
* Ejecútalo con el comando:

```
python3 server1.py
```
* Abre el navegador y conéctate al servidor

## Ejercicio 6: Estudia el código

Dedícale 10 ó 15 minutos a **leer el código** y entender **cómo funciona**. Pregunta todo lo que no entiendas

## Ejercicio 7: Modifica el texto y el color de la página web del servidor

* **Graba** el fichero con el nombre **server2.py** y modifícalo
* Elige un **color** para el **fondo**
* El color lo puedes configurar en la línea **HTML** que pone:

```html
 <body style='background-color: blue'>
```

Puedes describir los **colores** bien con **texto en inglés**: red, pink, orange, lightblue, black... o bien con un número en **hexadecimal** que indica la cantidad de cada uno de los colores básicos. Por ejemplo: #FFFF00 es amarillo

* Cambia el texto y escribe un **mensaje personalizado**
* Lanza el servidor

## Ejercicio 8: Lanza los dos servidores server1.py y server2.py

* Abre dos terminales, y lanza en cada uno de ellos un servidor. Uno será el servidor "Verde". El otro será el tuyo modificado
* Conéctate a ambos desde diferentes pestañas del navegador

## Ejercicio 9: Conéctate a los servidores web de los compañeros de tu fila

Lanza los dos servidores. Pregunta a tus compañeros de fila por sus IPs y puertos y conéctate a los servidores de todos ellos. **Uno en cada pestaña**

# Páginas HTML 

Las páginas web se hacen mediante un **lenguaje de marcas** denominado **HTML**. La última versión es el [HTML5](https://es.wikipedia.org/wiki/HTML5)

La **estructura básica** de los documentos es esta:

```html
<!doctype html>
<html>

  <head>
    <meta charset="utf-8">
    <title>Verde</title>
  </head>

   <body style='background-color: green'>
      <h1>Hola!</h2>
      <p>Soy el servidor Verde!!</p>
   </body>

</html>
```

La información puesta entre las etiquetas **\<head>** es la **cabeza**. No contiene información para visualizar, sino para el navegador (idioma, codificación de los caracteres, título a poner en la pestaña...). Lo que se encuentra entre las etiquetas **\<body>** es el **cuerpo**. Esta es la información que se visualiza en la pantalla

## Ejercicio 10: Crea tu primera página web

* Con el **editor de textos** Atom, crea un fichero llamado **index.html** con el código html del ejemplo anterior
* Desde una pentaña del navegador escribe: **file://** y navega hasta el directorio donde lo hayas guardado el fichero index.hmtl
* Clica sobre él y lo verás visualizado en la pantalla

## Ejercicio 11: Modifica la página web

* Haz algunos cambios en tu página (color de fondo, texto...)
* No es el objetivo que seas un maestro del html, sino simplemente jugar un poco con él, para familiarizarte
* En los [tutoriales del W3cshool](https://www.w3schools.com/) hay muchos ejemplos y es un buen sitio para aprender (si te intersa saber más de html y la web en general)
* En este otro enlace tienes una mini-guía sobre cómo empezar con html en los laboratorios de linux de la URJC: [HTML5: Estructurando la información](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/wiki/HTML5:-Estructurando-la-informaci%C3%B3n)

* Una de las cosas que debes aprender es a crear enlaces a otras páginas. En este ejemplo verás cómo añadir un enlace a la página de la URJC. Pruébalo y modifícalo para enlazar a otras webs

```html
<a href="http://www.urjc.es">Enlace a la URJC</a>
```

# Sirviendo ficheros HTML

En el **servidor web verde** que hemos hecho, el contenido en html lo hemos creado desde el propio programa en python. Lo normal es que las páginas web se encuentren en **ficheros HTML** guardados en disco. Nuestro objetivo será modificar el servidor anterior para que se lea el fichero, y su contenido se envíe a los clientes

## Ejercicio 12: Servidor web con lectura de fichero html del disco

* Modifica el servidor web de ejemplo para que el contenido lo lea de un **fichero html**
* Junto a los parámetros de configuración del servidor (IP, PUERTO, etc...) crea una nueva variable llamada por ejemplo **FILE_HTML** con el nombre del fichero .html a leer

## Ejercicio 13: Dos servidores web simultaneos

* Crea dos servidores web, llamados **server_f1.py** y **server_f2.py**. Cada uno devolverá el contenido de las páginas web almacenadas en los ficheros **f1.html** y **f2.html** respectivamente. Hacer que cada página tenga **un color de fondo diferente**, para que se distingan bien
* Lanza los dos servidores y conéctate a ellos a través del navegador para comprobar que funcionan
* Una vez que los tienes funcionando, NO los pares
* Comprueba que si se cambia el contenido de los ficheros f1 y f2 (con los servidores lanzados), los clientes recibirán las nuevas páginas web (sin necesidad de tener que lanzarlos)

# Creando nuestra pequeña Wold wide Web

Ahora que ya tenemos nuestros servidores listos y funcionando. Vamos a jugar con ellos.

## Ejerciio 14: Crea enlaces entre los dos servidores

* Modifica la página **f1.html** para incluir un **enlace** hacia el servidor_f2. Y vice-versa. Modifica **f2.html** para añadir otro enlace que te permita volver al servidor_f1
* Conéctate al servidor f1 desde el navegador y accede a f2 a través del enlace

## Ejercicio 15: Página con enlaces a los servidores de toda la fila

* Pide a tus compañeros de fila sus direcciones IP y el puerto del servidor f1
* Añade en f1.html los enlaces a TODOS los servidores f1 de tu file (y como desde ellos han creado enlaces a f2, tú también tendrás acceso)
* Como resultado, todos los de cada fila tendréis una página con enlace a las máquinas de todas vuestras filas

## Ejercicio 16: Página con enlaces a los servidores de las filas delanteras y traseras

* Pide la dirección IP y puerto del servidor f1 a un compañero de la fila de delante y de detrás
* Añade los enlaces a tu página f1.html
* Ahora tendrás acceso a todas las máquinas de tu bloque. Comprueba que puedes navegar por todas ellas

## Ejercicio 17: Páginas con enlaces entre bloques

* Finalmente, añadir enlaces desde cada fila hacia la fila corerspondiente del bloque contrario
* Ahora deberíamos poder navegador por todas las máquinas del laboratorio
* Hemos creado una mini **world wide web** con las máquinas del laboratorio :-)


