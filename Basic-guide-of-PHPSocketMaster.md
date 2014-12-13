[versión en español](https://github.com/alexander171294/PHPSocketMaster/wiki/Gu%C3%ADa-b%C3%A1sica-de-PHPSocketMaster)

# Dependencies

The requirements of the class PHPSocketMaster is relatively few, for his performance only need to support sockets in php. For this reason, you need config the php.ini file. 
Then only need include the file of interface iSocketMaster (The others files loading automatically with dependencies of SocketMaster).
In order to config php for use Sockets, please review the documentation of php for enable sockets.

PHPSocketMaster with multithreads for the moment is experimental and only work in the last version (1.0).
To configure php with multithread you must perform some steps, and see the steps in next link: [Sockets MultiThread](https://github.com/alexander171294/PHPSocketMaster/wiki/Multihilos-ThreadedSocketMaster).

# Creation of socket

In general terms, for create a socket you have program a new class extends SocketMaster, for write the code to be executed at occur an event (when the socket is instantiated can ocur modifications and these will execute functions representing the events ocurred).

`// example of implementation of Class Socket Master`

`class Socket extends SocketMaster`

`{`

`}`

# Events of SocketMaster

* onConnect
* onDisconnect
* onReceiveMessage
* onError
* onNewConnection
* onSendRequest
* onSendComplete

for view more details, view the link [here](https://github.com/alexander171294/PHPSocketMaster/wiki/onEvent-Funciones)

# Modes of use

On the one hand, the socket class can be used as client or in other words for connect to a server, view [Socket in mode client](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-cliente).

On the other hand, the socket class can be used as server, for serve new incomming connections, it gets the socket to listening and it initiate receive the incomming connections, making new instances of socketMaster for you use the connections individually as objects. view [Socket in server mode](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-Servidor).