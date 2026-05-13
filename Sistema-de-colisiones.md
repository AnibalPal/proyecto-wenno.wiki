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
    class EnemyHitbox {
        +func get_damage()
        +editor_func _ready()
        +editor_func _process()
        +var collision_color
        +var damage
    }
    Area2D <|-- Box
    Box <|-- PlayerHitbox
    Box <|-- EnemyHitbox
```

### Escenas relacionadas

TODO

## Interacciones

### CombatManager

TODO
