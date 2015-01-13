[Versión en español](https://github.com/alexander171294/PHPSocketMaster/wiki/onEvent-Funciones)

# Events

### onConnect

`public function onConnect()`

The onConnect function is a abstract function to be rewritten at time of extend the class socket, this funcion is automatically executed when start success connection of actual socket.

### onDisconnect

`public function onDisconnect()`

The onDisconnect function is a abstract function to be rewritten at time of extend the class socket, this function is automatically executed when call to destructor of the original class, in others words, when destroy the socket, and  also is automatically called in case of incomming null message during the read of incomming messages, this null message possibly give disconnection of socket, in other hand also is automatically called both refresh and refreshListen when occur inesperated error (probably because the socket is refreshing when no is connected).

### onReceiveMessage

`public function onReceiveMessage($message)`

The onDisconnect function is a abstract function to be rewritten at time of extend the class socket, this function is automatically called when the socket receive a message, this event occur in the refresh function.

### onError

`public function onError($errorMessage)`

The onDisconnect function is a abstract function to be rewritten at time of extend the class socket, this function is automatically called when occur any errors.

### onNewConnection

`public function onNewConnection(SocketBridge $socket)`

This function is executed in listening context, when use phpsocketmaster for listen incoming connections, after accept a new incoming connection, this function is automatically executed. If you use socketmaster class is need you rewrite this function but not implement (implement the null code), but in the present structure of SocketMaster is necessary rewrite this function.

### onSendComplete

`public function onSendComplete($message);`

This function is automatically called when you send message succesfully, the message variable contain a message dispatched.

### onSendRequest

`public function onSendRequest(&$cancel, $message);`

This function is automatically called when you request send a message by the socket, the parameter $cancel is used to report to PHPSocketMaster if you want cancel the send of message, only is necessary set the variable to true and then cancel send of message, in the $message variable, find the message to dispatch.

`$cancel = false;`

# New events in develop


### onRefresh

`public function onRefresh();`

This function is automatically called when refresh the socket status (in the refresh loop).