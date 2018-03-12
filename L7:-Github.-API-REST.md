* [Introducción](#introducci%C3%B3n)
* [Nuestra cuenta en Github](#nuestra-cuenta-en-github)
  * [Ejercicio 1: Créate una cuenta en Github](#ejercicio-1-cr%C3%A9ate-una-cuenta-en-github)
  * [Ejercicio 2: Crea el repositorio PER2018](#ejercicio-2-crea-el-repositorio-per2018)
  * [Ejercicio 3: Modifica el README](#ejercicio-3-modifica-el-readme)
  * [Ejercicio 4: Crea el directorio L7-practicas](#ejercicio-4-crea-el-directorio-l7-practicas)
  * [Ejercicio 5: Sube a Github el servidor web de la sesión anterior](#ejercicio-5-sube-a-github-el-servidor-web-de-la-sesi%C3%B3n-anterior)
* [Biblioteca HTTP.client](#biblioteca-httpclient)
  * [Ejercicio 6: Cliente con HTTP.client](#ejercicio-6-cliente-con-httpclient) 
  * [Ejercicio 7: Servidor de ficheros JSON](#ejercicio-7-servidor-de-ficheros-json)
  * [Ejercicio 8: Cliente de ficheros JSON](#ejercicio-8-cliente-de-ficheros-json)
  * [Ejercicio 9: Cliente que procese ficheros JSON](#ejercicio-9-cliente-que-procese-ficheros-json)
* [API REST](#api-rest)
  * [Api rest de Github](#api-rest-de-github)
    * [Ejercicio 10: Leyendo los repositorios de un usuario](#ejercicio-10-leyendo-los-repositorios-de-un-usuario)
    * [Ejercicio 11: Obtención del número de commits de tu primer repo](#ejercicio-11-obt%C3%A9n-el-n%C3%BAmero-de-commits-del-tu-primer-repo)
* [API REST de OpenFDA](#api-rest-de-openfda)
  * [Ejercicio 12: Obtener un medicamento y el nombre del fabricante](#ejercicio-12-obtener-un-medicamento-y-el-nombre-del-fabricante)


# Introducción

En esta práctica aprenderemos a manejar github, haremos clientes web usando la biblioteca HTTP.client y practicaremos con ficheros JSON y la API REST

# Nuestra cuenta en Github

En la [sesión 1 del laboratorio](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/tree/master/L1) usamos un **notebook de Jupyter** para presentar los conceptos de los **repositorios de código**. Jugamos un poco con [Github](https://github.com/) y [Gitlab](https://about.gitlab.com/), que son los más relevantes actualmente

Ha llegado el momento de **crearnos una cuenta** y **subir el código** a [Github](https://github.com/)

## Ejercicio 1: Créate una cuenta en github

* Entra en [Github](https://github.com/) y créate una cuenta. Puedes asociarla a la cuenta de correo que quieras (la personal es lo que se suele usar)
* Añade tu **nombre de usuario de github** en la entrada que hemos puesto en el **Foro de Aula Virtual**. Es muy importante que lo hagas, porque **será en github donde evaluaremos y corregiremos tus prácticas**
* Recuerda que github es un **repositorio público**: todo lo que subas lo podrá ver todo el mundo. Toda actividad que realices quedará también registrada: qué ficheros has subido, cuando, qué modificaciones...

## Ejercicio 2: Crea el repositorio PER2018

Lo siguiente es crear un repositorio donde irás subiendo las prácticas. Ve primero a tu **página principal de github**, cya URL será de al forma **https://github.com/Tu-usuario-github**.  En ella te aparecerá información sobre tu actividad y los repositorios que tienes. La página que me aparece a mí es:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-01.png)

Como todavía no tienes creado ningún repositorio ni tienes actividad, te aparecerá la mayoría de las cosas en blanco

Entra en la pestaña que pone **Repositories** y pulsa el **botón verde** de la esquina superior derecha que dice: **NEW**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-02.png)

Nos aparece una nueva página donde **introduciremos los datos** que nos piden:

* **Repository name** (Nombre del repositorio): PER2018
* **Description** (Descripción): Mis prácticas de Programación en Entornos de Red de 1º de Ingeniería Biomédica de la URJC
* **Marcar** la opción que dice **Initialize this repository with a README** (Inicializar este repositorio con un LEEME) 

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-03.png)

Pinchamos en el **botón verde** de **Create Repository** (Crear repositorio). Se crea el nuevo repositorio y nos aparece la página principal de este repo. De momento sólo contiene el fichero **README.md**, que es el que se visualiza en la parte inferior (Los ficheros REAME.md se muestran automáticamente al final de la página. Son los que se usan para la documentación de nuestro proyecto)

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-04.png)

## Ejercicio 3: Modifica el README

Los **ficheros de texto** se pueden **editar** directamente desde la **web de github**. Como ejercicio, editaremos el ficheros README. 

* **Pincha** en el nombre del fichero README.md

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-05.png)

* **Edita** el fichero. Pincha en el botón de edit de la parte derecha. **Introduce** el texto que quieras

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-06.png)

**NOTA**: Github utiliza un **lenguaje de marcado** muy sencillo, denominado [Markdown](https://guides.github.com/features/mastering-markdown/). Esto permite crear resaltados, poner imágenes, añadir títulos en nuestros ficheros de texto (es como una especie de HTML muy muy sencillo)

* **Guarda** los cambios. Pincha en el botón verde **Commit changes**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-07.png)

* **Observa** tu fichero en el repo. Podrás ver el nuevo texto introducido

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-08.png)

## Ejercicio 4: Crea el directorio L7-practicas

* Crea el directorio **L7-practicas** dentro del repositorio PER2018, donde **entregarás** los ficheros de prácticas hechos en la sesión de 7 de hoy

**Github sólo trabaja con ficheros**. No existe el concepto **directorio vacio**. Un directorio siempre tiene que **contener un fichero**. Por ello, para crear el directorio lo que hacemos es crear un **fichero vacío** (empty)

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-10.gif)

* Terminamos pinchando en el botón de **Commit New File**

# Ejercicio 5: Sube a Github el servidor web de la sesión anterior 

* En la [sesión de laboratorio L6](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L6:-Biblioteca-HTTP) hicimos varios servidores web. **Sube a tu github** el realizado en el ejericico 5 (**server3.py**), y las páginas HTML usadas

En esta **animación** se muestra **cómo se sube** el fichero server3.py

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L7/pant-11.gif)


# Biblioteca HTTP.client

La **biblioteca HTTP.client** nos permite implementar **clientes web** de manera muy sencilla. Aquí hay **un ejemplo** de un cliente que realiza una petición de tipo **GET**, del recurso raiz: "/"

```python
# -- Ejemplo de cliente web que usa la biblioteca http.client
import http.client

PORT = 8001

# Conectarse con el servidor
conn = http.client.HTTPConnection('localhost', PORT)

# -- Enviar un mensaje de solicitud (Verbo: GET), Recurso: Raiz
conn.request("GET", "/")

# -- Leer el mensaje de respuesta recibido del servidor
r1 = conn.getresponse()

# -- Imprimir la linea de estado de la respuesta
print(r1.status, r1.reason)

# -- Leer el contenido de la respuesta y converirlo a una cadena
data1 = r1.read().decode("utf-8")

# -- Imprimir el fichero html recibido
print(data1)
```
## Ejercicio 6: Cliente con http.client

* **Estudia** el código del cliente http.client para asegurarte de que lo comprendes

* **Lanza** en un terminal el **server3**. Si no lo tines hecho, o no te funciona, puedes usar este: [server3.py](https://raw.githubusercontent.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/master/wiki/L6/Download/server3.py)

* **Lanza el cliente** en otro terminal y comprueba que recibe el fichero green.html (aparecerá el código html en la pantalla)

* **Modifica** el recurso solicitado para asegurarte que lo recibe (/blue, /otracosa...)

## Ejercicio 7: Servidor de ficheros json

* Modificar el servidor para que envíe cualquier fichero .json que se le pida. El recurso se interpretará como el fichero json a enviar (Ojo con el "/" inicial, habrá que eliminarlo). El "**content type**" para json es "**application/json**"

* Crear un par de ficheros .json. Usar como cliente el navegador para comprobar que se están recibiendo correctamente los ficheros pedidoshttps://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L7:-Github.-API-REST

## Ejercicio 8: Cliente de ficheros .json

* Implementar un cliente que solicite estos ficheros .json. Se usará con el servidor del ejercicio 7, pero en vez del navegador, se usará nuestro propio cliente

## Ejercicio 9: Cliente que procese ficheros .json

* Crear un fichero .json que contenga la **información de una asignatura de vuestro grado**. Los campos que tendrá son:
  * **Nombre de la asignatura**
  * **Curso**
  * **Nombre de la titulación** a la que pertenece la asignatura
  * Una lista de los **temas de la asignatura**. Cada tema tendrá los siguientes campos:
    * **Numero de tema**
    * **Titulo del tema**
    * **Número de horas** de clase que llevará cada tema (Inventaros los valores)

* Hacer un **cliente** que solicite este fichero al servidor, y que lo procese: Deberá leer la información del fichero y sacar una **ficha** impresa por pantalla, con los campos y sus valores. Al final de la ficha deberá indicar el **número de temas** así como el **número total de horas** (sumará las horas de todos los temas)

# API REST

La mayoría de las webs, están pensadas para que las usemos los humanos. Nos conectamos a ellas y obtenemos información: google, github, google maps, openfda...  Sin embargo, muchas de ellas ofrecen una interfaz para que **aplicaciones clientes** puedan leer esta información directamente

Una de las interfaces más usadas se llama API REST, y se basa en la solicitud de **ficheros .json**, que contiene la información que queremos. La implementación se realiza usando el **protocolo HTTP** (el mismo que el de la web)

## API REST de Github

* Aquí puedes acceder a la información de la [API REST de github](https://developer.github.com/v3/)
* Cada web tiene su propia API diferente
* Tienen la ventaja de que se pueden lanzar consultas directamente desde el navegador. Esto ayuda mucho a la hora de desarrollar las aplicaciones clientes
* A la API REST de github se accede mediante esta URL: [api.github.com](api.github.com)
* Y luego se indica el recurso al que se quiere acceder. Por ejemplo, para leer todos los repositorios que tiene el usuario Obijuan, el recurso sería: /users/Obijuan/repos
* Directamente en el navegador escribiríamos:

```
https://api.github.com/users/Obijuan/repos
```

* Esto se corresponde con la siguiente **solicitud HTTP** sobre el servidor **api.github.com:**

```
GET /users/Obijuan/repos 
```

### Ejercicio 10: Leyendo los repositorios de un usuario

El siguiente código es un ejemplo que usa la **biblioteca http.client** para leer todos los repositorios del usuario Obijuan de github. Luego se accede a la información del **primer repositorio** y se localiza a su creador

```python
import http.client
import json

headers = {'User-Agent': 'http-client'}

conn = http.client.HTTPSConnection("api.github.com")
conn.request("GET", "/users/Obijuan/repos", None, headers)
r1 = conn.getresponse()
print(r1.status, r1.reason)
repos_raw = r1.read().decode("utf-8")
conn.close()

repos = json.loads(repos_raw)

repo = repos[0]
print("The owner of the first repository is", repo['owner']['login'])
```

* Prueba este cliente. Cambia el nombre del usuario por el tuyo de github

### Ejercicio 11: Obtén el número de commits del tu primer repo

* Modifica el cliente anterior para imprimir en pantalla el número de commits realizados sobre tu primer repositorio en github  (Ayuda: [Busca en la API de google](https://developer.github.com/v3/repos/commits/))

## API REST de OpenFDA

La [FDA](https://es.wikipedia.org/wiki/Administraci%C3%B3n_de_Alimentos_y_Medicamentos) es la administración de alimentos y medicamentos de Estados Unidos, una entidad que regula todos los alimentos, cosméticos y medicinas. Tienen una **base de datos** de todos ellos, accesible a través del proyecto [OpenFDA](https://open.fda.gov/)

El acceso a esta información se hace a través de una API REST, cuya documentación [se encuentra en este enlace rest](https://open.fda.gov/api/)

Esta **base de datos** la utilizaremos hasta el final del curso, y la tendréis que usar en vuestro **proyecto final**

### Ejercicio 12: Obtener un medicamento y el nombre del fabricante

* Reto: Con lo que ya sabes, ¿Serías capas de obtener de esta URL [https://api.fda.gov/drug/label.json](https://api.fda.gov/drug/label.json) el identificador del medicamento/producto (id), su propósito y el fabricante? 


