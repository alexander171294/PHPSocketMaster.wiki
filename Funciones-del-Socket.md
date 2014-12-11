Hasta ahora solo hablamos de los eventos y en algunos momentos sobre las funciones de conectar y escuchar, pero ¿Qué más hay?
Puede ver detalles sobre las funciones tanto como su declaración en el archivo de interface /src/iSocketMaster.php

## Funciones Mágicas

### __construct
`public function __construct($address, $port);`

el constructor es llamado automáticamente y requiere parametros de $address (ip o nombre del servidor) y el puerto tanto para conectarse como para ponerse a la escucha.

### __destruct
`public function __destruct();`

el destructor es llamado automáticamente al destruirse la instancia, éste a su vez genera el evento onDisconnect().

## Funciones de Conexion

### listen
`public function listen();`

realiza las preparaciones necesarias para poner al socket a la escucha. No genera ningún evento.

### accept
`accept(SocketEventReceptor $Callback);`

Espera hasta que exista una conección entrante, y luego la acepta utilizando $callback para llamar a los eventos del nuevo socket, cuando el nuevo socket le ocurra un evento, éste llamará a las funciones de eventos de $callback. (vease también refreshListen). Depende su ejecución de la llamada previa a Listen para que esté preparado para escuchar y aceptar conexiones. Genera el evento onConnect del nuevo socket y el evento onNewConnection del listen. 

### connect
`public function connect();`

Trata de realizar una conexión a un host y puerto establecido en el constructor del scoket.
Si la conexión es exitosa genera el evento onConnect de la actual instancia.

## Funciones de interacción con la conexión

### refresh
`public function refresh()`

Revisa la existencia de nuevos mensajes entrantes, si es que existen los recive llamando a una función interna diseñada para dicha tarea, además genera el evento onReceiveMessage enviando como parámetro el mensaje recibido (Recuerde que las funciones de refrescado no esperan hasta que ocurra el cambio, lo revisan en el momento y si existe el cambio generan el evento, de lo contrario no, por lo que generalmente son implementadas en bucles que llaman regularmente a dichas funciones para verificar cambios).
13/ago/14: se implementó el retorno de un valor boolean para especificar si se detectaron cambios o no en el socket.

### refreshListen
`public function refreshListen(SocketEventReceptor $Callback)`

Dado el inconveniente de accept el cual espera a la existencia de conexiones entrantes frenando el programa hasta que esto ocurra (y puede ser nunca), se desarrolló esta función que verifica la existencia de conexiones entrantes para que cuando se llame a accept se conozca la existencia de una conexion entrante, de este modo el código no se paraliza, ya que es una comprobación para el instante actual y no se frena el código si no hay conexiones entrantes, por lo que se pueden realizar otras tareas como revisar los mensajes en los sockets actualmente abiertos, enviar mensajes y luego volver a revisar si hay nuevas conexiones entrantes.

### loop_refreshListen

`public function loop_refreshListen(SocketEventReceptor $Callback, &$clients, $type);`

Ésta función es la que crea un bucle interno para ejecutar refreshListen, permite que usted no tenga que desarrollar el bucle, y se gestiona por si solo, al ser de forma interna tiene soporte oficial y puede evitarle bastantes dolores de cabeza, problemas y bugs que puedan surgir de sus errores, puesto que si bien podemos tener problemas, nosotros los vamos ajustando con el tiempo y las quejas.
Pero no todo es color de rosas, la desventaja es la limitación que trae el no poder agregar más tareas al bucle. Si usted necesita realizar algo que no puede funcionar con este bucle, le recomendamos que cree su propio bucle, de lo contrario que utilice esta función.

### loop_refresh

`public function loop_refresh();`

Función equivalente a loop_refreshListen pero para refrezcar clientes sockets. Con mismas ventajas, desventajas y sugerencias.

### send
`public function send($message)`

Si existe una conexión abierta, send puede enviar mensajes por el socket, en caso de ocurrir algún problema se generará el evento onError.

***

Todas estas funciones no solo son de la instancia de SocketMaster sino que también son válidas en SocketBridge (por lo que existen en los sockets creados a partir de la función accept)