# Introducción

**Documentación en construcción**

El soporte nativo para programación sin eventos se soporta a partir de la versión 1.0, para utilizarlo, usted debe implementar la clase void.socketMaster.php dentro de la carpeta src/package, cada ves que necesite crear una clase de eventos puede utilizar la misma, y luego chequear sus variables internas para comprobar los cambios de estado, los nuevos valores y los mensajes recibidos.

Nuestra recomendación es que bajo ningún punto de vista utilice esta clase para todos los casos, y como solución principal, recomendamos que usted se adapte a sockets orientados a eventos por muchos motivos. Enumeraremos algunos a continuación.

### Advertencias

* La clase void.socketMaster.php es en realidad un empaquetado de sockets que define todos los eventos para que establezcan valores a las propiedades, SocketMaster no está pensado para trabajar de esta forma por lo que puede acarrear algunos problemas tales como la pérdida de información cuando no se revisa muy seguido el estado de la clase.

* Si usted trabaja de esta forma no orientada a eventos, usted pierde muchisima flexibilidad por parte de las posibilidades de trabajo en paralelo por cada socket, y mucho más rendimiento cuando usted trabaja con hilos.

* Si usted utiliza la forma empaquetada, también pierde flexibilidad a la hora de programar un control de múltiples sockets y de gestión de cada uno, aunque en principio no lo parezca, en realidad es así. Además por supuesto pierde muchisimo rendimiento también por parte de la gestión y control de multiples sockets.

* Con el fin de facilitar al programador el uso de la librería, fué programada para eventos, su forma empaquetada además de perder flexibilidad, rendimiento, etc. Genera limitaciones globales y bastante importantes a la hora de manejar las tareas realizadas cuando un socket cambia de estado.

* Un tema que no hay que dejar de lado es la falta de documentación y el poco soporte que se le dará a esta forma obsoleta de gestionar los eventos del socket (no basada en eventos), por lo que corre por su entera responsabilidad el uso o no de SocketMaster de forma empaquetada.

### Resumen
Como se dio a entender y es correcto, los sockets son empaquetados, es decir que en realidad no pierden los eventos, sino que tienen preprogramadas las tareas a realizar en caso de ocurrir sus eventos, dejando a la vista del programador un mero envoltorio.

# Uso general

### Introducción

### Propiedades

### Funciones