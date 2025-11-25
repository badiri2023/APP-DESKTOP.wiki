# Diagrama de Secuencia - Sistema de Juego Multijugador PONG

## Tabla de Vistas y Funcionalidades

| Vista                 | Funcionalidad Principal                 | Eventos Clave                                              |
|----------------------|------------------------------------------|-------------------------------------------------------------|
| **ViewLogin**        | Conexión y registro en el servidor       | `NICKNAME:`, `ACCEPTED` / `REJECTED`                       |
| **ViewOpponentSelection** | Elegir y desafiar a otro jugador   | `getPlayers`, `challenge`, `challenge_received`, `challenge_response` |
| **ViewLoading**      | Transición y mensajes de inicio          | `game_start`, `text (Starts Player)`, `countdown`          |
| **ViewGame**         | Juego principal con física en tiempo real | `game_state`, `move`, `countdown`, `game_over`             |
| **ViewGameOver**     | Resultados finales y opciones            | `game_over`, `rematch`                                     |

---

# Secuencia Detallada

## 1. Conexión y Registro (ViewLogin)

```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor
    Cliente->>Servidor: NICKNAME:nombre_jugador
    Servidor-->>Cliente: ACCEPTED
    Servidor-->>Cliente: {"type":"welcome","message":"..."}
    Cliente->>Servidor: {"type":"getPlayers"}
    Servidor-->>Cliente: {"type":"playersList","list":["player1","player2"]}
```
2. Selección de Oponente (ViewOpponentSelection)
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    ClienteA->>Servidor: {"type":"getPlayers"}
    Servidor-->>ClienteA: {"type":"playersList","list":["ClienteB","otros"]}
    ClienteA->>Servidor: {"type":"challenge","to":"ClienteB","from":"ClienteA"}
    Servidor-->>ClienteB: {"type":"challenge_received","from":"ClienteA"}
    ClienteB->>Servidor: {"type":"challenge_response","to":"ClienteA","accepted":true}
    Servidor-->>ClienteA: {"type":"game_start","opponent":"ClienteB","role":"p1"}
    Servidor-->>ClienteB: {"type":"game_start","opponent":"ClienteA","role":"p2"}
```
3. Pantalla de Carga (ViewLoading)
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    Servidor-->>ClienteA: {"type":"choosing_starter"}
    Servidor-->>ClienteB: {"type":"choosing_starter"}
    Servidor-->>ClienteA: {"type":"text","message":"Starts Player\nClienteB","ttl_ms":2000}
    Servidor-->>ClienteB: {"type":"text","message":"Starts Player\nClienteB","ttl_ms":2000}
    Servidor-->>ClienteA: {"type":"countdown","value":"3"}
    Servidor-->>ClienteB: {"type":"countdown","value":"3"}
    Servidor-->>ClienteA: {"type":"countdown","value":"2"}
    Servidor-->>ClienteB: {"type":"countdown","value":"2"}
    Servidor-->>ClienteA: {"type":"countdown","value":"1"}
    Servidor-->>ClienteB: {"type":"countdown","value":"1"}
    Servidor-->>ClienteA: {"type":"countdown","value":"GO!"}
    Servidor-->>ClienteB: {"type":"countdown","value":"GO!"}
```
4. Juego Principal (ViewGame)
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    ClienteA->>Servidor: {"type":"move","y_pos":0.75}
    Servidor->>GameSession: processMove(ClienteA, 0.75)
    GameSession->>Servidor: broadcast(game_state)
    Servidor-->>ClienteA: {"type":"game_state","p1_y":0.75,"p2_y":0.5,"ball_x":0.5,"ball_y":0.5,"score1":0,"score2":0}
    Servidor-->>ClienteB: {"type":"game_state","p1_y":0.75,"p2_y":0.5,"ball_x":0.5,"ball_y":0.5,"score1":0,"score2":0}
    Note over GameSession: Física del juego (60 FPS)
    GameSession->>Servidor: broadcast(game_state) cada 16ms
```
5. Fin de Partida (ViewGameOver)
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    GameSession->>Servidor: game_over (WINNING_SCORE alcanzado)
    Servidor-->>ClienteA: {"type":"game_over","winner":"ClienteA","score1":5,"score2":3}
    Servidor-->>ClienteB: {"type":"game_over","winner":"ClienteA","score1":5,"score2":3}
    ClienteA->>Servidor: {"type":"rematchRequest"} (opcional)
    ClienteB->>Servidor: {"type":"rematchResponse","accepted":true} (opcional)
```
6. Desconexión Durante Partida
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    Note over ClienteB: Desconexión de red
    Servidor->>GameSession: stopGame(ClienteB)
    GameSession->>Servidor: cleanup
    Servidor-->>ClienteA: {"type":"player_disconnected","disconnected_player":"ClienteB","message":"..."}
```
## Resumen de Estados del Cliente

| Estado             | Vista                 | Descripción                        | Transición           |
|--------------------|-----------------------|------------------------------------|----------------------|
| Conectando         | ViewLogin             | Estableciendo conexión WebSocket   | → Registrado         |
| Registrado         | ViewOpponentSelection | Nickname aceptado, viendo jugadores | → Desafiando         |
| Desafiando         | ViewOpponentSelection | Invitación enviada a oponente      | → Aceptado/Rechazado |
| Cargando           | ViewLoading           | Transición a partida, inicio       | → Juego Listo        |
| En Partida         | ViewGame              | Juego activo                       | → Partida Terminada  |
| Partida Terminada  | ViewGameOver          | Resultados finales                 | → Volver a Lobby     |

Mensajes Clave del Servidor
Mensajes de Control
```json
{"type":"game_start","opponent":"nombre","role":"p1/p2"}
{"type":"choosing_starter"}
{"type":"text","message":"Starts Player\nX","ttl_ms":2000}
{"type":"countdown","value":"3/2/1/GO!"}
```
Mensajes de Juego
```json
{"type":"game_state","p1_y":0.5,"p2_y":0.5,"ball_x":0.5,"ball_y":0.5,"score1":0,"score2":0}
{"type":"game_over","winner":"nombre","score1":5,"score2":3}
```
Mensajes de Sistema
```json
{"type":"player_disconnected","disconnected_player":"nombre","message":"..."}
{"type":"challenge_received","from":"nombre"}
{"type":"challenge_declined","from":"nombre"}
```
Flujo de Movimiento en Tiempo Real
```mermaid
sequenceDiagram
    participant Teclado
    participant Cliente
    participant Servidor
    Teclado->>Cliente: KeyPress(UP/DOWN)
    Cliente->>Servidor: {"type":"move","y_pos":0.65}
    Servidor->>GameSession: Actualizar posición paleta
    GameSession->>Servidor: broadcast(game_state)
    Servidor-->>Cliente: {"type":"game_state","p1_y":0.65,...}
    Servidor-->>Oponente: {"type":"game_state","p1_y":0.65,...}
```