[Versión en español](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-cliente)

# Connection

As stated in the introduction, in order to implement a socket, must be create a extension of the class SocketMaster, that implement the events, for our code please x thing to occurs an event.
One example of the extension of class you see in examples/client-chat/server.php

Later is necessary instantiate the new class, passing the parameters to constructor, specified in the interface of socketMaster (src/iSocketMaster.php).

Also you see more details of the functions of SocketMaster in the wiki page related.

`$example = new SocketExample('localhost', '2026');`

Once done this, is necessary execute the function of object socket, for becomes effective the connection, since actually have the object but are not yet connected:

`$example->connect();`

The success result of connection, call to event onConnect of the class SocketExample (Extension of SocketMaster) where they should be our instruction our instructions on what to do when connected to server.

From this moment, you can send and receive messages.

To close the socket and the connection, you can delete the instance of the class using:

`unset($example)`

Likewise at end execution of the script, automatically destroy all objects in memory and as resoult, called all functions __destruct and all events onDisconnect.

**Warning**
With function unset you delete the object, so if you wanted to reconnect the socket, or make a connection to other server using same object of socket without make one new, must use the function disconnect.

`$example->disconnect();`

Finally, you can change the values of address, port and connecting, or simply make the connection again without settin new values (using the previous link).

`$example->address = 'localhost';`

`$example->port = 75;`

`$example->connect();`