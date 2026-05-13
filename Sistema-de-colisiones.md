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
    Box <|-- PlayerHitbox
```