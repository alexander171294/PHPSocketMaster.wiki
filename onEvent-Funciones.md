[English version](https://github.com/alexander171294/PHPSocketMaster/wiki/onEvent-functions)

# Eventos

### onConnect

`public function onConnect()`

La función onConnect de base es una función abstracta que debe ser sobreescrita a la hora de extender la clase socket, dicha función es ejecutada cuando se realiza una conexión exitosa del socket actual.

### onDisconnect

`public function onDisconnect()`

La función onDisconnect de base es una función abstracta que debe ser sobreescrita a la hora de extender la clase socket, dicha función es ejecutada cuando se llama al destructor de la clase original, en otras palabras cuando se destruye el socket, y también es llamada en caso de llegar un mensaje nulo durante la lectura de mensajes entrantes que dará posiblemente con la desconección del socket, por otra parte también es llamado tanto en Refresh como RefreshListen() al ocurrir un error inesperado (probablemente porque el socket que se está refrezcando no se encuentra conectado).

### onReceiveMessage

`public function onReceiveMessage($message)`

La función onReceiveMessage de base es una función abstracta que debe ser sobreescrita a la hora de extender la clase socket, dicha función es ejecutada cuando se recive un nuevo mensaje en el Refresh del socket actual.

### onError

`public function onError($errorMessage)`

La función onError es de base también una función abstracta que debe ser sobreescrita a la hora de extender la clase socket, dicha función es ejecutada al ocurrir cualquier tipo de error, también es posible que sea llamada con un error que resulte en la previa ejecución de algún otro evento como por ejemplo onDisconnect.

### onNewConnection

`public function onNewConnection(SocketBridge $socket)`

Esta función es ejecutada en un contexto de Escucha, cuando se utiliza PHPSocketMaster para escuchar conexiones entrantes, una vez que se acepta una conexión nueva entrante, esta función es ejecutada. Si se quiere usar la clase SocketMaster, de igual manera al extender dicha clase es necesario que se sobreescriba el metodo aunque no se le de una implementación más que nula, pero por la estructura actual de SocketMaster debe ser sobreescrita.

### onSendComplete

`public function onSendComplete($message);`

Esta función es llamada cuando se envía satisfactoriamente un mensaje, el cual se encuentra contenido en la variable $message.

### onSendRequest

`public function onSendRequest(&$cancel, $message);`

Esta función es llamada cuando se solicita enviar un mensaje por el socket, el parámetro $cancel es utilizado para informar a PHPSocketMaster si se decea cancelar el envío de dicho mensaje, únicamente es necesario setear la variable en true y se cancelará el envío del mensaje, en la variable $message encontraremos el mensaje que se decea enviar.

`$cancel = false;`

# Nuevos eventos en desarrollo

### onRefresh

`public function onRefresh();`

Esta función es llamada cuando se refrezca el estado del socket (en cada repetición del bucle de refrezco).