### Hitboxes y hurtboxes

Las hitboxes mantienen el siguiente esquema de clases:

```mermaid
classDiagram
    class Area2D {
        <>
    }
    class Box {
        +func disable()
        +func enable()
        +const state_name1
    }
    class PlayerHitbox {
        +func get_damage()
        +editor_func _ready()
        +editor_func _process()
    }
    Area2d <|-- Box
    Box <|-- PlayerHitbox
```