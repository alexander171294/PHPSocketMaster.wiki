### Introducción
HTTP Client es una clase extra para PHPSocketMaster, diseñada para realizar solicitudes a servidores http, por ejemplo para realizar una conexión y obtener el html de un sitio web x. La clase permite realizar unicamente peticiones Get y Post, además tiene la facultad de guardar las cookies que recibe, por lo que al realizar nuevas peticiones al sitio se reenvian las cookies, de modo que es posible por ejemplo ingresar y mantenerse conectado en facebook o cualquier otro sitio web, los ejemplos están hechos con foros SMF.

A partir de la versión 0.3 se incorporó al grupo de clases la interface y la clase HttpClient (iHttpClient respectivamente para la interface), el mismo require de la clase SocketMaster (por lo que previamente debe incluir iSocketMaster.php) si esta dependencia no es solventada, se arrojará un fatal error para advertir de la inexistencia de dicha clase.

Los ejemplos de implementación de dicha clase se encuentran en la carpeta HTTP dentro de ejemplos.

En próximas actualizaciones implementaremos funciones que permitan almacenar las cookies y cargar las cookies desde archivos, para preservar las cookies al finalizar y comensar distintas ejecuciones del código en distintos momentos.

### Creando el objeto y dependencias

en primera instancia se deben incluir SocketMaster y HttpClient

`require('iSocketMaster.php');`

`require('iHttpClient.php');`



