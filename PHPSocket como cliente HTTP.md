`**Atención** ésta documentación se encuentra obsoleta para la versión actualmente en la rama de develop, esta clase fué completamente reescrita.`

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

### Peticiones POST

En relación a las peticiones get es relativamente parecido su funcionamiento, una petición post se puede realizar de la siguiente manera:

`$http->post(resource, array);`

Donde resource es similar a la petición get, con la excepción que aquí se puede agregar variables enviadas por "get" para que por ejemplo php las agarre en el arreglo $_GET.

Array resulta ser identico a la petición get, representa las variables que se enviarán en la petición, y sus valores respectivos. Es un arreglo asociativo con la misma estructura.

Ejemplo: enviar variables usuario y pass con valores alex y 1234 al siguiente recurso de la web ejemplo.com:

> http://ejemplo.com/index.php?action=login

El código que efectuaría la petición anterior sería el siguiente:

`$http->post('index.php?action=login',array('usuario' => 'alex', 'pass' => '1234'));`

La respuesta de esta petición será de igual forma y de igual estructura guardada en un arreglo dentro de la propiedad response del objeto en $http y puede ser manipulado de igual forma que con las peticiones get.

### Manipulación de cookies

En ésta versión, a la primer solicitud ya sea get o post, las cookies serán nulas, si en el constructor se establece saveHeaders con valor true (el segundo parametro es true), se guardarán las cookies que se reciban, a partir de ese momento, siempre que la propiedad saveHeaders sea de valor verdadero, todas las cookies que sean entregadas en los resultados de las peticiones serán almacenadas, y salvo que se establezca un nuevo valor para una cookie existente, la misma mantendrá su valor a lo largo de la ejecución de la clase.

En cualquier momento se puede establecer que no se guarden las nuevas cookies y valores cambiando la propiedad saveHeaders por el valor false:

`$http->saveHeaders = false;`

Tenga en cuenta que ésto NO borra las cookies, solo evita que se guarden nuevas cookies y nuevos valores a partir de ese momento.

La versión actual no tiene soporte para borrar cookies, guardar cookies, y cargar cookies, no obstante se pretende que se puedan guardar las cookies en cualquier momento, y también cargarlas para que por ejemplo la primer petición no tenga las cookies vacías, sino que pueda tener cookies de una ejecución anterior.