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
- EnemyHitbox: Area2D que esta en la capa 6 (enemy_hitbox) y su máscara en la capa 4 (player_hurtbox)
- EnemyHurtbox: Area2D que esta en la capa 5 (enemy_hurtbox) y su máscara en la capa 3 (player_hitbox)

## Interacciones

Cuando alguna de las areas tipo Box se encuentran ocurre una interacción. El siguiente diagrama muestra las interacciones posibles por el momento:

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

### CombatManager

TODO
