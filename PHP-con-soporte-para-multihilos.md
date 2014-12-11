# Introducción

Con el fin de facilitar la investigación por parte del usuario, trataremos de explicar brévemente qué cosas son necesarias para poder manejar multihilos con php.

Como se publicó en varios lugares de la documentación de phpSocketMaster, PHP no incluye soporte nativo para programación multihilo, de modo que el soporte fué terciarisado. De momento la librería pthreads para php es experimental y realmente no se puede considerar estable.

Queda bajo su responsabilidad la utilización de dicha librería.

# Enlaces

En esta sección pretendemos resumir los enlaces y la explicación de lo que serían.

## PHP Con soporte para Hilos.

El interprete de php debe estar compilado bajo la directiva de Thread Safe, para poder soportar multihilos.
En linux es necesario que usted recompile el interprete de php con ésta directiva. Para windows existen compilaciones oficiales que incluyen dicha directiva.

Consulte la [Página de descarga de windows](http://windows.php.net/download/) para conseguir una copia del interprete compilado para Thread Safe.

VC11 x86/x64 Thread Safe, es la nomenclatura que debe buscar.

NO DESCARGUE VC11 X86/X64 **NON** THREAD SAFE!!

## pThread library

Una ves que usted tiene php compilado para soportar hilos, necesita la librería encargada de otorgarle la gestión de hilos a php, en windows la .dll y en linux el .so, para linux como en el caso anterior usted debe compilar dicha librería y luego añadirla a php.ini.

En windows puede descargar la librería [Aquí](http://windows.php.net/downloads/pecl/releases/pthreads/) recomendamos la última versión (aunque en el desarrollo de la clase de hilos de phpSocketMaster utilizamos la versión 2.0.9).

[Aquí](https://github.com/krakjoe/pthreads) puede ver el repositorio oficial de la librería.

## Configuración de php.ini

En windows debe agregar las librerías descargadas a la carpeta de php (donde se encuentra php.exe) y la librería php_pthreads.dll también la debe agregar a la carpeta ext que se encuentra junto con el ejecutable de php.exe

En el php.ini agregar extension=php_pthreads.dll o extension=php_threads.so

Eso es todo, ya deberías poder usar hilos, te recomendamos ejecutar el script test_threads.php dentro de la carpeta test para asegurar que no haya ningún error.