Las cutscenes en el juego serán de dos tipos: dentro del juego utilizando el motor o en modo de cuento de historias con imágenes.

## Explicación general del sistema
Para entrar a una cutscene, el jugador debe tocar un trigger de cutscene y así empieza la cutscene.
Cuando empieza una cutscene:
- Desaparece la UI del usuario
- El jugador solo puede presionar un botón para avanzar los cuadros de dialogo o pausar la cutscene, donde podrá saltarla si lo desea.
- Al terminar la cutscene se pueden mantener algunos enemigos o npcs en el juego, por ejemplo en una cutscene se podrían invocar enemigos, estos permanecerán en el juego cuando el jugador vuelva a tener el control.

Diagrama de flujo:

```mermaid
flowchart LR
    subgraph Interacción de nodos en modo cutscene
        direction TB
        CutsceneManager
        CutsceneManager -->|controla| Cutscene
        CutsceneManager -->|controla| Player   
        Cutscene -->|tiene| CutsceneEntities@{ shape: procs, label: "Cutscene entities"}
        Cutscene -->|tiene| CutsceneTrigger["Cutscene trigger"] 
        CutsceneEntities -->|cada entidad debe tener| CutsceneStateMachine
        Player -->|tiene| CutsceneStateMachine
    end
    
    subgraph Activación de una cutscene
        direction TB
        CutsceneAct[Cutscene] -->|tiene| CutsceneTriggerAct[CutsceneTrigger]
        PlayerAct[Player] -->|activa| CutsceneTriggerAct[CutsceneTrigger]
        CutsceneTriggerAct[CutsceneTrigger] -->|invoca| CutsceneManagerAct[CutsceneManager]
    end
```

## Nodo CutsceneManager
Se encarga de mover al jugador y mover la cutscene actual. Cuando el jugador inicia una cutscene, cutscene manager recibe la señal, causando que el jugador entre en modo cutscene y obteniendo una referencia al nodo cutscene actual. Ahora cutscene manager lee la lista de acciones que deben ocurrir y las va ejecutando por pasos. Un paso (CutsceneStep) esta compuesto de varias acciones (CutsceneAction), entonces el CutsceneManager recibe una acción y lee la lista de pasos correspondientes, si es de un jugador, entrega esa información al jugador, de no ser así, le entrega los pasos correspondientes al nodo Cutscene, que ejecutará el paso dependiendo del nombre de la entidad y el tipo de acción. Cada vez que termine una acción, se avisa con una señal que recibe la cutscene, una vez recibida todas las señales esperadas del paso actual, cutscene da una señal para avisar que termino su paso, lo mismo pasa con el jugador, entonces una vez que CutsceneManager recibe las dos señales de exito (del jugador y el nodo cutscene) se avanza al siguiente paso. Una vez terminados todos los pasos, CutsceneManager devuelve el control al jugador y cutscene ejecuta su función de termino, en esta función se suele limpiar la cutscene para que el jugador no pueda acceder denuevo con el mismo trigger, y además puede hacer otras funciones como hacer que alguna entidad de la cutscene se mantenga en juego o si hubo algun cambio en los atributos del jugador también los ejecuta.

## Nodo Cutscene
Tiene como estructura dos nodos principales, Entities (Node2D) y Trigger (Area2D), Entities tiene todos los "actores" de la cutscene (aparte del jugador) mientras que trigger es, como dice su nombre, el gatillante de la cutscene cuando el jugador lo toca.

## Entidades que pueden interactuar en cutscenes
Estas son las que están dentro del nodo Entities. Estas tienen que cumplir los siguiente:
- Su nodo base debe ser de tipo CharacterEntity dado que interactúan con el sistema de colisiones de godot y utilizan las funciones base de CharacterEntity para rotar / mover el nodo raiz.
- Tener una función para entrar al modo cutscene que se llamará ```enter_cutscene_mode() -> void```
- Tener una máquina de estados finita de tipo CutsceneStateMachine (o que extienda a CutsceneStateMachine)

### NPCs
De momento solo utilizan BaseCutsceneStateMachine.

### Enemigos
Normalmente tienen 2 máquinas de estados finitas asociadas si es que es necesario que aparezcan en cutscenes.

## CutsceneStateMachine
Extiende a StateMachine, se encarga de lo siguiente: 
- Agrega un par de variables necesarias para el funcionamiento de las cutscenes, además de las señales necesarias.
    - Tiene una variable export para agregarle una burbuja de dialogo asociada a la entidad de cutscene.
    - Tiene las siguientes señales:
        - s_end_cutscene -> se utiliza cuando se termina la cutscene, generalmente CutsceneManager llama una función para emitir esta señal.
        - s_persist(entity: Node) -> se utiliza cuando queremos que una entidad se mantenga en pantalla cuando termina la cutscene.
        - s_action_complete -> se utiliza cuando termina una acción (CutsceneAction) cuando se esta en modo cutscene.
 
- Tiene funciones virtuales que deben ser sobreescritas por la clase que la extienda. 
- Tiene la función para instanciar una burbuja de dialogo.

## Nodo DialogueBubble
Se utiliza para mostrar texto en alguna parte de la cutscene, aca se leen los inputs del usuario para manejar el estado de la burbuja, por ejemplo si hay texto apareciendo, apretar el boton para la siguiente parte de la cutscene hace que el texto aparezca de inmediato, si el texto esta completo, apretarlo denuevo hace que continue la cutscene.