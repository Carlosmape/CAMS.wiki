CAMS es un CMS ligero y flexible. Te permite usarlo en multitud de proyectos, es fácil de instalar y empezar a usar y también muy fácil de escalar, ofreciendo la posibilidad de aumentar sus funcionalidades tanto como quieras.

Debe tener en cuenta que su sistema ha de tener un servicio http como apache2 o lighttpd.  
#Descargas
Descarga la [última versión disponible](https://github.com/Carlosmape/CAMS/releases) de CAMS  
#Instalación
* ##Instalación mediante FTTP
Tiene que descomprimir cams localmente y acceder a la carpeta "CAMS". Una vez ahí tiene que seleccionar todos los ficheros y añadirlos a la raíz de su servidor

* ##Instalación mediante SSH o de forma local
Ubíquese en la raíz de su directorio web 
`cd /var/www/html`  
`git init`  
`git pull https://github.com/Carlosmape/CAMS.git 0.1-alpha`  
Ahora tiene que ejecutar `sudo ./configure.sh` para que configure el propietario de las carpetas de su sistema

#Configurando CAMS
Abra un navegador web y acceda al dominio de su página web y escriba en la barra de direcciones `/install/` 
("http://localhost/install/" o "midominio.com/install/"). Rellene los campos que se indican:   
   
##Set up your website
* Title: Escribe el título que deseas que se muestre en las pestañas de tu navegador.
* Domain: Escribe el dominio o la IP asociada al host que aloja tu página web ("http://localhost/" o "midominio.com")  
* Language: Idioma en el que estará escrita tu página (de momento el CMS sólo está escrito en inglés) (ES, EN, FR etc.)  
* Description: Descripción de tu página, cuenta en pocas palabras qué contenido va a abordar tu web
* Google Analytics ID: Si existe, permite integrar google analytics con la web y permite que la rastrees, si no tienes no no quieres usarlo, simplemente dejalo en blanco.  
* Facebook: Indica la url de tu página de Facebook asociada a tu web, para el sistema de comentarios y plugins sociales, o déjalo en blanco para no usarlos.
     
##Set up your database connection
* Host: Indica el dominio o IP de la máquina que aloja tu servicio de base de datos
* User: Indica el usuario **previamente creado** para acceder a tu base de datos
* Database name: Indica el nombre de la ase de datos (si no existe CAMS tendrá que crearla)
* Password: Escribe la contraseña para acceder a la base de datos con el usuario indicado.   

Si todo ha salido bien, CAMS creará las tablas que necesita y además creará un usuario para que puedas acceder a sistema y emezar a crear tu website. De otra forma, verás en la pantalla una serie de errores, que si nos comunicas solventaremos en la mayor brevedad posibe.