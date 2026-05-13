## Hitboxes y hurtboxes

### Clases
Las hitboxes mantienen el siguiente esquema de clases:

```mermaid
classDiagram
    class Area2D {
        <>
    }
    class Box {
        +func disable()
        +func enable()
    }
    class PlayerHitbox {
        +func get_damage()
        +editor_func _ready()
        +editor_func _process()
        +var collision_color
        +var damage
    }
    class PlayerHurtbox {
        +editor_func _process()
        +var collision_color
    }
    class EnemyHitbox {
        +func get_damage()
        +editor_func _ready()
        +editor_func _process()
        +var collision_color
        +var damage
    }
    class EnemyHurtbox {
        +editor_func _process()
        +var collision_color
    }
    Area2D <|-- Box
    Box <|-- PlayerHitbox
    Box <|-- PlayerHurtbox
    Box <|-- EnemyHitbox
    Box <|-- EnemyHurtbox
```

### Escenas relacionadas

Todas las colisiones utilizadas ya sea por el jugador o por un enemigo deben ser de la escena o PlayerHitbox / PlayerHurtbox o EnemyHitbox / EnemyHurtbox. En general cumplen la misma funcionalidad, siendo la única diferencia a que capas corresponden.

- PlayerHitbox: Area2D que esta en la capa 3 (player_hitbox) y su máscara en la capa 5 (enemy_hurtbox) y 6 (enemy_hitbox)
- PlayerHurtbox: Area2D que esta en la capa 4 (player_hurtbox) y su máscara en la capa 6 (enemy_hitbox)
- EnemyHitbox: Area2D que esta en la capa 6 (enemy_hitbox) y su máscara en la capa 3 (player_hitbox) y 4 (player_hurtbox)
- EnemyHurtbox: Area2D que esta en la capa 5 (enemy_hurtbox) y su máscara en la capa 3 (player_hitbox)

## Interacciones

Cuando alguna de las areas tipo Box colisionan ocurre un evento. Llamamos a estos eventos CombatEvent, estos son delegados a la clase CombatManager que se encarga de determinar que eventos ocurren en caso de que ocurran múltiples interacciones en un frame. A continuación se muestra que colisiones causan ciertos eventos:

```mermaid
flowchart LR
    PlayerHitbox/EnemyHitbox <--> PlayerHurtbox/EnemyHurtbox
    PlayerHurtbox/EnemyHurtbox -- emite --> DAMAGE["CombatEvent type DAMAGE"]
```

```mermaid
flowchart LR
    PlayerHitbox <--> EnemyHitbox
    EnemyHitbox -- emite --> CLASH["CombatEvent type CLASH"]
```

NOTA: las interacciones siempre son emitidas por el jugador

### CombatEvent

Esta clase contiene la información necesaria de un evento para saber como resolverlo. Se encuentra dentro del archivo ```combat_manager.gd```

### CombatManager

Clase global encargada de la resolución de eventos de combate en un frame. Cuando ocurre un evento, se carga en el ```CombatManager```, luego este los resuelve al final de la función ```physics_process```. De momento la logica de resolución es: por cada par de entidades interactuando, si hay un clash ejecuta solo ese y descarta las demás. Por ejemplo: si en un frame el jugador golpea la hitbox y hurtbox de un enemigo y a su vez el enemigo golpea la hurtbox del jugador (este caso suele ocurrir cuando el jugador y el enemigo golpean al mismo tiempo), normalmente el jugador y el enemigo deberían salir lastimados, pero como clash tiene prioridad (```PlayerHitbox``` choca con ```EnemyHitbox```) solo se activa el clash y el jugador y enemigo quedan intactos.

Por último, ```CombatManager``` también se encarga de hacer efectiva la colisión, esto es ejecutar los efectos respectivos de cada colisión. Por ejemplo si un jugador efectivamente golpea a un enemigo, ```CombatManager``` ejecuta la función ```on_hit``` del jugador y la funcion ```on_damaged``` del enemigo.  

Cada entidad que interactúe en el sistema de colisiones debe tener las siguientes funciones definidas (se encuentra su declaración en la clase ```CharacterEntity```):
- ```on_hit```: Que ocurre cuando la entidad hace daño
- ```on_damaged```: Que ocurre cuando la entidad es dañada
- ```on_clash```: Que ocurre cuando las entidades chocan en sus ataques (si los dos ataques son cuerpo a cuerpo)

