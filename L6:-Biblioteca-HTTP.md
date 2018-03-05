# Contenido
* [Introducción](#introducci%C3%B3n)
* [Servidor web de la biblioteca HTTP](#servidor-web-de-la-biblioteca-http)  
  * [Ejercicio 1: Lanzar servidor y ponerlo en marcha](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP#ejercicio-1-lanzar-servidor-y-ponerlo-en-marcha)
  * [Ejercicio 2: Conectarse a los servidores de otros compañeros](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP#ejercicio-2-conectarse-a-los-servidores-de-otros-compa%C3%B1eros)
* [Servidor 1: Manejador de la biblioteca HTTP](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP#servidor-1-manejador-de-la-biblioteca-http)
  * [Ejercicio 3: server1.py](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP#ejercicio-3-server1py)
* [Servidor 2: Usando nuestro propio manejador](#servidor-2-usando-nuestro-propio-manejador)
  * [Ejercicio 4: Server2.py](#ejercicio-4-server2py)
  * [Ejercicio 5: Server3.py](#ejercicio-5-server3py)
  * [Ejercicio 6: (Opcional) Servidor avanzado](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP#ejercicio-6-opcional-servidor-avanzado)
* [Servidor 4: Envío con POST](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP#servidor-4-env%C3%ADo-con-post)
  * [Ejercicio 7](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP#ejercicio-7)
  * [Ejercicio 8: Para practicar más](#ejercicio-8-para-practicar-m%C3%A1s)

# Introducción

Python incluye la [biblioteca HTTP](https://docs.python.org/3/library/http.html) para implementar **servidores web**, y **clientes**, más fácilmente. En la práctica anterior hicimos un [servidor web usando directamente sockets](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L5:-Sockets.-Servidor-web-mejorado). En esta practicaremos haciendo servidores con esta biblioteca

Usaremos un enfoque descendente. Empezaremos por el servidor proporcionado por la propia biblioteca e iremos creando nuevos servidores para conocer los **detalles internos**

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

# Servidor 1: Manejador de la biblioteca HTTP

Empezaremos a hacer nuestro **servidor web con código en python**. En esta primera versión, usaremos el propio **manejador que incorpora la biblioteca HTTP**. Será un servidor igual que el que hemos probado en el ejercicio 1, pero escrito en python

[Esta es la documentación del módulo http.server](https://docs.python.org/3/library/http.server.html#module-http.server), para hacer servidores

## Ejercicio 3: server1.py

En este ejercicio pondremos en marcha este código, con la idea de entender qué es lo que hace

* **Estudiar el código**

```python
import http.server
import socketserver

# -- Puerto donde lanzar el servidor
PORT = 8000

# -- Establecer como manejador el propio de la biblioteca http
# -- Es el objeto que se invocará cuando haya peticiones web
Handler = http.server.SimpleHTTPRequestHandler

# Bucle principal. Esperar conexiones web y atenderlas
with socketserver.TCPServer(("", PORT), Handler) as httpd:
    print("serving at port", PORT)

    # Entrar en el bucle principal
    # Las peticiones se atienden desde el manejador
    httpd.serve_forever()
```
* Crear el fichero **server1.py**. Guardarlo en la carpeta **server_web** y lanzarlo:

```bash
python3 server1.py
```

* Abrir el navegador y probarlo. El funcionamiento es el mismo que el del ejercicio 1, pero con nuestro código python

# Servidor 2: Usando nuestro propio manejador

Profundizaremos un poco más, y pondremos en marcha un **servidor web** en el que el **manejador lo implementaremos nosotros**, con nuestro propio código. Será un **manejador muy simple**: sólo devolverá un mensaje en pantalla así como el nombre del recurso solicitado

## Ejercicio 4: Server2.py

A continuación se muestra un ejemplo con nuestro propio manejador, para procesar las **peticiones tipo GET**. Realizar lo siguiente:

* **Estudiar** el código del servidor

```python
import http.server
import socketserver

# -- Puerto donde lanzar el servidor
PORT = 8000


# Clase con nuestro manejador. Es una clase derivada de BaseHTTPRequestHandler
# Esto significa que "hereda" todos los metodos de esta clase. Y los que
# nosotros consideremos los podemos reemplazar por los nuestros
class testHTTPRequestHandler(http.server.BaseHTTPRequestHandler):

    # GET. Este metodo se invoca automaticamente cada vez que hay una
    # peticion GET por HTTP. El recurso que nos solicitan se encuentra
    # en self.path
    def do_GET(self):

        # La primera linea del mensaje de respuesta es el
        # status. Indicamos que OK
        self.send_response(200)

        # En las siguientes lineas de la respuesta colocamos las
        # cabeceras necesarias para que el cliente entienda el
        # contenido que le enviamos (que sera HTML)
        self.send_header('Content-type', 'text/html')
        self.end_headers()

        # Este es el mensaje que enviamos al cliente: un texto y
        # el recurso solicitado
        message = "Hello world! " + self.path

        # Enviar el mensaaje completo
        self.wfile.write(bytes(message, "utf8"))
        print("File served!")
        return


# ----------------------------------
# El servidor comienza a aqui
# ----------------------------------
# Establecemos como manejador nuestra propia clase
Handler = testHTTPRequestHandler

# -- Configurar el socket del servidor, para esperar conexiones de clientes
with socketserver.TCPServer(("", PORT), Handler) as httpd:
    print("serving at port", PORT)

    # Entrar en el bucle principal
    # Las peticiones se atienden desde nuestro manejador
    # Cada vez que se ocurra un "GET" se invoca al metodo do_GET de
    # nuestro manejador
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        print("")
        print("Interrumpido por el usuario")

print("")
print("Servidor parado")
```

* Grabarlo en el fichero **server2.py**
* Lanzarlo
```bash
python3 server2.py 
```
* Abrir el navegador y observar lo que nos devuelve el servidor:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-03.png)

* Solicitar un **recurso diferente**, y comprobar lo que nos devuelve el servidor:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-04.png)

## Ejercicio 5: Server3.py

Modificar el servidor 2 para que se pueda acceder a **3 recursos diferente**: Al acceder a "/" devolverá la página **green.html**, al hacerlo a **/blue** devolverá la "blue.html" y con cualquier otro nos devolverá "pink.html"

## Ejercicio 6: (Opcional) Servidor avanzado

Este ejercicio es opcional, y sólo para aquellos que habiendo acabado los anteriores, quieran seguir profundizando

* Implementar un **servidor web** usando la biblioteca **http** que nos devuelva la **lista completa de ficheros del directorio actual** al acceder al recurso "/", y que nos devuelva cada uno de los **ficheros solicitados**. Si el recurso es el fichero.html, devolverá ese fichero. Si el recurso solicitado no se encuentra, se enviará un mensaje de respuesta de error (código 400)

# Servidor 4: Envío con POST

El siguiente ejemplo muestra cómo el servidor **recibe información introducida a través de un formulario**, usando el método **POST**

El servidor es el mismo que los anteriores, pero ahora añadidos el método **do_POST()** en el manejador

```python
# POST. Este metodo se invoca automaticamente cada vez que se reciben
    # una peticion POST
    def do_POST(self):

        # La primera linea del mensaje de respuesta es el
        # status. Indicamos que OK
        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()

        # -- La informacion que nos envia el cliente llega en el cuerpo
        # -- Leemos la longitud de los datos que nos envia de la
        # -- cabecera "Content-Length"
        content_length = int(self.headers['Content-Length'])

        # -- Leemos los datos recibidos, y los mostramos en la consola del
        # -- servidor
        post_data = self.rfile.read(content_length).decode("utf-8")
        print("Datos recibidos en servidor: {}".format(post_data))

        # Este es el mensaje que enviamos al cliente: un texto y
        # el eco de los datos recibidos del formulario
        message = "<p>Datos enviados al servidor!</p>"
        message += "<p> {} </p>".format(post_data)

        # Enviar el mensaaje completo
        self.wfile.write(bytes(message, "utf8"))
        return
```
## Ejercicio 7

Modificar el servidor **server3.py** para que procese las **peticiones POST**

* Añadir al server3.py el código anterior para procesar las **peticiones POST**
* Guardarlo como **server4.py**
* Lanzarlo
```bash
python3 server4.py
```
* Bajar el fichero html de prueba: [form.html](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/Download/form.html)
* Abrir el navegador y visualizar en **local** el fichero **form.html** (abrirlo desde el gestor de ficheros haciendo doble click). Nos aparecerá un formulario como este:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-05.png)

* Al introducir los datos y pinchar en **Enviar**, se invoca al método POST y los datos se mostrarán por la **consola del servidor**
```
serving at port 8000
127.0.0.1 - - [05/Mar/2018 12:52:13] "POST / HTTP/1.1" 200 -
Datos recibidos en servidor: nombre=Obijuan&edad=85
```
* En el **navegador** nos aparecerá esta información:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L6/pant-06.png)

## Ejercicio 8: Para practicar más

* Se propone como ejercicio hacer un servidor web de acceso a una base de datos (ficticia) de medicamentos. Al solicitar su recurso raiz ("/") devolverá un formulario donde se piden dos campos: el **nombre del medicamento** y el **laboratorio fabricante**. El servidor una página con información sobre ese medicamento (ficticia). En la página de respuesta deben figurar el nombre del medicamento solicitado y del laboratorio
