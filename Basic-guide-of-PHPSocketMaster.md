[versión en español](https://github.com/alexander171294/PHPSocketMaster/wiki/Gu%C3%ADa-b%C3%A1sica-de-PHPSocketMaster)

# Dependencies

The requirements of the class PHPSocketMaster is relatively few, for his performance only need to support sockets in php. For this reason, you need config the php.ini file. 
Then only need include the file of interface iSocketMaster (The others files loading automatically with dependencies of SocketMaster).
In order to config php for use Sockets, please review the documentation of php for enable sockets.

PHPSocketMaster with multithreads for the moment is experimental and only work in the last version (1.0).
To configure php with multithread you must perform some steps, and see the steps in next link: [Sockets MultiThread](https://github.com/alexander171294/PHPSocketMaster/wiki/Multihilos-ThreadedSocketMaster).

# Creation of socket

En terminos generales para crear un socket usted debe crear una nueva clase extendiendo a SocketMaster para escribir el código que se ejecutará al ocurrir un evento (cuando el socket esté instanciado le pueden ocurrir modificaciones y estas llevarán a la ejecución de funciones que representen los eventos ocurridos).

`// example of implementation of Class Socket Master`

`class Socket extends SocketMaster`

`{`

`}`

# Eventos de SocketMaster

* onConnect
* onDisconnect
* onReceiveMessage
* onError
* onNewConnection

puede ver mas detalles [aquí](https://github.com/alexander171294/PHPSocketMaster/wiki/onEvent-Funciones)

# Modos de uso

Por un lado la clase Socket puede ser usado como cliente o para conectarse a un servidor vease [Socket en modo cliente](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-cliente).

Por otro lado la clase Socket puede ser usada como servidor para servir nuevas conexiones entrantes, se pone el socket a la escucha y este empezará a recibir las solicitudes de conexion creando nuevas instancias de socket para que usted utilice las conexiones individualmente como objetos. vease [Socket en modo servidor](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-Servidor).
