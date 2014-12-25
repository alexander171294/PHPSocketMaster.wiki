A partir de la versión 0.2 se implementó un WebSocketBridge para responder a las necesidades del protocolo websocket, a partir de esta versión será posible manipular websocket sin tener que escribir el handshake, y los encode decode del protocolo, ya que PHPSocketMaster incluirá las funciones necesarias para una conexion websocket proveyendo de respuestas para el handshake, y mecanismos para Unmask y Mask, si se utiliza esto, el usuario solo deberá preocuparse por manipular el socket y sus mensajes, y no por responder los mensajes del protocolo.

## Variaciones

Para poder utilizar WebSockets con PHPSocketMaster no es necesario nada más que descargar la última versión y utilizarlo como si fuese un socket común con la diferencia de que ahora al refrezcar el listener (o en accept), tendremos que pasar como parametro SCKM_WEB para indicar que la conexion que aceptaremos se trata de un websocket y que de phpsocketmaster debe encargarse de solventar las necesidades del protocolo de websocket, quedando como única modificación al codigo normal lo siguiente:

`self::$sock->refreshListen(self::$NewClient, SCKM_WEB); // add SCKM_WEB for the WebSocket`

Como verá únicamente agregamos un parametro con la constante SCKM_WEB (perteneciente al namespace PHPSocketMaster\SCK_WEB.
El código original era:

`self::$sock->refreshListen(self::$NewClient); // detect new clients`

En este caso no se envía ningún parámetro ya que por defecto se usa SCKM_BASIC que le indica a PHPSocketMaster que no requiere ningún tratamiento especial ya que se trata de un socket básico.

Puede ver un ejemplo del uso de PHPSocketMaster para WebSocket usando el control nativo en la carpeta /examples/websocket2/

Y puede ver el código del uso de PHPSocketMaster sin el control nativo de WebSocket (escribiendo las respuestas al protocolo) en:
/examples/websocket/

## Eventos

En general los websockets tienen exactamente los mismos eventos que funcionan exactamente de la misma forma, hay pequeñas diferencias, sobre todo en el evento onConnect.

### onConnect

El evento onConnect es ejecutado dos veces cuando estamos trabajando con webSockets, la primera es exactamente igual que con un socketRegular, pero hay que tener en cuenta que en ese momento aún no se realizó el HandShake del protocolo websocket, de modo que si usted envía un mensaje en el evento onConnect creará un error en la conexión (En el futuro forzaremos a un error para avisar ésto).

La segunda ejecución ocurre cuando el protocolo realiza exitosamente el HandShake, es comparable con la funcion Ready de jquery. En ese momento es posible enviar mensajes por el socket.