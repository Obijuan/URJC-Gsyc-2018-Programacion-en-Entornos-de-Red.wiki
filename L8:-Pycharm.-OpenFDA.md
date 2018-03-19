(Contenidos)

# Introducción

En esta práctica aprenderemos a usar el entorno de desarrollo [pycharm](https://www.jetbrains.com/pycharm/) (Community edition). Es un entorno **libre y multiplataforma**, que se integra muy bien con **github** e incorpora un **depurador** muy fácil de usar. Haremos prácticas con [OpenFDA](https://open.fda.gov/), una **base de datos abierta** con los medicamentos y productos gestionados por la Administración de alimentos y medicamentos de Estados Unidos ([FDA](https://es.wikipedia.org/wiki/Administraci%C3%B3n_de_Alimentos_y_Medicamentos))

# Pycharm



# Prácticas con OpenFDA

## Práctica 1 

**objetivo**: Tener un primer contacto con la API REST de OpenFDA. Aprender a bajar objetos de ella

1. Crear la carpeta **openfda1** dentro del proyecto openfda que hemos creado con pycharm
2. **Programa 1**: Hacer un programa en python que obtenga una etiqueta de un producto/medicamento de esta URL: [https://api.fda.gov/drug/label.json](https://api.fda.gov/drug/label.json). Se debe extraer su identificador (id), el propósito del producto y el nombre del fabricante, e imprimirlo en la pantalla
2. Tratar de encontrar el medicamento en google usando su ID (Hacerlo manualmente)
3. Subir el programa al repositorio openfda de vuestro github
4. **Programa 2**: Hacer un programa que baje 10 objetos de la misma URL y extraiga el ID de todos ellos. Guardarlo en la misma carpeta openfda1

## Práctica 2 

**Objetivo**: Aprender a hacer peticiones con búsqueda en la API REST de OpenFDA (Drug product labeling API)

1. Crear la carpeta **openfda2** dentro del proyecto openfda
2. Lee la información disponible aquí:[https://open.fda.gov/api/](https://open.fda.gov/api/) sobre el funcionamiento de la API. Entiende cómo se hace para enviar peticiones de búsqueda en los campos
3. Usando [https://api.fda.gov/drug/label.json](https://api.fda.gov/drug/label.json), realiza una búsqueda (manual) para encontrar todos los productos relacionados con las Aspirinas. Comprueba [https://en.wikipedia.org/wiki/Aspirin](https://en.wikipedia.org/wiki/Aspirin) para entender más información sobre las aspirinas   (Consejo: Comprueba el principio activo)
4. Crea un programa en python, usando la consulta anterior, para imprimir los nombres de todos los fabricantes que producen aspirinas
5. Sube el programa a github

