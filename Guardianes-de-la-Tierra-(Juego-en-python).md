# Tema:

Guardianes de la Tierra es un juego de la clase Shoot 'em up (mátalos a tiros), aquí estarás en la piel de Juan Pérez, el primer capitán ecuatoriano de las Fuerzas Aéreo- Espaciales del Ecuador en su viaje por la galaxia. En el camino encontrara unos ovnis invasores que trataran de destruirlo, tu misión, sobrevivir la mayor cantidad de tiempo posible.
# Objetivos:
## Especifico
* Programar un videojuego usando el lenguaje Python 
## Generales
* Usar las funciones de la biblioteca de pilas engine para programar el videojuego
* Utilizar los aprendizajes obtenidos durante el semestre en programación para la creación de un videojuego

# Marco Teórico 
Pilas engine es el motor con el que se trabajó, este está dirigido especialmente a personas que están empezando en programación, puesto que los videojuegos son grandes ejemplos de programación dado que presentan muchos de los temas vistos en clase. 

Python es un lenguaje de programación poderoso y fácil de aprender. Cuenta con estructuras de datos eficientes y de alto nivel y un enfoque simple pero efectivo a la programación orientada a objetos. 

Los juegos Shoot ’em up presentan una gran forma de aprendizaje de programación, ya que Los son juegos que se desarrollan normalmente vertical u horizontalmente en la pantalla, y los jugadores deben usar armas con determinado radio de acción. El avatar del jugador es típicamente un vehículo que se encuentra bajo constante ataque. Por lo tanto, el objetivo del jugador es disparar lo más rápidamente posible a todo lo que se mueva o lo amenace. En algunos juegos, el personaje del jugador puede soportar algún daño; en otros, un único blanco sobre este provoca su destrucción.  Las principales habilidades requeridas en un shoot 'em up son las capacidades de reacción rápida y de memorizar los patrones de ataque enemigo. Algunos juegos presentan cantidades enormes de proyectiles enemigos, y el jugador debe memorizar sus patrones de una a otra partida si quiere sobrevivir.  Los shoot 'em up son uno de los géneros de videojuegos en los que el ritmo de desarrollo de la acción es más acelerado. Todo esto provoca que se deba crear una gran cantidad de funciones y clases para que todo pueda existir. Una deficiencia para aprender a programar física en videojuegos es que los shoot 'em up raramente usan física real. Los personajes pueden cambiar de dirección instantáneamente, sin inercia, y los proyectiles se mueven en líneas rectas y a velocidades constantes.
# Desarrollo de la Propuesta
Todo el juego está desarrollado en un solo documento llamado juego.py. Dentro del mismo existen diferentes funciones que harán que el juego funcione.
## Entrada
Primero se comienza importando la biblioteca de pilas engine. Luego se procede a hacer la primera función que aparecerá en pantalla, la del menú en ella se colocan las opciones del menú:
* Iniciar Juego
* Instrucciones
* Opciones
* Salir
Cada opción del menú está conectada con una función o método dentro del código que explicare más adelante. Aquí también se cargará la escena Normal() que está en blanco a la cual se le cargará un fondo (Galaxia); esto sirve para cada vez que vuelva a menú no se sobrecargue todo sobre la escena anterior. Añadido a esto también existe el título de juego que es una variable de tipo actor con texto.
## Iniciar juego
Una vez se selecciona la opción iniciar juego, esta se conectará a la función iniciar_juego() la cual posee todo el código para empezar a jugar.

Lo primero que consta aquí es un cambio de escena para no montarse a la del menú, además de eso consta con un fondo propio que es Galaxia. Después de esto vienen declaradas las variables que se van a usar:
* nave
* disparo_de_nave
* puntos
* fin_juego
nave será nuestro personaje controlable por lo cual se lo creará como un actor con el script de Nave, al cual le enseñaremos a ser controlado por medio del teclado, a disparar por medio de una tecla específica y a explotar. disparo_de_nave será un actor cuyo script es el de la munición de la nave en este caso misiles. También estos puntos será la variable donde se guardarán los puntos ganados por derrotar enemigos. Por último, tenemos fin_juego esta es una variable booleana que nos ayudara a determinar cuándo se ha terminado el juego.

Dentro de iniciar_juego() existen otros métodos que sirven para que el juego funcione estos son:
* crear_ovni()
Esta función creara un objeto actor de script ovni que podrá moverse horizontalmente por toda la pantalla, disparara contra nosotros y explotara cuando sea alcanzado por uno de nuestros misiles. El patrón de movimiento es: centro, izquierdo, centro, derecho. Este se estará creando cada vez que sea destruido. Aumenta la variable puntos en 50 cada vez que es destruido.
* crear_enemigo()
Este método nos crea los asteroides, estos no disparan solo se crean automáticamente en cualquier punto del mapa, pueden ser destruidos con los misiles, explotaran y dan 5 puntos si son destruidos.
* destruir(disparo, enem) y destruir_ovni(misil, ovni)
Estas dos funciones sirven para cuando un misil nuestro impacte a alguno de los enemigos en pantalla estos se eliminen de la pantalla y aumenten el acumulador de puntos
* perder(nav, ene)
El método tiene la función de eleminiar de pantalla a nuestra nave cuando sea impactada por el enemigo, sea por contacto con él o con sus disparos. También retorna un true a la variable fin_juego para decir que el juego ha terminado. De esta forma se crea un botón para regresar al menú principal.

