[English version](https://github.com/alexander171294/PHPSocketMaster/wiki/Properties)

# Introducción

En ésta página se pretende establecer la lista de propiedades de los sockets.

# Listado

### Address

**PHPSocketMaster >0.1**

`$socket->address;`

Devuelve/establece la dirección local a la que se está escuchando o la dirección remota a la que se está conectando el socket

> Seteable, Accesible externa, interna y desde eventos.

### Port

**PHPSocketMaster >0.1**

`$socket->port;`

Establecer el puerto al que se va a conectar/escuchar.

> Seteable, Accesible externa, interna y desde eventos.

### socketRef

**PHPSocketMaster >0.3**

`$socket->socketRef`

Establece u obtiene el recurso de tipo socket que utilizará la clase, (Resource (x) of type Socket).

> Accesible externa e internamente.

### Domain

**PHPSocketMaster >1.1**

Especifica la familia de protocolos que va a usar por el socket.

SCKM_INET Protocolos basados en Internet IPv4. TCP y UDP son protocolos comunes de esta familia de protocolos. 

SCKM_INET6 Protocolos basados en Internet IPv6. TCP y UDP son protocolos comunes de esta familia de protocolos. 

SCKM_UNIX Familia de protocolos de comunicación local. Alta eficacia y baja sobrecarga la hacen una gran forma de IPC (Interprocess Communication - Comunicación entre procesos). 

### Protocol

**PHPSocketMaster >1.1**

Establece o devuelve el protocolo que utilizara el Socket. Puede tomar uno de los dos siguientes valores: SCKM_TCP y SCKM_UDP.

### ConnectionType

**PHPSocketMaster >1.1**

Devuelve SCKM_UNKNOWN, SCKM_CLIENT o SCKM_SERVER dependiendo si es un socket que aún no está definido, un socket utilizado para conectarse a algún host, o un socket que se encuentra a la escucha respectivamente.

### Type

**PHPSocketMaster >1.1**

Devuelve SCKM_WEB o SCKM_BASIC dependiendo si es un socket que utiliza el protocolo web o es un socket regular. (Recordemos que el socket a la escucha siempre será un socket de tipo SCKM_BASIC por más que esté aceptando conexiones de tipo websocket)

### State

**PHPSocketMaster >1.1**

Devuelve si el socket se encuentra conectado o no.