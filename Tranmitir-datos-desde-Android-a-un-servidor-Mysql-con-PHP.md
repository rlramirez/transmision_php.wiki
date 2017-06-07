Este es un proyecto en android donde se compone de la siguiente arquitectura:
* Android (Aplicacion mobil nativa)
* Base de datos mysql (Repositorio de almacenamiento de datos)
* Lenguaje de desarrollo PHP

## ANDROID
Se creo una aplicacion en android con dos clases, la principal y una httphandler
* La clase principal se conecta con el layout para recolectar los datos del formulario y asi transformarlos a cadena de caracteres y enviarle los parametros a la clase httphandler
* La clase httphandler hace la coneccion http con el metodo post para poder enviarle a la url asiganada los parametros del formulario.

## PHP & MYSQL
En el lado del servidor se tiene una coneccion a la base de datos mysql y con php se obtiene los valores enviados desde android por el metodo post, este hace un insert en la base de datos para poderlo registrar. 

Se creo tanbien un frontal donde se muestra todos los datos registrados.
http://birdec.com/projects/android/

Que les guste :) 