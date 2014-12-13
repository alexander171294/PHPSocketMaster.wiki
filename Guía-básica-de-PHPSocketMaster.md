[English version](https://github.com/alexander171294/PHPSocketMaster/wiki/Basic-guide-of-PHPSocketMaster)

# Dependencias

Los requicitos de la clase PHPSocketMaster son relativamente pocos, para su funcionamiento unicamente necesitas que tu instalación de php soporte las funciones de sockets básicas que utiliza php.
Luego solo necesita incluir el archivo de interface iSocketMaster (El resto de los archivos se cargan por si solos como dependencias de SocketMaster).
Para configurar php para utilizar Sockets por favor revisa la siguiente documentación aquí.

PHPSocketMaster con multihilos por el momento es experimental y solo funciona en la versión actuál (1.0) y las versiones superiores que salgan.
Para configurar php con multihilos usted debe llevar a cabo algunos pasos que puede ver en la sección correspondiente [Sockets Multihilo](https://github.com/alexander171294/PHPSocketMaster/wiki/Multihilos-ThreadedSocketMaster).

# Creacion de una Socket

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
* onSendRequest
* onSendComplete

puede ver mas detalles [aquí](https://github.com/alexander171294/PHPSocketMaster/wiki/onEvent-Funciones)

# Modos de uso

Por un lado la clase Socket puede ser usado como cliente o para conectarse a un servidor vease [Socket en modo cliente](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-cliente).

Por otro lado la clase Socket puede ser usada como servidor para servir nuevas conexiones entrantes, se pone el socket a la escucha y este empezará a recibir las solicitudes de conexion creando nuevas instancias de socket para que usted utilice las conexiones individualmente como objetos. vease [Socket en modo servidor](https://github.com/alexander171294/PHPSocketMaster/wiki/Socket-en-modo-Servidor).
