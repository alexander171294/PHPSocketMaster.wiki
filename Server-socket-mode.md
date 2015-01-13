[Versión en Español](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-Servidor)

You see a example of PHPSocketMaster on server mode, here: examples/server-chat/server.php

# Required classes

First, we must have a extension of SocketMaster, as in socket on client mode, in the example of server-chat this class is in /examples/server-chat/Listen.php, this class which will receive the events of socket acting as receptor of the incomming connections (all know that there must be someone at the door greeting guests, in this case is a socket who receives incoming connections).
SocketMaster when one reception occurs, and make a new connection, make a new object of SocketMaster, but is possible that the behaivor of receptor socket and clients sockets differ, is necessary make diferent classes.
In the chat example, is possible see in this class: /examples/server-chat/newClient.php. You note that is a extension of SocketEventReceptor (Abstract Class designed for new connections established using the connection reception).
In this last extension, you write the code for the events in the clients of server, while in Listen you write the code for the events of scoket receptor.

# Poniendo el SocketMaster a la escucha

Una vez teniendo las extensiones de ambas clases, se instancia la extension de SocketMaster (el listener) y se ejecuta su función listen, al construir la instancia de la extension de SocketMaster (en el ejemplo es el listener), se deben pasar por parametros el nombre del host a la escucha (normalmente en todas las situaciónes es localhost o la ip local) y el puerto que se quiere escuchar (donde los clientes se conectarán).

`$sock = new Socket('localhost', '2026');`

`$sock->listen(); `

Luego también creamos una instancia de la extensión de SocketEventReceptor que representa los códigos que se ejecutaran en las conexiones individuales y no en el socket que recibe conexiones nuevas. (en el ejemplo esta clase se llama newClient)

`$NewClient = new newClient();`

Creamos esta instancia para el proximo cliente que se conecte a nuestro server, nuestra recomendacion es crear una instancia para cada cliente en particular, de esa forma se pueden guardar datos individuales para cada cliente.

# Recepcion de conexiones

Dependiendo de la forma de trabajar se puede utilizar de dos formas, la primera es usar 
`$socket->refreshListen($NewClient);` 
que comprobará el estado de las conexiones verificando si hay una nueva conexion, esto lo hará en este instante, de modo que si actualmente no hay nuevas conexiones seguirá con el código que se encuentre debajo de esta llamada, si ocurre que hay una nueva conexion esperando a ser aceptada, esta función llamará automáticamente a la función accept, por otra parte puedes usar directamente 
`$socket->accept($newClient);`
sin utilizar refreshListen, la diferencia es que la función accept se frenará a esperar una nueva conexión sin proseguir con la ejecucion del código hasta que no haya una nueva conexión a la espera, dadas las limitaciones de php en cuanto a concurrencia, es probable que usted utilice en el 99% de los casos la función refreshListen para poder hacer otras comprobaciones sin tener que esperar nuevas conexiones, y verificar a diario si hay nuevas conexiones llamando múltiples veces a refreshListen.

En cualquiera de los dos casos cuando la conexión se haga efectiva esto llamará a la función 
`public function onNewConnection(SocketBridge $socket)`
Del Listen, para que usted decida que hacer con este nuevo socket que es instancia de SocketBridge (una extensión de SocketMaster diseñada para hacer de puente entre SocketMaster y SocketEventReceptor), a partir de este momento todos los eventos de este nuevo socket serán ejecutados de la clase newClient, mientras que el listener seguirá ejecutando los eventos de la clase Listen.
Nuestra recomendación es que guarde este $socket para luego cuando se requiera utilizarle para mandar mensajes o lo que sea necesario mediante esta conexion.
Además de crear una nueva instancia de newClient para el próximo cliente que acepte el listener.

# Referencias generales
[SocketBridge - Referencias generales](https://github.com/alexander171294/PHPSocketMaster/wiki/SocketBridge--Referencias-generales)

[SocketEventReceptor - Referencias generales](https://github.com/alexander171294/PHPSocketMaster/wiki/SocketEventReceptor---Referencias-generales)