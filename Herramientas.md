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

### Utilizar setTimeOut

En cualquier función de su código puede llamar a la función setTimeOut que formará parte de su clase luego de la linea `use timeOut;`

Puede por ejemplo escribir

`$this->setTimeOut(array($this, 'mensaje'), 10.5);`

ésto ejecutará la función mensaje de ésta clase, cada 10 segundos y medio.

### Parámetros:

setTimeOut($CallBack, $time, $repeat, ...$params);

**Callback** puede ser el nombre de una función global (no perteneciente a una clase) ej 'hola' llamará a hola(). Puede ser también una función de una clase estática ej: 'algo::funcion'. Puede ser una función de una instancia de una clase en particular usando un arreglo array(instancia, 'funcion') donde instancia puede ser también $this o self para establecer una función de esta clase.

**Time** es la cantidad de segundos que tardará en ser ejecutada la función por ejemplo 10 segundos (acepta decimales).

**repeat** si adquiere el valor true, la función será ejecutada cada $time, mientras que si es false la función será ejecutada una sola ves pasado el $time.

Luego del tercer parámetro, el resto será enviado como parámetro a la función que se está llamando.

Si usted tiene una versión vieja de php en la cual no se permite el operador ..., automáticamente será cargada una función de SetTimeOut que el cuarto parámetro sea un arreglo con los valores que serán pasados por parámetros a la función que sea llamada, array('param1', 'param2', 'param3') por ejemplo.
