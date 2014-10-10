# Introducción
La clase SocketEventReceptor representa a nuevos clientes sockets creados a partir del resultado de escuchar un puerto, cuando se escucha un puerto y reciven nuevas conexiones entrantes, se crea una instancia de esta clase para definir a la nueva conexión.

Usted debe crear una extensión de esta clase para representar las tareas que realizará cada cliente.

## Eventos

**public function onError()**
Cuando en un cliente ocurre un error, esta función es llamada.

**public function onConnect()**
Cuando se crea un nuevo cliente se autollama onConnect (cuando se hace efectivo, es parecido en funcionamiento a un __construct)

**public function onDisconnect()**
Al desconectarse el cliente se autollama esta función.

**public function onReceiveMessage($message)**
Al recibir un mensaje de parte del cliente se autollama esta función.

Atención: es probable que la variable $message en servidores con windows devuelva un arreglo con un solo indice que contiene el mensaje, para solucionarlo usted puede utilizar el siguiente código al principio de la función:

`$message = is_array($message) ? $message[0] : $message;`

# Tratamiento
SockentEventReceptor es en realidad una extensión de la clase SocketMaster por lo que se pueden llamar a las funciones internas de dicha clase usando el operador parent::, no obstante es probable que la unica función que usted pueda llegar a necesitar es send() para enviar un mensaje a ese cliente en particular, para lo cual desde una funcion interna puede utilizar por ejemplo:

`parent::send('mimensaje');`

Atención: en websockets también funciona este sistema, pero internamente se agrega una función intermediaria para enmascarar los mensajes resultantes.