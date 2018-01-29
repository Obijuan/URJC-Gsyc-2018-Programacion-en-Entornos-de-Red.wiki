![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Portada/Portada.png)

# Introducción

Hasta ahora, hemos estado usando los **notebooks de Jupyter** para escribir nuestros programas **python**. En este curso, aunque puntualmente usemos los notebooks, utilizaremos otro entorno para escribir y ejecutar los programas: El editor [Atom](https://atom.io/) y la **consola del sistema**

En los **laboratorios de la ETSIT** utilizaremos el **sistema operativo GNU/Linux** para programar, sin embargo, el entorno Atom + Consola lo podéis usar en vuestros ordenadores con **Windows** o **Mac**

# Contenido

* [Arrancando Atom](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#arrancando-atom)
* [Creando un proyecto nuevo](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#creando-un-proyecto-nuevo)
* [Escribiendo el programa "hola mundo": Test.py](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#escribiendo-el-programa-hola-mundo-testpy)
* [Ejecutando el programa "Hola mundo"](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#ejecutando-el-programa-hola-mundo)
* [Flujo de Trabajo](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#flujo-de-trabajo)
* [Autor](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#autor)
* [Licencia](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#licencia)
* [Enlaces](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/Configurando-el-entorno-de-trabajo:-Atom#enlaces)

# Arrancando Atom

Cuando entramos en nuestra **cuenta del laboratorio** y tenemos todas las ventanas cerradas o minimizadas veremos un **escritorio** como este

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-01.png)

En la parte de la **izquierda** está la barra de acceso directo a **aplicaciones** que podemos arrancar. Entre ellas está el **editor Atom**, que es un icono verde con un dibujo de un átomo

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-02.png)

**Pinchamos** con el botón izquierdo del ratón para **arrancar** el editor

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-03.png)

Nos aparecerá una **ventana con fondo negro** y se abrirá el fichero que hayamos creado la última vez. Cerramos todas las pestañas para quedarnos como se muestra en la imagen. ¡Ya estamos listos para empezar!

# Creando un proyecto nuevo

Con el Atom arrancado, movemos el ratón a la **barra superior** para que aparezca el menú del Atom (que estaba oculto). No hay que picar con el ratón, simplemente moverlo hasta arriba

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-04.png)

Ahora pinchamos en la opción **File/New File**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-05.png)

Se nos abre una pestaña nueva con nuestro fichero en blanco, que por defecto se llama **untitled**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-06.png)

Antes de empezar a escribir el código en Python, **grabaremos** el fichero en blanco, con un nombre, por ejemplo **test.py**. De esta forma Atom sabrá que estamos trabajando con un fichero en Python y nos **activará todos los recursos** para ello (autocompletado, plantillas, resaltado de sintáxis, etc)

Nos vamos al menú **File/Save as**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-07.png)

Se nos abre una ventana donde escribiremos el **nombre del fichero**. Navegamos a la carpeta donde lo queremos situar (PER en este ejemplo) y escribimos el nombre. Por ejemplo **test.py**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-08.png)

Pinchamos en **Guardar**. Nos aparecerá el nombre test.py en la pestaña superior. Ya estamos listos para escribir código en python

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-09.png)

# Escribiendo el programa "Hola mundo": test.py

Escribimos un programa de prueba. Simplemente haremos que se **imprima un mensaje** en la consola

```python
print("ola k ase")

```
En el Atom tendrá esta pinta

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-10.png)

Observa lo que ocurre al escribir este programa tan simple. Por un lado tenemos **resaltado de sintáxis**: la palabra reservada **print** sale en morado, los **paréntesis** en blanco, y la **cadena** en verde. También, al abrir el **paréntesis**, automáticamente nos ha escrito el parántesis para cerrar, y al escribir las **comillas** para la cadena nos ha colocado el de cerrar comillas. Lo vemos en esta **animación**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-11.gif)

# Ejecutando el programa "Hola mundo"

Antes de ejecutar el programa, primero lo tenemos que **guardar**. Podemos saber que el programa no ha sido guardo porque habrá un **punto azul** al lado de su nombre en la pesta con el nombre (en nuestro caso al lado de test.py)

Lo guardamos bien pulsado las **teclas ctrl-s** o bien desde el menú **File/Save**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-12.png)

Una vez guardado, ya **no** aparece el **punto azul**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-13.png)

Para ejecutar el programa, lo haremos desde la **terminal de comandos** de Linux. Una manera fácil de dejarlo todo listo es **abrir** primero el **navegador de archivos**, que se encuentra en la **barra de aplicaciones** de la izquierda

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-14.png)

**Navegamos** hasta la carpeta donde hemos guardado el fichero **test.py**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-15.png)

Pinchamos con el **botón derecho** y buscamos la opción **Abrir en Terminal**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-16.png)

Se nos abre un **terminal** en el directorio donde tenemos nuestro fichero test.py:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-17.png)

Para ejecutar nuestro programa escribimos el siguiente **comando** en la terminal:

```
python test.py
```
y nos aparecerá el **mensaje** que hemos escrito en el **print**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-18.png)

En esta **animación** vemos el proceso:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-20.gif)

Sólo es necesario teclear el comando la **primera vez** que ejecutamos. Las siguientes veces pulsamos la **tecla de flecha arriba** y nos aparecerá el comando. Después apretamos la **tecla enter**

El **escritorio** nos ha quedado con esta pinta:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-19.png)

# Flujo de trabajo

La manera de trabajar habitual será:

1. **Poner en marcha el entorno**: abrir el Atom y la terminal en el directorio de trabajo
2. **Editar el programa**: Escribir el código de nuestro programa
3. **Grabar el programa**: Bien con ctrl-s o bien desde File/Save
4. **Ejecutar el programa**: Cambiar a la terminal y ejecutar el programa
5. **Repetir**: Volver al punto 2

En esta **animación** se muestra el proceso desde el punto 3: se ejecuta el programa, luego se modifica el programa añadiendo otra intstrucción print, se graba el fichero (con cntrl-s) se vuelve al terminal y se ejecuta de nuevo

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L2/Atom/Pant-21.gif)

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)


