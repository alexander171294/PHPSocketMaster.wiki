# Introducción

En ésta página se pretende establecer la lista de propiedades de los sockets.

# Listado

## Actuales

### Address

Devuelve/establece la dirección local a la que se está escuchando o la dirección remota a la que se está conectando el socket

### Port

Establecer el puerto al que se va a conectar/escuchar.

## Futuros

### Protocol

Establece o devuelve el protocolo que utilizara el Socket. Puede tomar uno de los dos siguientes valores: SCKM_TCP y SCKM_UDP.

### ConnectionType

Devuelve SCKM_UNKNOWN, SCKM_CLIENT o SCKM_SERVER dependiendo si es un socket que aún no está definido, un socket utilizado para conectarse a algún host, o un socket que se encuentra a la escucha respectivamente.

### PType

Devuelve SCKM_WEB o SCKM_BASIC dependiendo si es un socket que utiliza el protocolo web o es un socket regular. (Recordemos que el socket a la escucha siempre será un socket de tipo SCKM_BASIC por más que esté aceptando conexiones de tipo websocket)

### LocalIP

Devuelve la dirección IP de la máquina local.

### State

Devuelve si el socket se encuentra conectado o no.