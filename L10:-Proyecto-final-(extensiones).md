# Contenido

* [Introducción](#introducci%C3%B3n)
* [Extensión I: Límites en los listados y advertencias de los medicamentos](#extensi%C3%B3n-i-l%C3%ADmites-en-los-listados-y-advertencias-de-los-medicamentos)
* [Extensión II: Implementar el error 404: recurso no encontrado](#extensi%C3%B3n-ii-implementar-error-404-recurso-no-encontrado)
* [Extensión III: Refactorizar usando clases](#extensi%C3%B3n-iii-refactorizar-usando-clases)
* [Extensión IV: Redirección y autenticación](#extensi%C3%B3n-iv-redirecci%C3%B3n-y-autenticaci%C3%B3n
)
* [Proyecto final extra: Buscador de canciones de artístas](#proyecto-final-extra-buscador-de-canciones-de-artistas)
* [Test de comprobación automática](#tests-de-comprobaci%C3%B3n-autom%C3%A1tica)

# Introducción

El **proyecto básico** es muy **limitado** todavía. Propondremos una serie de **extensiones** para mejorarlo, así como un **programa de test** para probar el proyecto básico y sus extensiones. Para aprobar la asignatura, **es obligatorio hacer el proyecto básico**, con la que se alcanzaría una nota de **5.0** (en esta parte) si funciona correctamente.  Las extensiones son opcionales, y permiten optar a más puntuación en esta parte práctica. Por último, hay un **proyecto final extra**, también optativo, para los que quieran optar a la **máxima nota**

Estas práctias **NO son guiadas**. Es un proyecto real. El estudiante deberá buscar información, depurar el código, solucionar los problemas, etc. Para saber si tu práctica está funcionando correctamente, deberás usar el programa de test proporcionado. El aprender a usarlo, y el entender su funcionamiento es parte de la práctica

# Extensión I: Límites en los listados y advertencias de los medicamentos 

## Listados multi-medicamentos

Por defecto, cuando se hacen consultas a Openfda se devuelve sólo un medicamente de respuesta. Añadiendo el parámetro **limit**, podemos solicitar que nos envíe los que le indiquemos

Para cada una de las 4 operaciones que podemos realizar desde el **formulario** de nuestro servidor (server.py), añadiremos el parámetro **limit**

Con este parámetro, podemos por ejemplo listar 10 medicamentos, o 20 empresas fabricantes, o buscar los 30 elementos que tengan un determinado principio activo

## Obtener las advertencias

Crear un **nuevo recurso** en el servidor, llamado **listWarnings**, que nos permita obtener un listado de las advertencias de los fármacos. Tendréis que localizar qué campo es el que contiene esta información.

Este nuevo listado estará disponible en el formulario del servidor, y también tendrá su propio parámetro limit

# Extensión II: Implementar error 404: recurso no encontrado

En esta extensión se implementará un **control de errores básico**. Si el recurso solicitado no se encuentra en el servidor (la página), debe enviar un mensaje de error, con el **código 404** y la descripción de la causa del problema.

Ejemplo típico: hemos introducido un error en el nombre del recurso:  localhost:8000/listWarneings  
Nos deberá aparecer una página de error indicando que el recurso no existe

# Extensión III: Refactorizar usando clases

El objetivo de esta extensión es **refactorizar** el código usando **clases**, para mejorar la reutilización y el mantenimiento. Se deben crear estas **tres nuevas clases**:

1. **OpenFDAClient**: Incluye la lógica para comunicarse con la API de OpenFDA
2. **OpenFDAParser**: Lógica para obtener los datos de los medicamentos
3. **OpenFDAHTML**: Generación del HTML para la visualización de la información

# Extensión IV: Redirección y autenticación

En esta extensión se añadirán 2 nuevas URLs a nuestro servidor:

* **http://localhost:8000/secret** : Es una URL de acceso restringido. Al intentar acceder a ella nos devolverá el código 401 (Unauthorized) y la informción pertinente con la cabecera WWW-Authenticate. Tendréis que leer información sobre el protocolo HTTP para saber qué valores poner. Una vez que se conoce la información, la implementación se hace con pocas líneas de código

* **http://localhost:8000/redirect** : El servidor web deberá devolver el código 302 (redirect) y redirigir al cliente hacia la página principal (/) usando la cabecera adecuada. Igual que el anterior, deberéis buscar información sobre HTTP, y encontrar los valores de las cabeceras

# Proyecto final extra: Buscador de canciones de artistas

Este es el proyecto al que se puede optar para conseguir la máxima nota. 

Se desarrollará una aplicación para buscar las **canciones** de los artistas usando la **API Genius**:

**https://docs.genius.com/**

Esta API requiere de **autentificación** para poder usarse, por lo que es neccesario abrirse una cuenta en https://genius.com y obtener un **token** de autenticación de https://genius.com/api-clients. Este token se debe incluir en **todas las solicitudes** a la API de Genius

## Directorios y carpetas

Se debe crear un repositorio en Github llamado **genius** y crear un proyecto nuevo en pycharm

**https://github.com/<github-login>/genius**

En este respositorio se creará un directorio con el nombre **artist-songs** y dentro de él el fichero server.py con la implementación de nuestro servidor

El servidor se ejecuta con:

**python3 server.py <api-token>**

y arranca un servidor web en el puerto 8000. Usará el token proporcionado para todas las llamadas a la API. Usar **sys.argv** para leer el argumento

## API del servidor web

Este servidor deverá ofrecer la siguiente API:

* **searchSongs?artist=<name>**

La respuesta debe ser un **listado en HTML** (<ul></ul>) con las canciones. Se debe incluir al menos el **título de la canción**. Será muy valorado si además se muestra la imagen de la canción, disponible también a través de la API

# Tests de comprobación automática

Para pasar las pruebas al proyecto final y las extensiones, bajar el siguiente fichero:

[test_openfda.py](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L10/test_openfda.py)

Se debe colocar en el mismo directorio donde tenemos el fichero server.py. Al ejecutarlo, lanzará nuestro servidor y realizará una serie de test





