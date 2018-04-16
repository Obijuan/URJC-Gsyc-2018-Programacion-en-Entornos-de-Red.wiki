# Proyecto Final: Gestión de fármacos y empresas

**Información** sobre la práctica final a realizar

## Contenido

* [Descripción](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L9:-Proyecto-final#descripci%C3%B3n)
* [Estructura del proyecto](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L9:-Proyecto-final#estructura-del-proyecto)
* [API del servidor web a implementar](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/wiki/L9:-Proyecto-final#api-del-servidor-web-a-implementar)
* [Test automáticos](#test-autom%C3%A1ticos)
* [Información adicional](#informaci%C3%B3n-adicional)

## Descripción

La **práctica final** de la asignatura **Programación en Entornos de Red** consistirá en el desarrollo de una aplicación para buscar y listar **medicamentos** y **empresas** en la base de datos "**Drug product labelling**" accesible desde esta **API de OpenFDA**:  

https://api.fda.gov/drug/label.json

## Estructura del proyecto

El proyecto se entregará dentro del repositorio **openfda** en la cuenta de **Github** que cada estudiante ya se ha creado

```
https://github.com/<github-login>/openfda
```

Dentro de este repositorio deberá existir la carpeta **openfda-project** y el fichero **server.py**, que será con el que se arranque el servidor web.  Se pueden añadir todas los ficheros adicionales que se consideren oportunos. Pero es **indispensable** que al menos exista server.py

El servidor se arrancará con el comando **python3 server.py**, y debe quedar a la escucha en el **puerto 8000**

**NOTA**: Es muy importante seguir **al pie de la letra** estas instrucciones, ya que la corrección de las prácticas se hará automáticamente con un script

## API del servidor web a implementar

El **servidor web** debe ofrecer la siguiente **API**:

| Punto de entrada | Descripción |
|------------------|-------------|
| **searchDrug?active_ingredient=<name\>** | Busca todos los fármacos que tienen como **ingrediente activo** el compuesto indicado en <name\>u |
| **searchCompany?company=<company_name>** | Busca todas las empresas cuyo nombre (<company_name\>) está incluido en el campo **openfda.manufacter_name** |
| **ListDrugs** | Devuelve un **listado de fármacos** devueltos por OpenFDA |
| **ListCompanies** | Obtiene un **listado** con los nombres de las **empresas** que están en el campo **openfda.manufacturer_name** en los fármacos devueltos por OpenFDA. Si este campo no existiese,  debérá aparecer la cadena "Desconocida" |
|  **/**     |  **Entrada índice**. El servidor devolverá una página HTML con formularios para acceder directamente a cada uno de los puntos de entrada anteriores, puediendo especificarse los diferentes parámetros de cada uno |

La respuesta al invocar a los **puntos de entrada** que consultan la base de datos debe ser un ser un **listado en HTML** (etiquetas **<ul\>** y **<\/ul\>**) con los resultados de dicha consulta

## Test automáticos

Los **test** que usaremos para **corregir las prácticas** estarán disponibles también para los estudiantes. De estae forma, al hacer el proyecto final, podréis comprobar si está todo bien, o hay algún problema. Estos test se proporcionarán más adelante

## Información adicional

Para no tener que estar cambiando el puerto donde escucha el servidor cada vez que cerramos, hay que añadir la siguiente línea:

```python
socketserver.TCPServer.allow_reuse_address = True

```
