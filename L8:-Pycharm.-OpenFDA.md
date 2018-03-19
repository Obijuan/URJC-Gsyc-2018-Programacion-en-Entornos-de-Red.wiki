* [Introducción](#introducci%C3%B3n)
* [Pycharm](#pycharm)
  * [Arrancando Pycharm](#arrancando-pycharm)
  * [Bajando nuestro proyecto de Github](#bajando-nuestro-proyecto-de-github)
  * [Creando un programa desde cero](#creando-un-programa-desde-cero)
  * [Ejecutando el programa](#ejecutando-el-programa)
  * [Depurador: Ejecución paso a paso](#depurador-ejecuci%C3%B3n-paso-a-paso)
  * [Subiendo cambios a github](#subiendo-los-cambios-a-github)
* [OpenFDA](#openfda)
* [Prácticas con OpenFDA](#pr%C3%A1cticas-con-openfda)
  * [Práctica 0](#pr%C3%A1ctica-0)
  * [Práctica 1](#pr%C3%A1ctica-1)
  * [Práctica 2](#pr%C3%A1ctica-2)
  * [Práctica 3](#pr%C3%A1ctica-3)


# Introducción

En esta práctica aprenderemos a usar el entorno de desarrollo [pycharm](https://www.jetbrains.com/pycharm/) (Community edition). Es un entorno **libre y multiplataforma**, que se integra muy bien con **github** e incorpora un **depurador** muy fácil de usar. Haremos prácticas con [OpenFDA](https://open.fda.gov/), una **base de datos abierta** con los medicamentos y productos gestionados por la Administración de alimentos y medicamentos de Estados Unidos ([FDA](https://es.wikipedia.org/wiki/Administraci%C3%B3n_de_Alimentos_y_Medicamentos))

# Pycharm

El Entorno de desarrollo pycharm es **libre y multiplataforma**, y [se puede descargar desde este enlace](https://www.jetbrains.com/pycharm/download/). Te lo puedes instalar en tu ordenador casa para hacer las prácticas en él, si quieres. 

## Arrancando Pycharm

En los **laboratorios de Linux** de la URJC ya está instalado. Para arrancarlo ve a la esquina superior izquierda, pincha en el logo de ubuntu y escribe **pycharm**. Haz click en el icono para arrancarlo

Si es la **primera vez que lo arrancas** desde tu cuenta, nos aparecerán más pantallas para configurarlo. Pinchamos en el botón de siguiente, como vemos en esta **animación**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-02.gif)

Al final nos aparecerá una **ventana** como esta

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-02.png)

Crearemos nuestro primer proyecto bajándolo de **github**

## Bajando nuestro proyecto de github

Vamos a crear un proyecto **bajándolo desde github**. En [la sesión anterior](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L7:-Github.-API-REST#nuestra-cuenta-en-github) ya teniamos creado el **epositorio PER2018** con algunos programas en python creados y subidos. Si no lo tienes creado, sigue las instrucciones de [la sesión anterior](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L7:-Github.-API-REST#nuestra-cuenta-en-github) para ello. Es **muy importante** que tengas tu cuenta creada en github, y que nos **mandes tu usuario** en el foro del Aula virtual de la asignatura

Desde la pantalla anterior de pycharm, pinchamos en la tercera opción **Checkout from version control**. Nos aparecerá otra pantalla donde **introducir las credenciales** para acceder a **nuestra cuenta de github**. Los pasos son:

* Pinchamos en **Create API Token**
* Introducimos nuestro **usuario** y **password** de **github**
* Pinchamos en **Login**. Al cabo de unos segundos nos aparecerá la ventana anterior con unas **credenciales** obtenidas de github
* Volvermos a pinchar en **Login**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-03.gif)

Con esto ya estamos autenticados en github, y pycharm podrá acceder a nuestros proyectos alojados allí. Ahora seleccionamos el repositorio que creamos en la sesion pasada: PER2018

* Desplegamos la primera opción (github repository URL) y buscamos nuestro repositorio
* Pinchamos en **Clone**. Se nos empieza a bajar el proyecto de github
* Nos pregunta si queremos **abrir el proyecto**. Pinchamos en **YES**
* Se abre pycharm. Nos aparece una ventana con consejos. Pinchamos en **Close**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-04.gif)

En la parte de la izquierda, **desplegamos la carpeta PER2018** y veremos los ficheros que tenemos en ella. Pinchamos en alguno de los **ficheros python**. Se nos **abrirá** en la derecha

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-06.png)

En algún momento nos puede salir una ventana preguntándonos si queremos añadir al repositorio git el **fichero vcs.xml**. Pinchamos en **NO**. Sólo subiremos ficheros .py

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-05.png)

## Creando un programa desde cero

Para aprender a manejar **pycharm**, crearemos un **programa desde cero**, dentro del proyecto que ya tenemos abierto (PERN2018). Para ello nos vamos al menú **File/new** y luego seleccionamos **Python file**. Escribirmos el nombre del fichero, por ejemplo **prueba1** y pinchamos en **OK**. Nos preguntará si queremos añadirlo al repositorio. Le decimos que **YES**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-07.gif)

Escribimos este programa, que escribe mensajes en la **consola** y tiene un **bucle**

```python
print("Mi primer programa en pycharm")
print("Practiquemos con un bucle")

for i in range(5):
    print("Linea: {}".format(i))
    print("  Probando....")

```

Lo grabamos con **File/Save** o el atajo **Control-S**

## Ejecutando el programa

Para ejecutarlo vamos a la opción **Run/Run**. Seleccionamos que queremos ejecutar el programa **prueba1**. Comienza su ejecución. En la consola podemos ver los mensajes que ha escrito

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-08.gif)

Las siguientes veces nos aparecerá directamente en el menú la opción **Run/Run 'prueba1'**. También tenemos acceso dando al **botón derecho** y marcando Run 'prueba1'

## Depurador: Ejecución paso a paso

Para encontrar problemas en un programa, usamos el **depurador**. Nos permite ir ejecutando el programa **instrucción a instrucción**, y viendo el valor de las variables.

Lo primero que hacemos es establecer un **punto de ruptura** (Breakpoint): es la instrucción donde se parará el programa al llegar a ella. En nuestro ejemplo marcaremos la línea 5, que se corresponde con la primera instrucción print que está **dentro del bule**

Luego arrancamos la depuración desde la opción del menú **Run/Debug** y seleccionamos el programa **prueba1** (Igual que al ejecutar). El programa arranca y en la consola podemos ver los mensajes enviados por las dos primeras instrucciones: "Mi primer programa en pycharm" y "Practiquemos con un bucle". El programa estará parado en la línea 5O. Observamos que  en la línea 4 aparece la variable i con el valor 0: significa que en este momento, i vale 0. 

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-09.gif)

Pinchando en el icono mostrado en la animación (Step Over), o pulsando la tecla F8, ejecutamos la instrucción actual y luego se para nuevamente. Ahora nos aparece en la consola el siguiente mensaje: "Línea: 0" y el programa está parado en la linea 6. Dándole sucesivamente al F8, vamos ejecutando el resto de introcciones y vemos todo lo que va sucendiendo. Al terminar aparece el mensaje **process finished with exit code 0**

## Subiendo los cambios a github

Ahora subiremos este nuevo fichero a nuestro repositorio de github. Observamos que su nombre, en la zona de la izquierda, tiene color verde. Esto significa que se ha modificado y no se han subido los cambios todavía. Para subir le le damos a la opción **VCS/Commit**. Escribimos un mensaaje explicando los cambios (esto es obligatorio). Desplegamos el **botón de Commit** y pinchamos en la opción **Commit and Push**. En la siguiente ventana pinchamos en **Push**. En unos segundos el fichero se subirá a github y nos aparecerá el mensaje indicando qué ha ocurrido. Si todo ha ido bien, pondrá: ***Push successful**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-10.gif)

Por último comprobamos desde el navegador que nuestro ficheros está en **nuestro repositorio**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-11.png)

# OpenFDA

La [FDA](https://es.wikipedia.org/wiki/Administraci%C3%B3n_de_Alimentos_y_Medicamentos) es la administración de alimentos y medicamentos de Estados Unidos, una entidad que regula todos los alimentos, cosméticos y medicinas. Tienen una **base de datos** de todos ellos, accesible a través del proyecto [OpenFDA](https://open.fda.gov/)

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L8/pant-12.png)

El acceso a esta información se hace a través de una API REST, cuya documentación [se encuentra en este enlace rest](https://open.fda.gov/api/)

Esta **base de datos** la utilizaremos hasta el final del curso, y la tendréis que usar en vuestro **proyecto final**

# Prácticas con OpenFDA

Para el **proyecto final de la asignatura**, haremos un programa que obtenga información de **OpenFDA**. Para aprender haremos las siguientes prácticas

## Práctica 0

**Objetivo**: Crear la infraestructura de entrega de prácticas

1. Crea un **repositorio nuevo** en tu cuenta de github llamado **openfda**  (Es importante que lo crees con este mismo nombre, con todo en minúsculas). Asegúrate también que lo creas con un fichero **README.md** por defecto
2. Cierra el proyecto actual de pycharm (File/Close Project)
3. Crea el **proyecto openfda** en pycharm, desde la opción de bajarlo de github
4. Ya estamos listo para hacer el resto de prácticas

## Práctica 1 

**objetivo**: Tener un primer contacto con la API REST de OpenFDA. Aprender a bajar objetos de ella

1. Crear la carpeta **openfda-1** dentro del proyecto openfda que hemos creado con pycharm
2. **Programa 1**: Hacer un programa en python que obtenga una etiqueta de un producto/medicamento de esta URL: [https://api.fda.gov/drug/label.json](https://api.fda.gov/drug/label.json). Se debe extraer su identificador (id), el propósito del producto y el nombre del fabricante, e imprimirlo en la pantalla
2. Tratar de encontrar el medicamento en google usando su ID (Hacerlo manualmente)
3. Subir el programa al repositorio openfda de vuestro github
4. **Programa 2**: Hacer un programa que baje 10 objetos de la misma URL y extraiga el ID de todos ellos. Guardarlo en la misma carpeta openfda1

## Práctica 2 

**Objetivo**: Aprender a hacer peticiones con búsqueda en la API REST de OpenFDA (Drug product labeling API)

1. Crear la carpeta **openfda-2** dentro del proyecto openfda
2. Lee la información disponible aquí:[https://open.fda.gov/api/](https://open.fda.gov/api/) sobre el funcionamiento de la API. Entiende cómo se hace para enviar peticiones de búsqueda en los campos
3. Usando [https://api.fda.gov/drug/label.json](https://api.fda.gov/drug/label.json), realiza una búsqueda (manual) para encontrar todos los productos relacionados con las Aspirinas. Comprueba [https://en.wikipedia.org/wiki/Aspirin](https://en.wikipedia.org/wiki/Aspirin) para entender más información sobre las aspirinas   (Consejo: Comprueba el principio activo)
4. Crea un programa en python, usando la consulta anterior, para imprimir los nombres de todos los fabricantes que producen aspirinas
5. Sube el programa a github

## Práctica 3

* **Objetivo**: Enviar una solicitud desde nuestro cliente web a nuestro servidor web para obtener 10 medicamentos (que a su vez se obtendrán de OpenFDA)

1. Crear el directorio openfda-3 dentro del proyecto openfda
2. Crear un servidor web que responda a todas las peticiones del cliente enviando 10 medicamentos obtenidos de la API OpenFDA drugs labelling, y se las envíe al cliente web
3. La respuesta debe ser un fichero HTML con el tag <ol> y los nombres de los 10 medicamentos
4. Una vez terminado, súbelo a github desde pycharm
5. Comprueba que todas las prácticas las has subido correctamente a github. Deben estar en repositorio github: **https://github.com/<username>/openfda**
