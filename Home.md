# Practica UF3A4-wordpress

## INSTALACIÓN XAMPP

Para empezar iremos al siguiente enlace para descargar Xampp https://www.apachefriends.org/download.html

![Sitio de descarga Xampp](https://github.com/guillemtala/UF3A4-wordpress/blob/main/1.PNG)

Una vez escogida la versión nos empezara la descarga del ejecutable de Xampp en la parte baja de la pantalla.

![Descarga en Chrome](https://github.com/guillemtala/UF3A4-wordpress/blob/main/2.PNG)

Nos saldrá este mensaje y le daremos a OK
 

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/3.PNG)

Una vez iniciado el ejecutable le damos a Next

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/4.PNG)

Seleccionamos la carpeta donde se va a descargar el Xampp y le damos a Next.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/5.PNG)

Escogemos el idioma y le damos a Next.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/6.PNG)

Le damos a Next

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/7.PNG)

Le damos a Next para que empiece la instalación.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/8.PNG)

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/9.PNG)

Una vez instalado nos saltara el Firewall de Windows y le damos a permitir acceso. 

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/10.PNG)

Le damos a Finish

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/11.PNG)

Y ya tendriamos el Xampp instalado

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/12.PNG)

## INSTALACIÓN DE WORDPRESS
Aqui el manual de como descargar wordpress en local.
Este manual esta sacado de la pagina oficial de Wordpress 
https://wordpress.org/support/article/how-to-install-wordpress/

Y los primero pasos que hay que hacer en Wordpress sacados de https://wordpress.org/support/article/first-steps-with-wordpress/

Para empezar vamos a la pagina oficial de Wordpress https://es.wordpress.org/download/ y le damos al botón azul para empezar la descarga.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/13.PNG)

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/14.PNG)

Extraemos la carpeta de Wordpress

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/17.PNG)

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/15.PNG)

Una vez extraída iniciaremos los dos servicios de Xampp. El Apache y el Mysql.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/16.PNG)

Ponemos localhost en el buscador y una vez nos salga la pagina de Xampp le daremos a phpMyAdmin. Nos saldrá esta pagina así que vamos a crear la Base de Datos. Para crearla le daremos en el menú de arriba, Base de Datos

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/18.PNG)

En crear base de datos pondremos un nombre y le daremos a Crear

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/20.PNG)

Daremos todos los privilegios al Usuario

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/22.PNG)

Para empezar la instalación de Wordpress pondremos en el buscador del navegador localhost/wordpress/
Nos saldrá esta pagina y escogeremos el idioma para seguir. 

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/23.PNG)

Nos saldrá esta pagina y pondremos los siguientes datos.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/24.PNG)

Le daremos a ejecutar instalación.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/25.PNG)

Ponemos los siguientes datos.

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/26.PNG)

Le daremos a Acceder

![](https://github.com/guillemtala/UF3A4-wordpress/blob/main/27.PNG)

## Requerimentos básicos para intalar un gestor de contenidos.

* Una opción sería crearlo en local sobre un servidor XAMPP o LAMPP y posteriormente subirlo a un hosting .

* Otra opción que ha tenido mucho éxito es hacer uso de algunas empresas de hosting que ya proveen  una lista de CMS a instalar (Wordpress, Joomla) facilitándote el proceso. Ejemplo de estas empresas de hosting sería hostinger ,   1&1 o cdmon. Por ejemplo, una de las ventajas de estas empresas es que ofrece en un solo clic, desde tu panel de control la posibilidad de  instalar tus aplicaciones preferidas, para configurar y publicar tu web de forma fácil y rápida.  Incluso te permiten mediante una demo online probar dichas CMS

## Versiones de Xampp(PHP, MySQL, Apache), Wordpress y sistema operativo donde se descarga.
* Versión de Xampp: 7.2.34 / PHP 7.2.34. Se puede descargar en Sistemas Operativos como Windows, Liunx o MacOS
* Versión de PHP: 7.4.13
* Versión Apache: Apache/2.4.46 (Win64)
* Versión mysqlnd: 7.4.13
* Versión de Wordpress: 5.6. Se puede descargar en Windows, Linux o MacOS
# GLOSSARIO
## Back end
Es la parte de la app que el usuario final no puede ver. Su función es acceder a la información que se solicita, a través de la app, para luego combinarla y devolverla al usuario final.

Para entrar a la parte Back end de Wordpress pondremos la siguiente ruta en el buscador (http://localhost/wordpress/wp-admin/). Al poner la ruta nos ira al Back end pero antes tendremos que poner el nombre de usuario y la contraseña para poder acceder.
## Front end
Es la parte de una aplicación que interactúa con los usuarios, es conocida como el lado del cliente.

Para entrar a la parte del Front end de Wordpress pondremos la siguiente ruta (http://localhost/wordpress/)
## Database
Es un programa de ordenador cuyo propósito es insertar y consultar información de una base de datos.

Para entrar al Database de Wordpress hay que poner en el navegador la siguiente ruta (http://localhost/phpmyadmin/server_databases.php)
## HTDOCS
Es en esta carpeta donde guardaremos todos los archivos y sitios que hagamos utilizando PHP. La ruta es "/xampp/htdocs"
## PHP
PHP es un lenguaje de programación y scripting de código abierto para servidores que es usado primeramente para desarrollo web. La mayor parte del software de Wordpress esta escrito en PHP
## phpMyAdmin
Es la parte de administración y manejo de las bases de datos de las cuales están las de Wordpress. Para entrar la ruta es (http://localhost/phpmyadmin/)
## Role
Los roles de WordPress son las capacidades o permisos que tiene cada perfil de usuario en este CMS. De esta manera, podrás crear diferentes perfiles de usuario en tu web de manera que no todos tengan las mismas capacidades.
## Web server 
Un servidor web o servidor HTTP es un programa informático que procesa una aplicación del lado del servidor, realizando conexiones bidireccionales o unidireccionales y síncronas o asíncronas con el cliente y generando o cediendo una respuesta en cualquier lenguaje o aplicación del lado del cliente.
## Widget, Wordpress Widget
Los widgets te permiten añadir bloques de texto, imágenes, enlaces, menús y demás contenido en la web de una manera rápida y fácil de editar. Los widgets se gestionan desde el menú de WordPress Apariencia > Widgets.

