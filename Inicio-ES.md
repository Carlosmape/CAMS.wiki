CAMS es un CMS (sistema gestor de contenido) ligero y flexible. Te permite usarlo en multitud de proyectos, es fácil de instalar y empezar a usar y también muy fácil de escalar, ofreciendo la posibilidad de aumentar sus funcionalidades tanto como quieras. ¡Descarga CAMS y empieza!

Debe tener en cuenta que el sistema está en desarrollo por una sola persona y hay falta de documentación.  
#Descargas
Descarga la [última versión disponible](https://github.com/Carlosmape/CAMS/) de CAMS  
#Instalación
* ##Instalación mediante FTTP
Tiene que descomprimir cams localmente y acceder a la carpeta "CAMS". Una vez ahí tiene que seleccionar todos los ficheros y añadirlos a la raíz de su servidor con un servicio como [FileZilla](https://filezilla-project.org/)

* ##Instalación mediante SSH o de forma local  
`git clone https://github.com/Carlosmape/CAMS.git master`  
`cd CAMS/`  
`sudo ./configure.sh`  Ésto configurará su sistema para que pueda usar CAMS.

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

Si todo ha salido bien, CAMS creará las tablas que necesita y además creará un usuario para que puedas acceder a sistema y emezar a crear tu website. De otra forma, verás en la pantalla una serie de errores, que si reportas solventaré en la mayor brevedad posibe. Para comprobar que todo ha salido bien, puedes acceder al dominio que has especificado como opción en los pasos anteriores y debes ver el inicio de tu blog.

#[Primeros pasos con CAMS](https://github.com/Carlosmape/CAMS/wiki/Primeros-pasos-con-CAMS-ES)