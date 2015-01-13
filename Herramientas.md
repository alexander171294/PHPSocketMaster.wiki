# Introducción

Para ayudar en el desarrollo de proyectos utilizando sockets en php, se implementaron algunas herramientas que mejoran la experiencia a la hora de programar usando con sockets, la idea es mejorar la flexibilidad y funcionalidad de los sockets.

## SetTimeOut

`PHPSocketMaster >= 1.1`

Para poder programar "limitadores" o eventos que ocurran cada tanto tiempo (Por ejemplo un ping-pong entre el servidor y el cliente con el objetivo de asegurar la conexión entre usuarios, o por necesidad de un protocolo, por ejemplo si usted crea un servidor de IRC aproximadamente cada 300 segundos es necesario enviar un ping al cliente y luego el mismo debe responder pong) se desarrolló la función SetTimeOut ($this->setTimeOut) que permite establecer la ejecución de una función dentro del socket cada x tiempo o dentro de x tiempo.

SetTimeOut permite ejecutar una función luego de x segundos, o repetirla cada x segundos.

### Habilitar SetTimeOut

Para poder utilizar setTimeOut usted debe incluir el trait timeOut, para ello debe agregar luego del inicio de su clase que estabelece los eventos, "use timeOut", por ejemplo:

`class newClient extends SocketEventReceptor`

`{`

`    use timeOut;`

o


`class misocket extends SocketMaster`

`{`

`    use timeOut;`

Luego usted podrá utilizar las funciones SetTimeOut y timeOut_refresh, para que SetTimeOut funcione necesita llamar regularmente a timeOut_refresh y actualizar el estado de la tabla de tareas. Recomendamos utilizar el evento onRefresh para llamar regularmente a timeOut_refresh:

`public function onRefresh()`
`{`

`$this->timeOut_refresh();`

`}`