Al final de inicio_juego están puestas todas las posibles colisiones, desde nosotros contra el enemigo, el enemigo contra nuestros disparos, nosotros contra los disparos del enemigo, etc.
## Instrucciones
Aquí se detallarán las instrucciones para aprender a jugar.

Empieza como todas las opciones del menú cambiando la escena y cargando un nuevo fondo. Después se cargan los textos e imágenes que aparecerán en pantalla, esto se hace con variables que serán actores de texto o scripts dependiendo de su función. Ya al finalizar la función presenta un botón para regresar conectado al menú principal.
## Opciones de juego
Este método contiene la opción de reproducir o detener la música dentro del juego. Para ello se crea un objeto música de tipo sonido que contendrá la música cargada desde la carpeta data del juego. Aquí se presentan dos botones uno para reproducir la música y otro para detenerla. El primero está conectado a una función que reproduce la música cargada indefinidamente, y el segundo se conecta a la función parar_musica() que detendrá la reproducción del sonido cargado. Al igual que el resto también presenta un botón de regreso al menú, una carga de escena y un fondo.
## Salida 
El ultimo de las opciones del menú es el de salida en este método se encuentra una única función pilas.terminar() esta cerrara y terminara con todas las tareas generadas por el programa.

# Manual de funcionamiento
El juego empieza cargando el menú principal del juego, aquí podrás encontrar el título del juego y cuatro opciones:
* Iniciar Juego
* Instrucciones
* Opciones
* Salir
Iniciar juego arrancara el juego para que empieces a jugar, Instrucciones presenta un texto con las reglas básicas del juego además de los controles, en Opciones podrás encontrar dos botones para reproducir o detener la música del juego y Salir es para terminar el juego y cerrar todo. 
## El juego
Guardianes de la Tierra es un juego de disparos en 2 dimensiones, controlas una nave espacial usando las flechas de dirección y disparas con la barra espaciadora. Solo constas de una sola vida si chocas contra un enemigo o te golpea una bala pierdes y vuelves a empezar.

Existen dos tipos de enemigos los asteroides que los encontraras aleatoriamente por tu camino en la galaxia, estos no te dispararan, pero si dejas que se acumulen pueden golpearte y destruir tu nave. Puedes destruirlos con un disparo tuyo esto te dará 5 puntos por cada asteroide destruido.

El enemigo más difícil son los ovnis estos están hasta arriba del mapa se mueven por el mapa y disparan contra ti, si te dan te destruyen. Es más difícil impactarles con uno de tus misiles, pero si lo logras te recompensan con 50 puntos.

El juego presenta un único nivel en el cual tendrás que sobrevivir intentando llevar el mayor puntaje posible. La pantalla se moverá de arriba hacia abajo y tus enemigos intentaran destruirte un único disparo es necesario para acabar contigo. Si te dan pierdes tu contador volverá a 0 y tendrás que empezar, el juego está diseñado para que intentes obtener cada vez mayor puntaje, intentando aprenderte el patrón de movimiento del ovni y darle a través del obstáculo de asteroides.
# Conclusiones
El desarrollar un juego me permite aprender más acerca de los temas vistos en clases de fundamentos de la programación, utilizándolos de forma práctica para el funcionamiento de todo el juego. Además, con el uso de la biblioteca de pilas engine, me ha obligado a consultar y aprender nuevas cosas sobre los paradigmas de la programación y adentrarme más al lenguaje de Python.
# Anexos
 
![Menú del juego](https://github.com/jonarosero/fp_2017_utpl/blob/master/Imagenes_Juego/20370623_1452666864779952_392584046_n.png)

![El juego ](https://github.com/jonarosero/fp_2017_utpl/blob/master/Imagenes_Juego/20370882_1452668638113108_1261721370_n.png)

![Fin del juego](https://github.com/jonarosero/fp_2017_utpl/blob/master/Imagenes_Juego/20403436_1452668788113093_650416517_n.png)

![Menú de opciones](https://github.com/jonarosero/fp_2017_utpl/blob/master/Imagenes_Juego/20292396_1452669018113070_1022542091_n.png)

![Instrucciones del juego](https://github.com/jonarosero/fp_2017_utpl/blob/master/Imagenes_Juego/20370959_1452668891446416_1781552149_n.png)