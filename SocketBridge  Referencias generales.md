# Introducción
La clase SocketBridge es una clase que representa un socket puente entre la clase abstracta y extendible SocketEventReceptor y la clase Socket.
SocketBridge es una adaptación que le permite al socket guardarse en el SocketEventReceptor que crea el usuario para poder tener todas las funciones de socket en el SocketEventReceptor.

## Eventos

Todos los eventos son clones directos de la clase Socket.

[Funciones de la clase Socket](https://github.com/alexander171294/PHPSocketMaster/wiki/Funciones-del-Socket)

## Utilización.

Cada instancia obtenida de la clase SocketEventReceptor (al crearse una nueva conexión estando a la escucha se obtiene una instancia de esta clase) contiene una función interna para obtener una instancia de este tipo (getBridge), dicha funcion habilita la utilización de funciones básicas del socket dentro de los eventos ocurridos en el socket.