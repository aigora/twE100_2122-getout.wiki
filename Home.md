# Trabajo de Informática: Laberinto
Proyecto GetOut! - Grupo E-100 ETSIDI-UPM

## Idea general del trabajo
El trabajo consiste en realizar un programa, en este caso un laberinto que se puede jugar en la terminal, programado en lenguaje C. 

Para la idea inicial nos hemos aferrado a las bases y requerimientos propuestos en el documento de trabajo final colgado en Moodle en el que señala que el laberinto tiene que tener una única salida, el usuario tiene que poder introducir las coordenadas iniciales, el programa tiene que dar pistas al usuario y tiene que ofrecer varios laberintos que sea fácilmente ampliable.

## Funcionalidades implementadas


## Utilización del programa
Para poder ejecutar el programa primero hay que compilarlo. Este programa funciona en Windows. Para ello vamos a necesitar un compilador, nosotros hemos utilizado y recomendamos instalar MinGW que es una instalación ligera del compilador GCC. Si ya tienes un compilador de C entonces no es necesario instalarse nada más.

Para instalar MinGW vamos a irnos a su página en SourceForge ([aquí](https://sourceforge.net/projects/mingw/)), nos descargamos el instalador y seguimos adelante hasta que veamos la pantalla de selección de opciones de lo que queremos instalar. Nosotros estamos interesados en todos los paquetes que sirven para C / C++ pero para evitar problemas Marcamos todas las casillas y después en la pestaña de instalación le damos a comenzar instalación. Va a tardar un rato.

Cuando tengamos todo instalado buscamos en la búsqueda de Windows "variables del entorno" y vamos a ver una opción que es "editar las variables del entorno", le damos y nos va a salir un menú en el que debajo de los tres cuadros de texto hay otro botón en el que pone "variables de entorno", le damos y va a abrir una nueva ventana en el que nos muestra dos listas, estamos interesados en la de abajo que pone "variables del sistema" y buscamos en la lista "Path", le damos a editar y nos debe salir un menú en el que nos debe salir la opción de añadir una nueva. Le damos y añadimos la dirección de la carpeta bin de nuestra instalación de MinGW que es "C:\MinGW\bin". 

Con eso le damos a aceptar guardando los cambios y para probar si hemos hecho la instalación bien abrimos una nueva terminal y pones "gcc --version" y nos debería salir la información del compilador si lo hemos hecho bien.

También nos interesa saber si reconoce el comando make, para ello ponemos "make --version" y si nos sale su información es que está listo para utilizar. Si no tenemos que modificar un archivo dentro de la carpeta bin de MinGW ya el programa make no se llama así en algunas instalaciones. Si nos pasa eso podemos utilizar "mingw32-make" en vez de "make" pero la solucion si quieres poner solo make es ir a la carpeta bin de MinGW y cambiar el nombre del archivo "mingw32-make" a simplemente "make".

Una vez comprobado que funciona correctamente podemos compilar el programa ejecutarlo correctamente. Para compilar el programa vamos a utilizar el makefile por lo tanto entramos en la carpeta de nuestro proyecto en el terminal y con solo poner make nos va a compilar el programa final.

Si eso fallase tendremos que poner esta serie de comandos (editar luego)


## Funciones implementadas


## Acerca de los ficheros


## Miscelánea