# Trabajo de Informática: Laberinto
![](https://github.com/aigora/twE100_2122-getout/blob/master/logo.png)

Proyecto GetOut! - Grupo E-100 ETSIDI-UPM

## Idea general del trabajo
El trabajo consiste en realizar un programa, en este caso un laberinto que se puede jugar en la terminal, programado en lenguaje C. 

Para la idea inicial nos hemos aferrado a las bases y requerimientos propuestos en el documento de trabajo final colgado en Moodle en el que señala que el laberinto tiene que tener una única salida, el usuario tiene que poder introducir las coordenadas iniciales, el programa tiene que dar pistas al usuario y tiene que ofrecer varios laberintos que sea fácilmente ampliable.

## Funcionalidades implementadas
Como hemos recalcado en el punto anterior hemos implementado todas las funcionalidades que pedía la tarea pero además de eso hemos implementado otras funciones como puede ser el historial de partidas jugadas o más notablemente el editor de laberintos que permite hacer laberintos personalizados.

Ahora veremos todas las funcionalidades con capturas de pantalla:

![image](https://user-images.githubusercontent.com/99497523/170396387-23dc1280-36c8-44c9-aebd-1d8440fe63df.png)

Esta es la pantalla principal que aparece según entras al juego. Como bien dice para una mejor experiencia se recomienda jugar a pantalla completa con el texto pequeño, recomendamos utilizar un monitor más o menos grande para obtener toda la experiencia pero también puedes reducir el zoom con control+(rueda del ratón).

![image](https://user-images.githubusercontent.com/99497523/170396685-ca0d59c9-3bfa-43f4-9008-5b048953b5d8.png)

Esta es la siguiente pantalla con la que se va a encontrar la gente en la cual tenemos la opción de jugar en la que entra a otra pantalla en la que nos va a dejar seleccionar la dificultad, esta es la idea principal de este proyecto. Luego tenemos la opción de historial que es una funcionalidad extra que hemos añadido que permite ver partidas que se han jugado con anterioridad y los pasos que se han necesitado. Por último y claramente no menos importante tenemos el editor de niveles, este nos permite hacer niveles desde 0 y jugarlos todo ello sin salir del programa; podemos hacer niveles que van de tamaño 4x4 a un máximo de 50x50.

## Utilización del programa
Para poder ejecutar el programa primero hay que compilarlo. Este programa funciona en Windows. Para ello vamos a necesitar un compilador, nosotros hemos utilizado y recomendamos instalar MinGW que es una instalación ligera del compilador GCC. Si ya tienes un compilador de C entonces no es necesario instalarse nada más.

Para instalar MinGW vamos a irnos a su página en SourceForge ([aquí](https://sourceforge.net/projects/mingw/)), nos descargamos el instalador y seguimos adelante hasta que veamos la pantalla de selección de opciones de lo que queremos instalar. Nosotros estamos interesados en todos los paquetes que sirven para C / C++ pero para evitar problemas marcamos todas las casillas del Basic Setup y después en la pestaña de instalación le damos a aplicar cambios. Va a tardar un rato.

![image](https://user-images.githubusercontent.com/99497523/170399784-2c25bf25-237d-4b28-b9a1-edbdbecebac9.png)

Cuando tengamos todo instalado buscamos en la búsqueda de Windows "variables del entorno" y vamos a ver una opción que es "editar las variables del entorno", le damos y nos va a salir un menú en el que debajo de los tres cuadros de texto hay otro botón en el que pone "variables de entorno", le damos y va a abrir una nueva ventana en el que nos muestra dos listas, estamos interesados en la de abajo que pone "variables del sistema" y buscamos en la lista "Path", le damos a editar y nos debe salir un menú en el que nos debe salir la opción de añadir una nueva. Le damos y añadimos la dirección de la carpeta bin de nuestra instalación de MinGW que es "C:\MinGW\bin".
 
![image](https://user-images.githubusercontent.com/99497523/170401018-8d9cd0d2-731b-47cd-97bf-b09cb87b1db7.png)

Con eso le damos a aceptar guardando los cambios y para probar si hemos hecho la instalación bien abrimos una nueva terminal y pones "gcc --version" y nos debería salir la información del compilador si lo hemos hecho bien.

También nos interesa saber si reconoce el comando make, para ello ponemos "make --version" y si nos sale su información es que está listo para utilizar. Si no tenemos que modificar un archivo dentro de la carpeta bin de MinGW ya el programa make no se llama así en algunas instalaciones. Si nos pasa eso podemos utilizar "mingw32-make" en vez de "make" pero la solucion si quieres poner solo make es ir a la carpeta bin de MinGW y cambiar el nombre del archivo "mingw32-make" a simplemente "make".

Una vez comprobado que funciona correctamente podemos compilar el programa ejecutarlo correctamente. Para compilar el programa vamos a utilizar el makefile por lo tanto entramos en la carpeta de nuestro proyecto en el terminal y con solo poner make nos va a compilar el programa final. (Es normal que el compilador empiece a soltar avisos pero debería compilar al final sin poner ningún error crítico)

![image](https://user-images.githubusercontent.com/99497523/170401860-c3214462-cf6c-4e1b-8463-78d2a88abbde.png)

Si eso fallase tendremos que poner esta serie de comandos en orden:
```
gcc -c main.c
```
```
gcc -c getout.c
```
```
gcc -c pantallas.c
```
```
gcc -c editor.c
```
```
gcc -c historial.c
```
```
gcc -c juego.c
```
```
gcc -o getout main.o getout.o pantallas.o editor.o historial.o juego.o
```

Ahora tenemos el ejecutable getout.exe que es el que tenemos que ejecutar para iniciar el juego.

Un overview de como es el juego empezando por donde lo hemos dejado en el apartado anterior mostrando el menu con las funcionalidades pricipales:

![image](https://user-images.githubusercontent.com/99497523/170397245-be78638d-5c21-4fd5-9321-283c1505202f.png)

Esta es la pantalla de selección de dificultad, otra de las funcionalidades que hemos implementado ya que el trabajo principal no pedía de ello. Esta nos deja elegir el tamaño del mapa que queremos jugar siendo fácil 25x25, medio 50x50 y difícil 100x100. La selección de mapa se hace aleatoriamente. También tenemos el modo personalizado en el cual podremos elegir el nivel que hemos creado en el editor de niveles a través de un menú de selección.

![image](https://user-images.githubusercontent.com/99497523/170397584-bae21abf-9758-42ed-a96b-ff21afa7b723.png)

Cuando hemos elegido un nivel de dificultad nos va a preguntar las coordenadas en las que queremos aparecer, que era un requerimiento del trabajo. Si hemos puesto una coordenada que coincide con una pared nos va a informar de que ese es el caso y que volvamos a introducir otras. En esta pantalla nos informa de la dificultad que hemos escogido y de la dimensión que tiene el mapa para hacernos una idea de las coordenadas que tenemos que poner. También nos informa de los controles que tenemos, podemos utilizar WASD o las flechas de dirección para movernos y R para mostrar las pistas y X para volver al menú principal.

![image](https://user-images.githubusercontent.com/99497523/170397940-ce492a0c-f337-40d6-9d83-d722d654135e.png)

Estas son las pistas que estarán visibles una vez que el usuario presione R y se esconderán cuando el usuario pulse dicha tecla de nuevo. Estas nos indican la localización de la meta pero no nos dicen si ese es el camino a seguir para que haya un poco más de emoción.

![image](https://user-images.githubusercontent.com/99497523/170398135-3d1dc256-f6ec-4bde-86b1-b543e363092b.png)

Cuando completemos un laberinto nos va a mostrar esta pantalla en la que nos pregunta si queremos guardar la partida en el historial. Si le damos a que sí entonces nos lleva a otra pantalla en la que nos hará ingresar nuestro nombre y un apellido y nos devolverá a la pantalla de inicio, si decimos que no entonces sólo hará lo último.

![image](https://user-images.githubusercontent.com/99497523/170398380-440e57e2-1b48-4ce6-9414-a3cd6e38eed6.png)

En la pantalla de editor de niveles nos va a preguntar sobre las dimensiones del laberinto. Si esas dimensiones no están dentro del rango mostrado entonces nos va a informar de ello y nos va a decir que introduzcamos otras dimensiones de nuevo.

![image](https://user-images.githubusercontent.com/99497523/170398551-db309897-169f-422b-9dd9-b3c70f24d955.png)

Una vez dentro del editor de niveles nos vamos a encontrar con otra pantalla en la que en la que nos informa de como movernos por el editor y de las cosas que podemos hacer como poner paredes, poner espacios o definir la meta. También hay otro modo en el que si presionas enter y te mueves el recorrido se vuelve pared una vez que quieras poner la pared que se ha creado entonces hay que darle otra vez a enter y darle a confirmar. Para salir se puede pulsar G y guardar el mapa o pulsar X y salir sin guardar.

## Funciones implementadas y acerca de los ficheros
Ahora dentro del punto de vista del código utilizado para programar el juego:

Hay muchos archivos con código, la motivación detrás de ello es para separar las funciones del programa lo más claramente posible y para mantener la organización dentro de lo que hace cada uno aunque hay que decir que se ha intentado.

Tenemos "main.c" que es el archivo principal que manda ejecutar la función 'getout' que está localizado en "getout.c" que es el que podríamos considerar como el verdadero archivo principal. Este contiene el menú del programa en el que se han utilizado varios 'goto', aunque sea un comando que es preferible no usar dado a lo difícil que es seguir el rastro del programa en este caso simplifica mucho las cosas y por ello su uso.

Dentro del menú nos podemos encontrar que dependiendo de la opción ejecuta diferentes funciones, podemos notar de primeras la funcion 'editor' que en esencia ejecuta el archivo "editor.c" que como su nombre indica es el editor de niveles que nos deja crear niveles personalizados para jugarlos.ç

Tenemos también ¨juego.c" que es el archivo que contiene el juego en sí, este es el que se encarga de leer los ficheros y ponerlos en matrices y de renderizar el mapa del jugador.

"historial.c" es el archivo en el que está la función de guardar la partida en el historial el cual escanea el nombre y apellidos y coge el numero de pasos dados guardándolos en el fichero del historial.

"pantallas.c" es un archivo que sirve para guardar todos los menús y cosas que se tienen que imprimir repetidamente.

Hemos utilizado muchos ficheros para dejar claro para que sirve cada uno. Por ello es por lo que hemos utilizado un makefile ya que cada vez que se quiere probar un cambio no es eficiente poner toda la serie de comandos del apartado anterior por si el comando make no funciona.

En total son 4: getout.h , historial.h , juego.h , pantallas.h

###getout.h
 
```void getout();```Es la funcion principal que contiene el juego completo.

###historial.h

```void verHistorial();```Imprime lo guardado en el fichero "historial.txt".

###juego.h

```
typedef struct 
{
    int x, y;
}dosDatos;
```
Esta es la estructura que hemos utilizado para almacenar dos datos, normalmente se comportan como unas coordenadas pero se puede utilizar en cualquier situación en la que se necesiten dos datos como en la definición de dimensiones de los mapas.

```void Facil(int *exito, int *movimientos);```Inicia el juego en dificultad fácil.

```void Medio(int *exito, int *movimientos);```Inicia el juego en dificultad media.

```void Dificil(int *exito, int *movimientos);```Inicia el juego en dificultad alta.

```void Personalizado(int *exito, int *movimientos);```Inicial el juego con mapas personalizados.

```int juego(FILE *map, char dificultad, int *movimientos);```Es la función que inicia el renderizado el mapa y se encarga del movimiento del jugador detectando si este ha llegado a la meta. 

```dosDatos analizar_posicion_jugador(char mapas[][200][200], dosDatos medidas[], int mapa_jugable);```Escanea la matriz del mapa actual y encuentra la posición del jugador devolviendo las coordenadas correspondientes.

```dosDatos analizar_posicion_salida(char mapas[][200][200], dosDatos medidas[], int mapa_jugable);```Escanea la matriz del mapa actual y encuentra la posición de la salida hasta que esta se convierte en 'x' que es el jugador lo cual hace que el bucle del propio juego termine y empiece el del historial.

```void decidir_posicion(char mapas[][200][200],dosDatos medidas[], int mapa_jugable, char dificultad);```Esta función se encarga de pedir las coordenadas iniciales en las que quiere aparecer el jugador. Se encarga también de detectar si en esa coordenada hay una pared o no. 

```void mov(char mapas[][200][200], dosDatos medidas[], int mapa_jugable, char *pista, int *quit);```Detecta una tecla y actualiza las coordenadas del jugador en la matriz, de esta manera se produce el movimiento en el juego.

```void Pista_meta(char mapas[][200][200], dosDatos medidas[], int mapa_jugable);```Comprueba la posición del jugador y la posición de la meta y las compara dando como resultado (si la opción está activada) dos pistas con relación a la posición relativa de la meta.

```int imprimir_mapa_entero(char mapas[][200][200], dosDatos medidas[], int numero_mapas);```Esta es la función que se ocupa de imprimir el mapa entero, es lo que se ve cuando se quiere escoger un mapa personalizado.

```void imprimir_area(char mapas[][200][200], dosDatos medidas[], int mapa_jugable);```Detecta la posición del jugador e imprime los alrededores del jugador. De esta manera se consigue que el mapa sea más grande que la pantalla.

```void imprimir_lab(char mapa[50][50], dosDatos medidas, dosDatos posicion, char paredes[50][50]);```Es lo que imprime la plantilla del mapa en el modo editor. Esta función también se encarga de actualizar con todos los cambios realizados en el editor como por ejemplo cuando se pone una pared o la meta.

```dosDatos editar_lab(char mapa[50][50], dosDatos medidas, dosDatos posicion, char caso);```Esta es la función que detecta que tecla se ha presionado en el editor y hace los cambios acordes dentro de la matriz para que la función anterior lo pueda imprimir.

```dosDatos mover_cursor(char mapa[50][50], dosDatos medidas, dosDatos posicion, char caso);```Es la que se encarga almacenar las coordenadas del cursor en el editor. Si detecta que el usuario se está intentando salir del mapa este lo devuelve a dentro de la zona permitida.

```char detectar_salida(char mapa[50][50], dosDatos medidas, dosDatos posicion);```Detecta si hay una meta en el mapa del editor además de no dejarte poner más de una meta. Si no hay entonces no deja guardar el mapa. 

```char guardar();```Pregunta al usuario si quiere guardar el mapa y si es así guarda las dimensiones del mapa junto a este en el fichero.

```char salida();```Pregunta al usuario si de verdad quiere salir del editor sin guardar. Si es así entonces devuelve al usuario a la pantalla de inicio.

```void editor();```Función que utiliza todas las anteriores hasta que se sale o se guarda el mapa que se está editando.

```void guardar_numero_pasos(int *num_pasos);```Abre fichero y almacena pasos utilizados además de un nombre y un apellido como usuario.

###pantallas.h

Todas las funciones de "pantallas.h" tienen nombres que explican lo que son.

## Miscelánea

Hay bastantes cosas escondidas que utilizan todas las funciones random que hay en el código. Queda a discreción del jugador intentar descubrirlas todas por prueba o error o bien leyendo todo el código :).