Este juego tiene un sistema dinámico de cámaras para poder ir cambiando como sigue al jugador y los límites de las cámaras a medida que el jugador avanza por un nivel. 

## Explicación del sistema

### **CameraManager**

Solo puede tener nodos hijos del tipo CameraParams. CameraManager se encarga de conectar las señales pertinentes a la función de cambio de cámara.También contiene una referencia a la cámara principal que debe agregarse manualmente.

El cambio de cámara se hace mediante un tween a los límites de la cámara principal, sin embargo si hacemos el cambio a los límites de la cámara directamente, el cambio es algo brusco e inconsistente dependiendo de los nuevos límites de la cámara. Para mitigar esto primero cambiamos los límites de la cámara actual a la posición actual de la cámara con respecto al jugador para luego hacer un tween hacia los nuevos límites.

*TODO: Poner alguna imagen explicando lo anterior*

### **CameraParams**
Este nodo contiene los nuevos límites de la cámara y las áreas por las que debe pasar el jugador para activar el cambio de límites de la cámara. Se encarga de conectar las señales de las áreas y de ilustrar los límites y las colisiones en el editor para que sea más fácil diseñar el nivel. Este nodo solo puede tener de hijo nodos tipo CameraChangeTrigger dentro de su nodo CameraTriggers.

### **CameraChangeTrigger**
Contiene el área y un ícono para el editor. En código tiene funciones de utilidad para CameraParams.

*TODO: Poner alguna imagen explicando lo anterior*

## Como usar en el editor

La siguiente imagen muestra la estructura de nodos que debe seguir el sistema:

<img width="1167" height="300" alt="imagen" src="https://github.com/user-attachments/assets/582531f8-1895-4537-89d4-9a6d1ed4593a" />

