# Introducción

La clase SocketEventReceptor representa a nuevos clientes sockets creados a partir del resultado de escuchar un puerto, cuando se escucha un puerto y reciven nuevas conexiones entrantes, se crea una instancia de esta clase para definir a la nueva conexión.

Usted debe crear una extensión de esta clase para representar las tareas que realizará cada cliente.

# Eventos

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
Si usted necesita utilizar las funcionalidades del socket al que hace referencia esta clase de eventos puede obtener una instancia de socket bridge con todas las funciones del socket utilizando la funcion getBridge:

`$this->getBridge();`

luego usted puede llamar a la función send por ejemplo o forzar la finalización del socket con close.

`$this->getBridge()->send('mensaje');`

Atención: en websockets también funciona este sistema, pero internamente se agrega una función intermediaria para enmascarar los mensajes resultantes, además la instancia obtenida es de tipo WebSocketBridge.