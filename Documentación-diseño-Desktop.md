Para el proyecto se ha seleccionado la tipografía de bruno ace regular, con la paleta de colores de blanco negro y gris. se ha seleccionado dicha paleta y tipografía con el objetivo de tener un diseño simple y atractivo, apelando a la nostalgia.
La vista de móvil tendrá 5 vistas:

### Vista 1(Login)

La primera vista será para la introducción de credenciales y la cara de la aplicación en si misma, donde al iniciar tenemos el nombre de la aplicación con  tipografía bruno ace regular de forma centralizada, debajo de ello de forma ordenado verticalmente y centrado, dos input para introducir la IP del servidor que estará puesto estáticamente y el nombre del jugador, una vez introducidos tenemos el botón para aceptar, en caso de que se ha introducido de forma errónea, esta mostrará un mensaje de error de conexión o nombre ya existente, y en caso contrario este procederá con la siguiente vista.

### Vista 2 (Lobby Players)

La segunda vista será para la lista de espera para los jugadores, la cual constará de una vita partida en dos dividida por una franja divisoria blanca, en la que en el lateral izquierdo aparecerá el listado de jugadores disponibles escritos con la tipografía seleccionada y en color blanco con fondo blanco, y en la posición derecha los datos del jugador en la parte superior, si esta disponible para jugar o ya se encuentra en partida y en la parte inferior botones con rebordes blancos y contraste gris para enviar invitación para jugar, y en caso de que un jugador nos envíe solicitud para jugar, en vez de aparecer el botón para enviar invitación aparecerán dos botones con la función de aceptar o declinar. En caso de aceptar, este pasará a la siguiente vista.

### Vista 3 (Loading View)

La tercera vista será una simple pantalla de carga, donde nos mostrará un texto de carga y una barra con con contraste gris que irá progresando mientras prepara la los datos de la partida y una vez completada la carga pasaremos a la siguiente vista.

### Vista 4 (Game)

La cuarta vista será el preludio del juego, donde nos mostrará el campo de juego delimitado con una franja blanca con perímetro rectangular con los laterales menores con dos espacios vacíos que harán la función de porterías, el cual tendremos dos rectángulos mas pequeños que harán la función de jugador. En la parte superior, y de forma centrada, fuera del campo de juego, se mostrará un panel de puntuación inicial de "0 : 0" . En la parte central del campo se mostrará una ruleta que nos hará la función de seleccionar quien será asignado como el jugador 1, una vez elegido se remplazará la ruleta por la pelota en la parte central y esta se dirigirá hacia el jugador 1. Una vez alcanzara la puntuación de 5 puntos uno de los jugadores, esta pasará a al vista final.

### Vista 5 (Game Over)

La quinta vista será la pantalla de Game Over, donde nos mostrará el nombre del jugador ganador y dos botones para enviar solicitud de revancha o  de volver a la segunda vista para seleccionar nuevo jugador, en caso de que uno de los jugadores decida volver sin proponer revancha, se deshabilitará el botón de revancha quedando solo el botón de volver.


<img width="722" height="686" alt="image" src="https://github.com/user-attachments/assets/f98282cd-a6e4-4df0-b22e-ae1ab48775d3" />
