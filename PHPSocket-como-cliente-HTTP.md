### Introducción
HTTP Client es una clase extra para PHPSocketMaster, diseñada para realizar solicitudes a servidores http, por ejemplo para realizar una conexión y obtener el html de un sitio web x. La clase permite realizar unicamente peticiones Get y Post, además tiene la facultad de guardar las cookies que recibe, por lo que al realizar nuevas peticiones al sitio se reenvian las cookies, de modo que es posible por ejemplo ingresar y mantenerse conectado en facebook o cualquier otro sitio web, los ejemplos están hechos con foros SMF.

A partir de la versión 0.3 se incorporó al grupo de clases la interface y la clase HttpClient (iHttpClient respectivamente para la interface), el mismo require de la clase SocketMaster (por lo que previamente debe incluir iSocketMaster.php) si esta dependencia no es solventada, se arrojará un fatal error para advertir de la inexistencia de dicha clase.

Los ejemplos de implementación de dicha clase se encuentran en la carpeta HTTP dentro de ejemplos.

En próximas actualizaciones implementaremos funciones que permitan almacenar las cookies y cargar las cookies desde archivos, para preservar las cookies al finalizar y comensar distintas ejecuciones del código en distintos momentos.

### Creando el objeto y dependencias

en primera instancia se deben incluir SocketMaster y HttpClient

`require('iSocketMaster.php');`

`require('iHttpClient.php');`

La construcción del objeto httpClient es un poco complicada, en primera instancia es obvio que se requiere la aclaración del namespace PHPSocketMaster (que puede ser establecido mediante el constructor del lenguaje "namespace" o puesto con antelación al nombre de la función PHPSocketMaster\nombre_funcion_o_clase)

Luego se reemplazó el constructor de objetos de php (new) por la función estática Factory creada con el propósito de construir objetos de tipo httpclient, quedando el código de la siguiente forma:

`$http = httpClient::Factory('website', true);`

La función constructora como verá, requiere de dos parametros, el sitio web y un boolean que representa si se decean o no guardar cookies y otros datos de las cabeceras. (si pones false no se guardarán las cookies)

De ésta forma creamos un objeto cliente http para ese sitio. (luego podremos entonces realizar peticiones, tanto gets como posts).

### Peticiones GET

`$http->get(resource, array);`

**resource** debe ser un string que establezca el recurso que se solicita del website establecido al construir el objeto, puede ser por ejemplo 'index.php', '/carpeta/ejemplo.php' o cualquier tipo de recurso válido.

**array** debe ser un arreglo asociativo donde la clave es el nombre de la variable y el valor es el valor de la variable, este parámetro es utilizado para enviar las variables al recurso solicitado, en otras palabras un ejemplo:

> http://ejemplo.com/carpeta/index.php?action=foro&v=33

`$http->get('carpeta/index.php', array('action' => 'foro', 'v' => 33));`

El objeto http realizará la petición al servidor para ese recurso con esas variables, luego almacenará la respuesta en su propiedad "response" la cual es accesible de la siguiente manera:

`$respuesta = $http->response;`

El valor de dicha propiedad resulta ser un arreglo asociativo que contiene las cabeceras de respuestas, el cuerpo de respuesta, y otros valores que corresponden a si se decean hacer redirecciones.

Puedes utilizar var_dump para revisar el valor de dicha propiedad:

`var_dump($http->response);`