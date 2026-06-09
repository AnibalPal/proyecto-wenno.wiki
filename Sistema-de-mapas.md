## Señales asociadas

## Creación de un mapa

### Map template
Para crear un mapa hay que utilizar la escena ´map_template.tscn´:

<img width="252" height="92" alt="image" src="https://github.com/user-attachments/assets/9e53b01a-90b2-4309-8e4b-9c83f23e2f87" />

Lo primero que hacemos es setear el `Stage Map Id` con el id requerido, para el primer nivel por ejemplo el id seria "yastay" dado que los ids de los niveles tendrán el nombre del jefe.

Ahora podemos empezar a crear el mapa en si, para esto utilizamos cualquier cantidad de nodos hijo tipo map_node.

Una vez que tenemos nuestro mapa armado y con su id, debemos exportarlo a json haciendo click en el botón "Generate json map":

<img width="332" height="92" alt="image" src="https://github.com/user-attachments/assets/231b5f30-6a9f-4772-b6cf-894f245df71b" />

### Map node
Contiene parámetros para mostrar diferentes tipos de mapa, con iconos y variables para ver que paredes mostrar como abiertas o cerradas. Como aun esta en progreso no entrare en detalles, lo más importante a tener en cuenta es que no hay que modificar los hijos del nodo, solo los parámetros del nodo raíz para hacer los nodos diferentes.
