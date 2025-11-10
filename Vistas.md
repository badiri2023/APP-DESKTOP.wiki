Para el proyecto entero se ha seleccionado la tipografia de Type 8 bit operator con una paleta de colores de blanco, negro y gris para darle una ambientacion retro a la apariencia del juego.

# Vistas:
Las vistas consisten en un total de 6, que son las siguientes:

### Vista de Credenciales (Login)
Pantalla inicial de autenticación donde los usuarios introducen nombre de usuario. La IP del servidor ya esta puesta estaticamente. Diseño retro con campos de texto y botón de login. Maneja los estados de conexión y muestra mensajes de error cuando las credenciales son incorrectas.

### Vista de Jugadores Disponibles (Lobby)
Muestra la lista de jugadores conectados al sistema con su estado actual (disponible o en partida). Permite enviar desafíos a otros jugadores y recibir notificaciones de desafíos entrantes.

### Vista de Carga
Pantalla de transición que se muestra cuando un desafío ha sido aceptado. Presenta una animación de carga mientras el servidor prepara la partida, junto con información del oponente y el identificador de match.

### Vista de Ruleta
Interfaz interactiva que determina aleatoriamente qué jugador inicia la partida. Incluye una ruleta animada con los nombres de ambos jugadores y efectos visuales durante el giro. El resultado define el turno inicial del juego.

### Vista de Juego
Pantalla principal del Pong donde se desarrolla la partida. Muestra el campo de juego con las palas, la pelota y el marcador actualizado en tiempo real. Los controles permiten mover la pala hacia arriba y abajo mediante teclado.

### Vista de Fin de Partida
Pantalla final que muestra el resultado de la partida (ganador, perdedor o empate) junto con el marcador definitivo. Ofrece opciones para solicitar revancha contra el mismo oponente o volver al lobby principal de jugadores.