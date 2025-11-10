sequenceDiagram
    participant ClienteA
    participant Servidor
    participant ClienteB

    %% Conexión y Autenticación
    ClienteA->>Servidor: connect_request { server_url, user_name }
    Servidor-->>ClienteA: connection_response { accepted: true/false, error_message }
    
    %% Vista de Selección de Oponente
    Servidor-->>ClienteA: players_list { [user_name, available: boolean] }
    Servidor-->>ClienteB: players_list
    
    ClienteA->>Servidor: player_selected { target_user_name }
    Servidor-->>ClienteA: player_info { user_name, available }
    
    ClienteA->>Servidor: challenge_request { target_user_name }
    Servidor-->>ClienteB: challenge_received { from_user_name }
    
    ClienteB->>Servidor: challenge_response { accepted: true/false }
    Servidor-->>ClienteA: challenge_result { accepted: true/false }

    %% Vista de Carga
    Servidor-->>ClienteA: loading_start { progress: 0% }
    Servidor-->>ClienteB: loading_start
    Servidor-->>ClienteA: loading_update { progress: 50% }
    Servidor-->>ClienteB: loading_update
    Servidor-->>ClienteA: loading_complete
    Servidor-->>ClienteB: loading_complete

    %% Vista de Juego con Ruleta
    Servidor-->>ClienteA: game_ready
    Servidor-->>ClienteB: game_ready
    Servidor-->>ClienteA: roulette_start
    Servidor-->>ClienteB: roulette_start
    Servidor-->>ClienteA: roulette_result { starting_player }
    Servidor-->>ClienteB: roulette_result

    %% Vista de Juego Principal
    Servidor-->>ClienteA: match_start { scores, timer, ball_position }
    Servidor-->>ClienteB: match_start
    
    ClienteA->>Servidor: player_move { direction }
    Servidor-->>ClienteB: game_state_update
    Servidor-->>ClienteA: game_state_update

    %% Fin de Partida
    Servidor-->>ClienteA: match_end { winner, final_score, time_remaining }
    Servidor-->>ClienteB: match_end

<img width="4000" height="3000" alt="diagrama2" src="https://github.com/user-attachments/assets/5f8c91cf-b73c-4f6d-bdb4-05d8b3cbae01" />