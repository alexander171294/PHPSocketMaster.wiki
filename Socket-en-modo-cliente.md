[English Version](https://github.com/alexander171294/PHPSocketMaster/wiki/Client-socket-mode)

# Conexion

Como se dice en la introducción para implementar un socket se debe crear una extensión de la clase SocketMaster, que implemente los eventos, para que nuestro codigo haga x cosa al ocurrir un evento.
Un ejemplo de la extension de la clase se puede encontrar en examples/client-chat/server.php

Luego es necesario instanciar la clase nueva, pasando como parametros al constructor los parametros que se especifican en la interfaz de SocketMaster (src/iSocketMaster.php).

También puede ver mas detalles de las funciones del SocketMaster en la página de la wiki.

`$example = new SocketExample('localhost', '2026');`

Una vez hecho esto se debe ejecutar la funcion del objeto socket, para que haga efectiva la conexion, ya que actualmente tenemos el objeto socket pero aún no se encuentra conectado:

`$example->connect();`

El resultado satisfactorio de la conexión ejecutará el evento onConnect de la clase SocketExample (extensión de SocketMaster) donde deben estar nuestras instrucciones de lo que hacer cuando se conecte al servidor.

A partir de este momento se pueden enviar y recibir mensajes.

Para cerrar el socket y la conexion usted puede eliminar la instancia de la clase utilizando 

`unset($example)`

De igual forma al finalizar la ejecución de nuestro codigo se destruirán todos los objetos en memoria y como resultado se llamarán a todas las funciones __destruct y a todos los eventos onDisconnect.

**Atención:**
Con unset usted elimina el objeto, por lo cual si quiciera reconectar ese socket, o realizar una conexión a otro servidor usando el mismo objeto de socket sin crear uno nuevo, debe utilizar la funcion disconnect

`$example->disconnect();`

Luego usted puede cambiar los valores de la direccion y el puerto y realizar la conexión, o simplemente realizar de nuevo la conexión sin establecer nuevos valores (se utilizarán los de la conexión anterior)

`$example->address = 'localhost';`

`$example->port = 75;`

`$example->connect();`