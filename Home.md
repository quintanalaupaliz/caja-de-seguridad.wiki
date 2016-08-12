                                           PROYECTO DE SISTEMA DE  SEGURIDAD DE CAJA FUERTE



1. Generalidades del proyecto


    NOMBRES:                                         GMAIL
   * QUINTANA LAUPA LIZ                              lizquintanalaupa@gmail.com
   * UTANI ANCA LIZ MELIZA                           utani2000@gmail.com


2. Manual de Desarrollador

   primero:

  
   Descargar arduino 1.6.1  en  http://arduino.es.downloadastro.com/descarga/  una vez descargado instalar el arduino 
   luego lo hacemos siguiente siguiente hasta el ultimo para todo tipo de plataforma windons en diferentes versiones y nos                  parece la siguiente pantalla.

   ![](http://fotos.subefotos.com/432f00594cb953d9740b331f44cf1001o.jpg)

una vez instalado podemos programar en el arduino según lo que necesitamos obtener nuestra necesidad en nuestro caso haremos un proyecto de caja fuerte que sirve para prevenir robos.

![](http://fotos.subefotos.com/48908406e97fcae921c8083a314b02ceo.jpg)


   UBIDOTS es una nube donde que podemos administrar desde ella nuestro proyecto que esta programado en arduino uno
   Aquí entramos a  URL de UBIDOTS y nos muestra esta pantalla para registrarnos:

   ![](http://fotos.subefotos.com/84e4d73c3137909f4efc57ee0637ec8co.png)

   Después se entra al botón sign up para poder registrarnos y luego el botón SIGN UP:

  ![](http://fotos.subefotos.com/45bf8d176a7a5b8bef8fa990a7ffa42co.png)
 
  De ahí se entra en login para poder ingresar el nombre del usuario y la contraseña y luego se pone SIGN UP:

![](http://fotos.subefotos.com/ffaa2f0c28e9c318633ff889be3798d0o.png)
 
 Y LUGO TE MUESTRA ESTA PANTALLA:

 ![](http://fotos.subefotos.com/cd2a46e5a63d5cd07bba9744b550bf61o.png)


 Ahora poder implementar este botón de abierto y cerrado  al y luego haces clik en butum   y lugo se registra el nombre y   te muestra el botón de abrir y cerrar.
 Luego se hace la conexión con el ARDUINO UNO y ETHERNET con una librería que se descargó de internet y el paso a seguir  es la conexión de arduino son Ethernet es:

 ![](http://fotos.subefotos.com/631352b8dd3b0e3b29ddbb6e2347cabco.png)
 
 Luego se va al stetch en los cuales hay una opción de:

 ![](http://fotos.subefotos.com/6d0d1bdff15f7acb59809aac99e99bdbo.png)
 
Y luego importas la librería y aparecen automáticamente y listo ya esta conectado arduino con UBIDOTS desde allí podemos manipular nuestra puerta como vemos en la siguiente pantalla:


 ![](http://fotos.subefotos.com/cd2a46e5a63d5cd07bba9744b550bf61o.png)

Ahí vemos cerrar y abrir nuestra puerta desde la nube

3. Manual de Administrador

Clonarlo el código arduino de github https://github.com/quintanalaupaliz/caja-de-seguridad.git luego abrir la carpeta "bienecho" con arduino luego conectar con UBIDOTS y listo:

 ![](http://fotos.subefotos.com/6d0d1bdff15f7acb59809aac99e99bdbo.png)

y luego te aparece esta pantalla:

![](http://fotos.subefotos.com/cd2a46e5a63d5cd07bba9744b550bf61o.png)
ya esta listo.

4.  Manual de Usuario

primeramente solo es entrar al https://ubidots.com/:

![](http://fotos.subefotos.com/ffaa2f0c28e9c318633ff889be3798d0o.png)

luego logearnos usurname y password y listo desde ahi ya pueds abrir cerrar tu puerta:

![](http://fotos.subefotos.com/cd2a46e5a63d5cd07bba9744b550bf61o.png)

todo es eso.

ojo el usuario debe tener el código arduino para que funcione.





