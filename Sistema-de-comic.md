Cada comic consta de una serie de pasos llamados ```ComicStep```. Cada comic step consta de las siguientes acciones: efectos de texto, efectos de fondo y efectos de cámara:

- Comic
    - ComicStep1
        - Transicion de inicio: vacio o ```ComicTransitionEffect```
        - Efectos de comic: una lista de effectos tipo ```ComicTransitionEffect```, ```ComicTextEffect```, ```ComicCameraEffect```, ```ComicBackgroundEffect``` 
        - Transicion de fin: vacio o ```ComicTransitionEffect```
    - ComicStep2
        - ...
    - ComicStep3
        - ...
    - ComicStep...

Cada efecto tiene ciertos tipos de efecto que se pueden utilizar, por ejemplo un ```ComicCameraEffect``` puede hacer panning, zoom, o cambiar la posicion que mira directamente.

Entonces si queremos que el comic empiece con una transicion de fade out, un cambio a un fondo y que aparezca texto en pantalla, debemos llenar el comic step de la siguiente manera:

<img width="580" height="807" alt="image" src="https://github.com/user-attachments/assets/3ba6ca66-ca75-4319-ab3a-88be36ceab86" />

Hay algunas transiciones que no se pueden usar en conjunto, eso lo dejo para después dado que aun esta en construcción esta feature dependiendo de las necesidades del usuario.

