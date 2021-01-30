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

Una vez aceptado podemos seguir con la selección de controlador de la base de datos. Mis  compañeros de clases me han aconsejado seleccionar el tipo MariaDB debido que los restantes dan ciertos fallos  o errores a la hora de instalar el Moodle.

![tipo de controlador de base](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/tipo%20de%20controlador%20base%20de%20datos.PNG)

Seguimos con los ajustes la  base de datos. lo único que he modificado es el nombre de la base de datos por el nombre de la base de datos creado anteriormente.

![ajustes base de datos](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/Ajuste%20de%20la%20base%20de%20dats.PNG)

Si hemos realizado la configuración correctamente la pagina nos va a redirigir a la siguiente pestaña. Que es las comprobaciones del servidor

En este apartado nos va a comunicar si hay algo que esta fallando o algo que se debe de reparar urgentemente

![](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/diagnostico%20moodle.PNG)

En mi caso el nombre del error en rojo es php_extension. 

Para poder resolver este error nos dirigimos al panel de control XAMPP. en el apartado de configuración de Apache, en el apartado de PHP 

![PHP](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/php%20resolver%20problema.PNG)

Una vez dentro se nos va a abrir un bloc de notas. Una vez dentro he relaizado los siguientes cambios

He agregado la linea que esta seleccionada.

![](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/solución%20php%20extensión%202%20.PNG)

Y por ultimo he eliminado los punto y coma  del principio de esas dos lineas seleccionadas

![arreglar](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/solución%20php%20extensión%20.PNG)

Una vez hecho esto, restablecemos los servicios del XAMPP (cerramos e iniciamos de nuevo el programa)

Ya resulto el problema volveremos a la pagina de diagnostico y vemos que el error ya se ha  resuelto 

![error  inexistente](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/diagnostico%20moodle%20sin%20error%20grave.PNG)

Una vez resuelto el error podemos seguir con la instalación, así que le damos a continuar

![continuar](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/continuar%20para%20la%20gloria.PNG)

Una vez dado a continuar se iniciara el proceso de instalación 

![](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/instalando.PNG)

Ya cuando termine este proceso vamos a seguir con la creación de la cuenta del moodle para poder administrar el moodle

![creación de la cuenta ](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/wiki/Home/_edit)

Una vez hecho la creación del usuario nos llevara a los ajustes de la pagina principal. En este lo nombrare como Moodle SMX MP8 (como indica la practica)

Por ultimo como no he rellando el resto, el propio moodle me dice que rellene los valores obligatorios

![rellenar valores obligatorios](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/Instalación%20completa%202.0.PNG)

Y una vez hecho lo anterior nos llevar al home de moodle. Lo que quiere decir que el Moodle esta instalado correctamente y listo para poder ser usado

![home moodle](https://github.com/Wilson-Alvarrcin/UF4A1-Moodle-en-local/blob/main/Home%20moodle.PNG)