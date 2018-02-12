# Contenido

* [Introducción](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#introducci%C3%B3n)
* [Internet](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#internet)
  * [Direcciones IP](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#direcciones-ip)
  * [Ping: ¿Hola? ¿Hay alguien?](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#ping-hola-hay-alguien-ah%C3%AD)
  * [Nombres de dominio](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#nombres-de-dominio)
  * [Puertos](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#puertos)
* [Modelo Cliente-Servidor](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#modelo-cliente---servidor)
  * [Sockets](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#sockets)
  * [Mi primer cliente](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#mi-primer-cliente)
    * [Creando el socket](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#creando-el-socket)
    * [Conexión con el programa remoto](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#estableciendo-la-conexi%C3%B3n-con-el-programa-remoto)
  * [Programa Servidor](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L3:-Sockets.-Modelo-Cliente---Servidor#programa-servidor)
  * [Intercambiando datos entre cliente y servidor](#intercambiando-datos-entre-cliente-y-servidor)

# Introducción

En esta práctica empezaremos a trabjar con **redes de ordenadores**, y crearemos nuestros primeros programas sencillos para **conectarse entre ellos a través de internet**. Todavía no conocemos los conceptos fundamentales, pero empezaremos primero "haciendo", para tener una primera intuición

# Internet

Internet es una **red de ordenadores** conectados, a nivel mundial. Para que se puedan comunicar entre ellos, es necesario identificar sus conexiones. Para eso usamos las **direcciones IP**

## Direcciones IP

Las **direcciones IP** identifican la **conexión** de un dispositivo (móvil, ordenador...) a internet. Están formadas por cuatro números entre 0 y 255 separados por punto. Un **ejemplo de dirección IP** sería esta: **212.128.254.130**

¿Tienes ahora mismo tu móvil conectado por wifi y puedes navegar? Entonces tu móvil **tiene asignada un dirección IP**

* **Ejercicio 1**: Averigua **la dirección IP de tu móvil** y apúntala. Búscalo en los ajustes de la wifi

Esta dirección identifica a tu **conexión** a Internet actual. NO es un número fijo. Cuando te conectes a Internet desde otra wifi diferente, se te asignará otra **dirección IP diferente**

* **Ejercicio 2**: Cuando llegues a tu casa, o a otro sitio que no sea la Universidad, conéctate a la wifi y apunta la dirección IP. Compáralas

Con los ordenadores ocurre lo mismo: al estar conectados a Internet, tienen asignada una dirección IP. Vamos a **obtener la dirección IP** de tu ordenador del laboratorio. Desde Ubuntu lo obtenemos desde **Configuración del Sistema/RED**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L3/Sockets/Pant-01.gif)

También lo podemos hacer desde la **línea de comandos** (a.k.a *modo hacker*) usando el comando **ifconfig**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L3/Sockets/Pant-02.gif)

## Ping: ¿Hola? ¿Hay alguien ahí?

Una vez que **conocemos la dirección IP** de una máquina, podemos empezar a experimentar. Una de las cosas que se puede hacer es preguntar a esa máquina si está funcionando. Una especie de llamada del tipo: **¿Hola? ¿Hay alguien en casa?**

Se hace ejecutando el comando **Ping** desde la línea de comandos, seguido de la **dirección IP** a la que se quiere preguntar. Por ejemplo:

```
ping 212.128.254.129
```

En esta **animación** lo vemos en acción

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L3/Sockets/Pant-03.gif)

Para **terminar** de hacer ping pulsamos las teclas **Ctrl-C**

Cada línea que aparece es un mensaje que se ha enviado a la máquina con esa dirección IP, en el que aparece al final el **tiempo en milisegundos** que ha tardado en responder

```
obijuan@alpha02:~$ ping 212.128.254.129
PING 212.128.254.129 (212.128.254.129) 56(84) bytes of data.
64 bytes from 212.128.254.129: icmp_seq=1 ttl=64 time=0.721 ms
64 bytes from 212.128.254.129: icmp_seq=2 ttl=64 time=0.503 ms
64 bytes from 212.128.254.129: icmp_seq=3 ttl=64 time=0.670 ms
```
En responder al primer mensaje ha tardado **0.721ms**, en responder al segundo **0.503** y en responder al tercero **0.670ms**

El ping se utiliza para saber si hay acceso a una máquina (puede estar caida) y para evaluar el retardo que hay a esa máquina

* **Ejercicio 3**: Haz ping desde tu máquina a tu propia máquina (usando la dirección IP de tu máquina). ¿Funciona?

* **Ejercicio 4**: Pídele a tu compañero de al lado la dirección IP de su ordenador, y hazle un ping. ¿Qué retardo obtienes? Compáralo con los retardos del ejercicio 3

* **Ejercicio 5**: Haz ping a tu teléfono móvil. ¿Funciona? ¿Qué retardos hay?

## Nombres de Dominio

Cuando usamos internet, no tenemos que conocer las IP de las máquinas. Nos basta con conocer el **nombre de dominio** de la máquina. El [servicio DNS](https://es.wikipedia.org/wiki/Sistema_de_nombres_de_dominio), es un directorio donde están asociados los **nombres de las máquinas** con sus **direcciones de IP**. De esta forma, cuando nos conectamos a una web, introducimos el nombre. Por ejemplo www.urjc.es

Con el comando **ping** también podemos usar los **nombres de dominio**. Esto nos permite conocer la dirección IP de ese dominio

* **Ejercicio 6**: Haz ping a **www.urjc.es** y obtén su dirección IP

* **Ejercico 7**: Haz ping a esa dirección IP, para comprobar si funciona

* **Ejercicio 8**: Abre un navegador web, y conéctate a la web de la urjc introduciendo su dirección IP, en vez de su nombre de dominio. ¿Funciona?

## Puertos

Dentro de cada ordenador hay muchos **programas ejecutándose a la vez**, cada uno haciendo una cosa diferente (Se denominan procesos). Para comunicarnos con ellos, no basta sólo la **dirección IP** de la máquina, sino tambien un número que **identifique** la conexión con esa aplicación: Se denomina **puerto**

De esta forma, para **establecer comunicación** con un programa que se ejecuta en **otra máquina**, necesitamos disponer de esta información: **Dirección IP** y **Puerto**

El **servicio web** utiliza el **puerto 80**. Esto significa que el programa que se encarga de enviarnos las páginas que solicitamos se encuentra en el puerto 80, y para comunicarnos con él, tendremos que usar el par **(IP, 80)**

Desde el **navegador** podemos acceder a otros puertos, para comunicarnos con los procesos que escuchan en ellos. La forma de hacerlo es **añadir el puerto** al final de la IP, separado por el carácter "**:**". Por ejemplo: **216.58.211.228:80**

* **Ejercicio 9**: Conectarse a la web de la URJC utilizando la notación IP:80 desde el navegador. ¿Funciona?

* **Ejercicio 10**: Conéctate al puerto 81 de la IP de la URJC usando el navegador. ¿Funciona? ¿Qué crees que está pasando?

# Modelo Cliente - Servidor

Un modelo muy usado en la comunicación de dos máquinas en internet es el de **Cliente** - **Servidor**. Es el usado, por ejemplo, en la **web**. El cliente es un programa que hace **peticiones** a otro ordenador, que se denomina **servidor**. En el caso de la web, el cliente es el navegador, que le pide las páginas web, con su contenido (imágenes, sonido...) al servidor.  El servidor no hace nada por sí solo. Se queda esperando a que llegue un cliente con una petición para atenderle

## Sockets

La comunicación entre dos programas que están en diferentes máquinas de la red (aunque también pueden estar en la misma), se realiza mediante la utilización de [Sockets](https://es.wikipedia.org/wiki/Socket_de_Internet). Son objetos abstractos que implementan toda la funcionalidad para realizar la **comunicación** entre un **cliente** y un **servidor**

Como cualquier otro "Objeto", los *sockets* hay que **crearlos** inicialmente, dándole unos **parámetros de configuración**. Luego utilizaremos sus **métodos** para conectarse a otra aplicación a partir de su **IP** y **puerto**

## Mi primer cliente

Vamos a crear un **primer cliente**, que simplemente se conecte a un servidor, y no haga nada más

### Creando el socket

Lo primero es **crear el socket**

```python
import socket

# Primero creamos el socket
# Siempre utilizaremos esos parámetros:
#  tipo de socket: AF_INET y SOCK_STREAM
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Obtener informacion sobre el socket creado
print()
print("Socket creado:")
print(s)
```

* **Ejercico 11**: Crear un fichero nuevo con este código y llamarlo **cliente1.py**. Ejecutarlo con el siguiente comando:

```
python3 cliente1.py
```

Simplemente se nos escribirá en pantalla la información de este socket:

```
Socket creado:
<socket.socket fd=3, family=AddressFamily.AF_INET, type=SocketKind.SOCK_STREAM, proto=0, laddr=('0.0.0.0', 0)>
```

El único campo que nos interesa es **laddr** (local address), que contiene la **dirección IP** de nuestra máquina y el puerto a través del que realizar la conexión. Como lo acabamos de crear, tanto su **IP** como el **puerto** están a **0**

### Estableciendo la conexión con el programa remoto

Una vez que tenemos el socket creado, nos conectamos a otro proceso en otra máquina. Elegiremos el **servidor www.urjc.es** y el **puerto 80** (Servidor web)

El programa completo es este

```python
import socket

# Primero creamos el socket
# Siempre utilizaremos esos parámetros:
#  tipo de socket: AF_INET y SOCK_STREAM
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Obtener informacion sobre el socket creado
print()
print("Socket creado:")
print(s)


# Ahora nos conectamos al servidor web de la universidad
# que se encuentra en el puerto 80
# Podemos usar tanto el nombre de dominio como su IP
s.connect(("www.urjc.es", 80))

# Imprimimos de nuevo el Socket para ver como ha cambiado
print()
print("Conexión establecida. Socket: ")
print(s)
```
* **Ejercicio 12**: Guardar en el código anterior en el fichero **cliente-2.py** y lo ejecutarlo

```
python3 cliente-2.py
```

La **nueva información** que obtenemos es:

```
Conexión establecida. Socket: 
<socket.socket fd=3, family=AddressFamily.AF_INET, type=SocketKind.SOCK_STREAM, proto=0, laddr=('212.128.254.130', 43324), raddr=('212.128.240.50', 80)>
```

Nos fijamos en los campos **laddr** y **raddr**:

* **laddr** (Local address): Comprobar si esa IP es la de tu máquina
* **raddr**: (remote address): Comprobar si esa IP es la de la URJC

Una vez que se ha establecido la conexión, el socket es un objeto que contiene toda la información necesaria para poder comunicarse el proceso cliente con el servidor. Ambos programas se identifican mediante las IPs de sus máquinas y el número de puerto asignado

* **Ejercicio 13**: Modificar el programa para conectarse con el servidor que hay en la urjc en el puerto 81 ¿Qué sucede? ¿Qué está pasando?

## Programa servidor

En uno de los ordenadores lanzamos un programa **servidor en python**. Lo único que hace es contar el número de conexiones y sacar por pantalla la información del **cliente conectado**. Luego cierra la conexión y se queda esperando al siguiente cliente

```python
import socket

PORT = 8080
IP = "10.1.152.65"
MAX_OPEN_REQUESTS = 2

# Numero de conexiones establecidas, para llevar la cuenta
# en la pantalla
n = 0

# Crear un socket para recibir peticiones
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Obtener el nombre del servidor, del sistema
# hostname = socket.gethostname()

try:
    # Asociar el socket a este servidor y el puerto elegido
    serversocket.bind((IP, PORT))

    # Configurar el socket: modo servidor
    serversocket.listen(MAX_OPEN_REQUESTS)

    while True:

        # Esperar conexiones
        print()
        print("Esperando Conexiones en {} {}".format(IP, PORT))
        (clientsocket, address) = serversocket.accept()

        # Se ha recibido una conexión de un cliente
        # Incrementar el numero de conexiones y mostrar informacion
        # sobre la conexion recibida
        n += 1
        print("Conexion {}".format(n))
        print(clientsocket)
        print("Conexion desde: {}".format(address))

except socket.error:
    print("Problemas using port %i. Do you have permission?" % PORT)


```

Lo **lanzamos** en el **ordenador del profesor** con este comando:

```
python3 server1.py
```

* **Ejercicio 14**: Este servidor se lanzará en uno de los ordenadores del laboratorio (el del profesor). Abre un navegador y conéctate a esa dirección y ese puerto. ¿Qué sucede en el servidor? ¿Qué sucede en tu navegador?

* **Ejercicio 15**: Modifica el cliente para conectarse con el servidor. Ejecútalo y comprueba que aparece tu IP en el proyector

* **Ejercicio 16**: Grabar el código del servidor en el fichero **server1.py**. Configura tu dirección IP y ejecutarlo. Habla con el compañero de al lado para que tu cliente se comunique con tu servidor, y vice-versa

## Intercambiando datos entre cliente y servidor

Empezaremos a intercambiar datos entre el cliente y el servidor. Este es el programa **cliente**

```python
import socket

IP = "10.1.152.65"
PORT = 8091

# create an INET, STREAMing socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
print(s)

try:
    s.connect((IP, PORT))
except OSError:
    print("Socket already used")
    # But first we need to disconnect
    s.close()
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect((IP, PORT))

print("Read from the server", s.recv(2048).decode("utf-8"))
```
* **Ejercicio 17**: Grábalo en el fichero **client_cocket_data.py** y ejecútalo. ¿Qué ocurre?

Lazamos el servidor en el ordenador del profesor. El código es este:

```python
import socket

PORT = 8091
IP = "10.1.152.65"
MAX_OPEN_REQUESTS = 5
SERVICE_PRICE_EUROS = 20
# RMB is the China currency: Renminbi is the currency, Yuan is the unit
SERVICE_PRICE_RM = SERVICE_PRICE_EUROS/0.13


def process_client(clientsocket):
    print(clientsocket)
    send_message = "Hello from the server: %i€ needed\n" % SERVICE_PRICE_EUROS
    # utf8 supports all lanaguages chars
    send_message += "你好从服务器：需要: %i¥ 需要\n" % SERVICE_PRICE_RM
    # Serializing the data to be transmitted
    send_bytes = str.encode(send_message)
    # We must write bytes, not a string
    clientsocket.send(send_bytes)
    clientsocket.close()


# create an INET, STREAMing socket
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
# bind the socket to a public host, and a well-known port
# hostname = socket.gethostname()
# Let's use better the local interface name
hostname = IP
try:
    serversocket.bind((hostname, PORT))
    # become a server socket
    # MAX_OPEN_REQUESTS connect requests before refusing outside connections
    serversocket.listen(MAX_OPEN_REQUESTS)

    while True:
        # accept connections from outside
        print("Waiting for connections at %s %i" % (hostname, PORT))
        (clientsocket, address) = serversocket.accept()
        # now do something with the clientsocket
        # in this case, we'll pretend this is a non threaded server
        process_client(clientsocket)

except socket.error:
    print("Problemas using port %i. Do you have permission?" % PORT)

```

* **Ejercicio 18**: Modifica el cliente para que se pueda conectar a este servidor. Ejecútalo. ¿Qué ocurre?

* **Ejercicio 19**: Estudia el código para ver cómo recibe el cliente los datos que le envía el servidor

* **Ejercicio 20**: Modifica el servidor para que envíe un mensaje indicando el precio en dólares (además de en euros y la moneda china). Ejecuta tanto el cliente como el servidor en tu propia máquina para comprobar que funciona. Estudia el código del servidor para entenderlo bien 

* **Ejercicio 21**: Habla con un compañero para conectarte a su servidor con tu cliente, y vice-versa

* **Ejercicio 22**: Haz un programa servidor que envíe un mensaje de bienvenida a todos los que se conectan. Llevar la cuenta interna del número de conexiones recibidas e indicárselo en el mensaje al usuario. Elegir un número sorpresa N (calculado aleatoriamente al arrancar el servidor, entre 0 y 20). El cliente cuya conexión haga la número N, recibirá un mensaje de bienvenida diferente  


