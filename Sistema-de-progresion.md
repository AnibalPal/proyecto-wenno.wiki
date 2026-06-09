## PlayerData
Esta clase contiene un diccionario con toda la información necesaria para que el jugador avance por el videojuego. Tambien se encarga del guardado y cargado de la partida.

Dado que las señales de esta clase se pueden utilizar en cualquier lado anotare acá donde y como se estan utilizando actualmente:
- `s_update_player_status`:
    - Conectada en la misma `PlayerData` para actualizar el diccionario correspondiente.
    - Emitida en `StageManager` cuando cambia una cámara para registrar la posición actual del jugador.
- `s_update_map_progression`:
    - Conectada en la misma `PlayerData` para actualizar el diccionario correspondiente.
    - Conectada en `MapManager` para actualizar la interfaz de usuario del jugador.
    - Emitida en `StageManager` cuando cambia una cámara para registrar la posición actual del jugador y actualizar el mapa correspondiente.


## Progresión del jugador
En este objeto se muestran cosas como el dinero del jugador, su salud máxima, mejoras, etc. 
Esta información se debe actualizar utilizando la señal `s_update_player_status`, emitiéndola donde sea requerido, en general el jugador siempre será el que emita esta señal pero puede haber instancias donde no sea el caso.


## Progresion de mapas
Los niveles se dividen en 2, se llama `stage` al nivel completo y `chamber` a una cámara dentro del nivel (un Map Node).
El objeto muestra que niveles han sido desbloqueados y que lugares ha visitado el jugador dentro de estos, tiene la siguiente estructura:

```
"stage_id": {
		"selectable": false, # si el mapa se puede seleccionar desde el selector de mapas
		"clear": false, # si ya se derroto al jefe del nivel,
		"chamber_id":{ 
                    "visited":true, # Si ya se visito esta cámara (si se muestra el Map Node o no)
                    "walls":{ # Que murallas están abiertas en el map node correspondiente a este chamber
                        "down":false,
                        "left":false,
                        "right":true,
                        "up":false
                }}
}
```

Para actualizar este diccionario se utiliza la señal `s_update_map_progression`. Esta señal esta conectada en 2 partes, una para actualizar el JSON, y una segunda para actualizar la interfaz de usuario.