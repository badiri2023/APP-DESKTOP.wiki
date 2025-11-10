Para el proyecto se ha seleccionado la tipografía de Type 8 bit operator, con la paleta de colores de blanco negro y gris. se ha seleccionado dicha paleta y tipografía con el objetivo de tener un diseño simple y atractivo, apelando a la nostalgia debido a que es el clásico videojuego Pong.
La vista de móvil tendrá 5 vistas:

#Vistas

### Vista 1(Login)

La primera vista será para la introducción de credenciales y la cara de la aplicación en si misma, donde al iniciar tenemos el nombre de la aplicación con  tipografía 8 bit operator de forma centralizada, debajo de ello de forma ordenado verticalmente y centrado, dos input para introducir la IP del servidor que estará puesto estáticamente y el nombre del jugador, una vez introducidos tenemos el botón para aceptar, en caso de que se ha introducido de forma errónea, esta mostrará un mensaje de error de conexión o nombre ya existente, y en caso contrario este procederá con la siguiente vista.

### Vista 2 (Lobby Players)

La segunda vista será para la lista de espera para los jugadores, la cual constará de una vita partida en dos dividida por una franja divisoria blanca, en la que en el lateral izquierdo aparecerá el listado de jugadores disponibles escritos con la tipografía seleccionada y en color blanco con fondo blanco, y en la posición derecha los datos del jugador en la parte superior, si esta disponible para jugar o ya se encuentra en partida y en la parte inferior botones con rebordes blancos y contraste gris para enviar invitación para jugar, y en caso de que un jugador nos envíe solicitud para jugar, en vez de aparecer el botón para enviar invitación aparecerán dos botones con la función de aceptar o declinar. En caso de aceptar, este pasará a la siguiente vista.

### Vista 3 (Loading View)

La tercera vista será una simple pantalla de carga, donde nos mostrará un texto de carga y una barra con con contraste gris que irá progresando mientras prepara la los datos de la partida y una vez completada la carga pasaremos a la siguiente vista.

### Vista 4 (Game)
Interfaz interactiva que determina aleatoriamente qué jugador inicia la partida. Incluye una ruleta animada con los nombres de ambos jugadores y efectos visuales durante el giro. El resultado define el turno inicial del juego.

Pantalla principal del Pong donde se desarrolla la partida. Muestra el campo de juego con las palas, la pelota y el marcador actualizado en tiempo real. Los controles permiten mover la pala hacia arriba y abajo mediante teclado.

### Vista 5 (Game Over)
Pantalla final que muestra el resultado de la partida (ganador, perdedor o empate) junto con el marcador definitivo. Ofrece opciones para solicitar revancha contra el mismo oponente o volver al lobby principal de jugadores.