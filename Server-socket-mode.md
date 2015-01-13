[Versión en Español](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-Servidor)

You see a example of PHPSocketMaster on server mode, here: examples/server-chat/server.php

# Required classes

First, we must have a extension of SocketMaster, as in socket on client mode, in the example of server-chat this class is in /examples/server-chat/Listen.php, this class which will receive the events of socket acting as receptor of the incomming connections (all know that there must be someone at the door greeting guests, in this case is a socket who receives incoming connections).
SocketMaster when one reception occurs, and make a new connection, make a new object of SocketMaster, but is possible that the behaivor of receptor socket and clients sockets differ, is necessary make diferent classes.
In the chat example, is possible see in this class: /examples/server-chat/newClient.php. You note that is a extension of SocketEventReceptor (Abstract Class designed for new connections established using the connection reception).
In this last extension, you write the code for the events in the clients of server, while in Listen you write the code for the events of scoket receptor.

# Putting the socket to listen

Once having the extensions of all classes, is instanced the extension of SocketMaster (the listener) and execute the function listen, at build the instance of the extension of SocketMaster (in the example is the listener), must be pass for parameters the name of the host at listen (normally in all situations is localhost or the ip of server), and the port that listen (where the clients connects).

`$sock = new Socket('localhost', '2026');`

`$sock->listen(); `

Then create a instance of the extension of SocketEventReceptor that represent the codes execute in the connections, (not the listen socket) in the example is named newClient.

`$NewClient = new newClient();`

Build this instance for the next client that connect to the server, our recomendation is make a new instance for each client, in this way we can save the individual data for each client.

# Recepiving new connections

Depends of the case, you have use a two options, the first is use:
`$socket->refreshListen($NewClient);` 
Check the status of the connections checking for new connection, this will in this moment, but, if in this moment not have new connection waiting for accept, this function end and not accept future connections.
If occurs exist new connection incomming waitin for accept, automatically call to:
`$socket->accept($newClient);`

The second option is use accept without refreshListen, the diff is that function accept stop te code and wait for a new connection, for the limitation of php related to concurrence, probably you use in the 99% of cases the function refreshListen.

Anyway, when te connection is occurs this call to the event:
`public function onNewConnection(SocketBridge $socket)`
Of listen socket, for you decide to do with new socket instanced of SocketBridge (an extension of socketMaster designed for work as bridge between SocketMaster and SocketEventReceptor) in this moment, all events of the new socket will be called of the class newClient, the listener continue executing the events of the class Listen.
Our recomendation is save the $socket for future when is required for send messages or anithing else.
Besides creating a new instance of newClient for the next client that accept the listener.

# General References
[SocketBridge - General References](https://github.com/alexander171294/PHPSocketMaster/wiki/SocketBridge--Referencias-generales)

[SocketEventReceptor - General References](https://github.com/alexander171294/PHPSocketMaster/wiki/SocketEventReceptor---Referencias-generales)