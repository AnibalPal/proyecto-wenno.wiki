### Estructura de nodos
TODO

### Máquina de estados
Para el comportamiento del jugador utilizamos el patrón de [[máquina de estados finita|https://www.gdquest.com/tutorial/godot/design-patterns/finite-state-machine/]]. Específicamente el patrón de máquina de estados finita que utiliza nodos para representar los estados posibles del jugador. 

Dado que el jugador pasará por constantes cambios a lo largo de su aventura, esta máquina de estados también tiene la funcionalidad de deshabilitar nodos, así podemos debugear con mayor facilidad y además facilitar el agregar / quitar habilidades sin tener que modificar tanto el código. 

Para lograr esto utilizamos las siguientes clases:
- State: Interface que muestra las funciones, parámetros y señales que puede tener cada estado. También se encarga de mostrar un cambio en el editor cuando su estado activo cambie.
- PlayerState: Clase que hija de la interfaz State, esta solo se utiliza para revisar que el nodo dueño sea de tipo Player y contiene variables necesarias para su uso posterior.
- StateMachine: Clase encargada de manejar las transiciones entre estados y que se ejecuten las funciones apropiadas de los nodos estados.
- PlayerStateMachine: Clase hija de StateMachine, se encarga de la lógica de desactivación de estados y transiciones en base a la variable "active" de cada estado PlayerState.
- PlayerStateData: Información necesaria para el correcto funcionamiento de la máquina de estados finita del jugador, contiene los nombres de los estados y las transiciones posibles entre estos.

Acá se muestra un diagrama de las interacciones entre estas clases:

```mermaid
classDiagram
    namespace Base {
        class State
        class StateMachine
    }
    namespace Player {
        class PlayerState
        class PlayerAttackState 
        class PlayerStateMachine
        class PlayerStateData
    }
    class State {
        <>
    }
    class StateMachine {
        <>
    }
    class PlayerStateData {
        +virtual transitions
        +const state_name1
        +const state_name2
        +const state_name3+
    }
    class PlayerState {
        <>
    }
    class PlayerAttackState {
        +func on_animation_finished
        +func on_animation_frame_changed
    }
    class PlayerStateMachine {
        <>
    }

    State <|-- PlayerState
    PlayerAttackState <|-- PlayerState
    StateMachine <|-- PlayerStateMachine
    PlayerStateData <.. PlayerState : uses
    PlayerStateData <.. PlayerStateMachine : uses
```

Diagrama de estados del jugador:
```mermaid
stateDiagram-v2
    Idle --> Run
    Idle --> Jump
    Idle --> Fall
    Run --> Idle
    Run --> Jump
    Run --> Fall
    Jump --> Fall
    Fall --> Idle
    Fall --> Run
```

### Como agregar un estado
Veamos esto con un ejemplo, asumiendo que agregamos el nuevo estado: "Attack". Primero debemos agregar un nodo tipo Node como hijo del nodo StateMachine:


<img width="252" height="206" alt="imagen" src="https://github.com/user-attachments/assets/4f4ececa-aed6-46a5-bfb6-67a8531fdf18" />


Luego agregamos el script utilizando el template para estados:


<img width="490" height="448" alt="imagen" src="https://github.com/user-attachments/assets/f4e8752a-c926-4903-bc6f-66f15198b742" />


Ahora se puede escribir la lógica correspondiente siguiendo el template.
Recordar agregar las transiciones al script player_state_data.gd.