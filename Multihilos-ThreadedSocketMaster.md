# Información General

## Ventajas

PHPSocketMaster por defecto trabaja sin hilos, esto es, que se atiene a un solo bucle principal para refrescar el estado de cada socket que se maneje, para poder dilucidar si hay o no hay cambios, nuevos mensajes, etc.
Esto trae bastantes inconvenientes, es bastante limitado, y evita que se realicen tareas mientras el bucle de refrezco se está ejecutando.
Si se utilizan hilos, el bucle de refrezco pasa a un segundo plano, dejando al programa libre de hacer lo que le plazca mientras corre en segundo plano las comprobaciones de cambios de estados de los sockets.
También se puede dejar a la espera de una respuesta a un socket y seguir realizando tareas hasta que llegue dicha respuesta, y un sinfin de utilidades.

## Desventajas

PHP no tiene control nativo de hilos, de modo que es necesaria la utilización de pThreads, que resulta ser una librería experimental para php.
Actualmente pThreads tiene bastantes limitaciones, y está complicando bastante mi trabajo a la hora de implementar dichos hilos, puesto que me trae problemas con las referencias de los objetos.

## ¿Cómo afectará mi código?

En cuestión de sintaxis (Esto es en las especificaciones de la definición) entre PHPSocketMaster y ThreadedPHPSocketMaster (sin y con hilos), no hay diferencia, las funciones publicas son las mismas, las clases tienen los mismos nombres, de hecho ambas clases SocketMaster y ThreadedSocketMaster utilizan la misma interface para garantizar que no habrá problemas de compatibilidad.
La única diferencia es que las funciones de RefreshLoop no congelarán su código y sino que ejecutarán el bucle en segundo plano siguiendo con el código escrito a continuación.

# Implementación

## ¿Cómo utilizo los hilos en mi código?

Para indicar que deseas crear los sockets en hilos separados debes antes de incluir la interface de SocketMaster, definir la constante SCKM_THREAD como true. Ésto es, al principio del código, quedando de la siguiente manera:

`define('SCKM_THREAD', true);`

`require('iSocketMaster.php');`

Si no quieres utilizar hilos, no escribas la linea que define SCKM_THREAD. Cuando cargues la interface la misma se encargara de cargar la clase de sockets correspondiente para utilizar o no sockets con hilos.

## ¿Qué cosas funcionarán con hilos?

Actualmente se está implementando únicamente hilos en instancias individuales utilizadas en modo cliente, por lo tanto, si pones los sockets en modo escucha, aquellas nuevas conexiones no ingresarán en nuevos hilos.

## ¿Debo llamar al bucle refreshLoop o crear un bucle para refresh?

NO, la clase se encarga automáticamente de llamar a dicha función al ejecutar la función connect satisfactoriamente.

# ADVERTENCIA

Los hilos en PHPSocketMaster son experimentales, y hasta la versión en curso no funcionan o su funcionamiento puede ser inesperado. Nuestra recomendación es que no utilices el modo de hilos, con el tiempo será ajustado finamente hasta lograr una estabilidad relativamente buena, entonces es probable que optemos por cambiar la estructura principal directamente a hilos y dejar de forma opcional sin hilos con una constante (inversamente al funcionamiento actual).

**No use hilos salvo que esté completamente seguro de lo que está haciendo.**

# WThreads

## Razón

La razón de ser de esta definición de hilos, es para tratar de solucionar una serie de inconvenientes con el control nativo de sockets de php que dan por resultado una falla en los hilos.
Para poder utilizar hilos inicialmente y dada la falta de recursos para poder resolver el problema de los sockets nativos y los hilos, se decidió desarrollar una clase en paralelo para utilizar sockets instanciandolos como componentes (esto es utilizando COM). Pero, WThreads solo funciona sobre windows, dado que los sockets se generan utilizando el modelo de componentes de Microsoft.

## Diferencias

Cumple con todas las advertencias, avisos y explicaciones que ThreadedSocketMaster, pero para especificar a PHPSocketMaster que utilice los WThreads, es necesaria la definición de la constante:

`define('SCKM_WTHREAD', true);`

en ves de definir la constante SCKM_THREAD

## Estado

actualmente no se llegó muy lejos con el desarrollo de la versión de componentes de sockets con hilos, de modo que aún no funciona.

### Resumen:

Ninguna de las dos opciones (ThreadedSocketMaster o WThreads) funciona actualmente.

**ThreadedSocketMaster**

S.O. Linux/Windows

Estado: inestable

Futurología: desarrollo pausado.

**WThreads**

S.O. Windows

Estado: Iniciando desarrollo

Futurología: desarrollo en curso.