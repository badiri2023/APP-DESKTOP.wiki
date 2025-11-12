# Diagrama de Secuencia - Sistema de Juego Multijugador

## Tabla de Vistas y Funcionalidades

| Vista | Funcionalidad Principal | Eventos Clave |
|-------|------------------------|---------------|
| **Conexión y Autenticación** | Establecer conexión inicial con el servidor | `connect_request`, `connection_response` |
| **Selección de Oponente** | Elegir y desafiar a otro jugador | `players_list`, `player_selected`, `challenge_request`, `challenge_response` |
| **Pantalla de Carga** | Mostrar progreso de carga del juego | `loading_start`, `loading_update`, `loading_complete` |
| **Ruleta Inicial** | Determinar qué jugador comienza | `roulette_start`, `roulette_result` |
| **Juego Principal** | Desarrollar la partida | `match_start`, `player_move`, `game_state_update` |
| **Fin de Partida** | Mostrar resultados finales | `match_end` |

## Secuencia Detallada

### 1. Conexión y Autenticación
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    ClienteA->>Servidor: connect_request { server_url, user_name }
    Servidor-->>ClienteA: connection_response { accepted: true/false, error_message }
```

### 1. Conexión y Autenticación
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    Servidor-->>ClienteA: players_list { [user_name, available: boolean] }
    Servidor-->>ClienteB: players_list
    ClienteA->>Servidor: player_selected { target_user_name }
    Servidor-->>ClienteA: player_info { user_name, available }
    ClienteA->>Servidor: challenge_request { target_user_name }
    Servidor-->>ClienteB: challenge_received { from_user_name }
    ClienteB->>Servidor: challenge_response { accepted: true/false }
    Servidor-->>ClienteA: challenge_result { accepted: true/false }
```

### 1. Conexión y Autenticación
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    Servidor-->>ClienteA: loading_start { progress: 0% }
    Servidor-->>ClienteB: loading_start
    Servidor-->>ClienteA: loading_update { progress: 50% }
    Servidor-->>ClienteB: loading_update
    Servidor-->>ClienteA: loading_complete
    Servidor-->>ClienteB: loading_complete
```

### 1. Conexión y Autenticación
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    Servidor-->>ClienteA: game_ready
    Servidor-->>ClienteB: game_ready
    Servidor-->>ClienteA: roulette_start
    Servidor-->>ClienteB: roulette_start
    Servidor-->>ClienteA: roulette_result { starting_player }
    Servidor-->>ClienteB: roulette_result
```

### 1. Conexión y Autenticación
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    Servidor-->>ClienteA: match_start { scores, timer, ball_position }
    Servidor-->>ClienteB: match_start
    ClienteA->>Servidor: player_move { direction }
    Servidor-->>ClienteB: game_state_update
    Servidor-->>ClienteA: game_state_update
```

### 1. Conexión y Autenticación
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    Servidor-->>ClienteA: match_end { winner, final_score, time_remaining }
    Servidor-->>ClienteB: match_end
```

## Resumen de Estados

| Estado | Descripción | Transición |
|--------|-------------|------------|
| **Conectado** | Cliente autenticado en el servidor | → Selección de oponente |
| **Buscando Oponente** | Visualizando lista de jugadores disponibles | → Enviando desafío |
| **Esperando Respuesta** | Desafío enviado, esperando confirmación | → Aceptado/Rechazado |
| **Cargando Partida** | Descargando recursos del juego | → Juego listo |
| **Ruleta Activa** | Determinando jugador inicial | → Inicio de partida |
| **Partida en Curso** | Juego activo con intercambio de movimientos | → Fin de partida |
| **Partida Finalizada** | Mostrando resultados | → Volver al menú principal |