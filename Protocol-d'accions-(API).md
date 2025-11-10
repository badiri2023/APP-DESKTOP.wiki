sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB
    participant Raspberry

    %% Autenticación
    ClienteA->>Servidor: login_request { username, password }
    Servidor-->>ClienteA: login_response { success, user_id }

    %% Lobby y Lista de Jugadores
    ClienteA->>Servidor: get_players_list
    Servidor-->>ClienteA: players_list { [player_id, name, status] }
    Servidor-->>ClienteB: players_list

    %% Desafío entre Jugadores
    ClienteA->>Servidor: challenge_request { target_player_id }
    Servidor-->>ClienteB: challenge_received { from_player_id }
    ClienteB->>Servidor: challenge_response { accepted: true }
    Servidor-->>ClienteA: challenge_response { accepted: true }

    %% Preparación de Partida
    Servidor-->>ClienteA: loading_state { match_id, opponent_info }
    Servidor-->>ClienteB: loading_state
    Servidor-->>Raspberry: loading_state

    %% Selección de Turno
    Servidor-->>ClienteA: start_turn_selection
    ClienteA->>Servidor: spin_request
    Servidor-->>ClienteA: spin_result { starting_player_id }
    Servidor-->>ClienteB: spin_result
    Servidor-->>Raspberry: spin_result

    %% Inicio de Partida
    Servidor-->>ClienteA: match_starting { countdown: 3 }
    Servidor-->>ClienteB: match_starting
    Servidor-->>Raspberry: match_starting

    %% Juego en Tiempo Real
    Servidor-->>ClienteA: game_state { positions, scores }
    ClienteA->>Servidor: player_move { direction }
    Servidor-->>ClienteB: game_state
    Servidor-->>Raspberry: game_state

    %% Fin de Partida
    Servidor-->>ClienteA: match_end { winner_id, score }
    Servidor-->>ClienteB: match_end
    Servidor-->>Raspberry: match_end