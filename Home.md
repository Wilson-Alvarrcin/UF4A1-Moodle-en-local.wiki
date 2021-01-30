## Introducción de la Instalación Moodle en local

En esta ocasión vamos a instalar una herramienta de gestión de aprendizaje, llamado Moodle.

Para empezar con el proceso de instalación debemos dirigirnos a la pagina de Moodle. Una vez dentro nos informaremos acerca de sus requisitos mínimos para poder operar.

### Requisitos del servidor Moodle en local: 

* Moodle 3.1 o más reciente (dependiendo de la versión que tu escoges)
* Versión del PHP: mínimo PHP 7.0.0 (la versión mínima ha aumentado a partir del moodle 3.3)
* Extensión de PHP (necesaria desde Moodle 3.4)

### Requisitos mínimos Base de datos:
* PostgresSQL 9.4 
* MySQL 5.6 
* MariaDB 5.5.31 
* Microsoft SQL Server 2008
* Oracle Database 11.2

# Instalación Moodle en local
Para poder comenzar con la instalación de moodle debemos descargarnos primero, en mi caso he descargo la versión 3.10.1 Desgargado ne formato zip.

![Pagina web Moodle](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/Version%20Plus%20es%20una%20puta%20mierda.PNG)

Una vez descargado el Moodle procederemos a descargar el Xampp que nos facilitara para cumplir con los requisitos que necesitamos para poder realizar la instalación en local (EXPLICADO EN LA WIKI DE [WORDPRESS EN LOCAL](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/wiki)

Una vez tenemos instalado el XAMPP y descargado el Moodle, procederemos a realizar los primeros pasos de instalación.

Nos dirigimoas dentro de la carpeta de Xampp (donde esta instalado) siendo mi ruta final C:\xampp\htdocs.

Una vez allí vamos a descomprimir el zip descargado de moodle 

![Descomprimir ](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/Descomprimir%20Dentro%20de%20hitdocs.PNG)

Una vez descomprimido lo voy a renombrar como moodle-local 

![moodle-local](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/renombrar%20.PNG)

Una vez hecho, nos dirigimos al panel de control del XAMPP e iniciamos los servicios de Apache y MySQL. Y nos dirigimos a PhpMyAdmin y creamos la base de datos.

En mi caso lo he llamado como moodle-local

![crear base de datos](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/Base%20de%20datos.PNG)

Una vez hecho esto podemos abrir una pestaña nueva en el navegador y insertar localhost./moodle-local (nombre de la carpeta descomprimida de moodle), una vez la pestaña cargue nos saldrá lo siguiente:

![términos y condiciones ](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/instalación.PNG)

Como se puede ver en la imagen anterior son los términos y condiciones para poder iniciar con la instalación.
Una vez Aceptado podemos seguir con la selección de controlador de la base de datos.

