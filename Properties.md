[Versión en español](https://github.com/alexander171294/PHPSocketMaster/wiki/Propiedades)

# Introduction

In this page is intended show the list of properties of sockets.

# List

## Current

### Address

**PHPSocketMaster >0.1**

`$socket->address;`

Return/set the local addres to listen or remote address to connect the socket.

> Set, accessible externally, internally and from events.

### Port

**PHPSocketMaster >0.1**

`$socket->port;`

Set the port of connect or listen.

> Set, accessible externally, internally and from events.

### socketRef

**PHPSocketMaster >0.3**

`$socket->socketRef`

Set or get the resource of type socket will use the class, (Resource (x) of type Socket).

> accessible externally and internally.

## Coming soon

### Domain

Specified the family of protocols using for the socket.

SCKM_INET Protocols based in Internet IPv4. TCP and UDP are common protocols of this family of protocols. 

SCKM_INET6 Protocols based in Internet IPv6. TCP and UDP are common protocols of this family of protocols. 

SCKM_UNIX Family protocols  of local communication. Hight efficient and low overload make it a great form of IPC (Interprocess Communication). 

### Protocol

Set or get the protocolo with use by socket. That can take one of two values: SCKM_TCP y SCKM_UDP.

### ConnectionType

Return SCKM_UNKNOWN, SCKM_CLIENT or SCKM_SERVER depending if is a socket which is not defined, a socket used to connect to a host, or a socket that is listening respectively.

### Type

Return SCKM_WEB or SCKM_BASIC depending if is a socket that uses the web protocol or is a regular socket. (Remember  que utiliza el protocolo web o es un socket regular. (Remember that the socket at listen always is a socket of type SCKM_BASIC. even though it is accepting connections of type websocket)

### State

Return if the socket is connected or not connected.