# PRACTICA 5 

El objetivo de esta práctica es desarrollar un algoritmo que permita a un robot explorar autónomamente un entorno desconocido mientras construye un mapa bidimensional utilizando las mediciones de un sensor LIDAR.

Para ello, el robot debe ser capaz de:

- Detectar obstáculos y espacios libres mediante las mediciones del LIDAR.

- Construir y actualizar progresivamente un mapa del entorno.

- Desplazarse de forma segura evitando obstáculos.

- Identificar las zonas que todavía no ha explorado y dirigirse hacia ellas.

- Finalizar la exploración cuando no queden fronteras accesibles pendientes de alcanzar.

La práctica se centra especialmente en analizar cómo afecta el ruido de la odometría a la construcción del mapa. Para ello, ejecutamos el mismo algoritmo en tres entornos con diferentes niveles de ruido: bajo, medio y alto.

## Funcionamiento

### Localización mediante odometría

El algoritmo combina tres elementos principales que son localización del robot, construcción del mapa y exploración autónoma.

El funcionamiento se basa en un ciclo continuo en el que el robot obtiene información de su posición y de los obstáculos que tiene alrededor, actualiza el mapa y decide hacia dónde debe desplazarse.

### Localización mediante odometría

Para construir un mapa correctamente, el robot necesita conocer su posición y orientación en el entorno. Esta información permite situar las mediciones del LIDAR en las coordenadas globales del mapa.

En la práctica disponemos de dos fuentes de localización:

Posición absoluta (HAL.getPose3d()): proporciona la posición real del robot en el simulador. Se considera una localización ideal, sin el error de odometría que queremos estudiar.

Odometría (HAL.getOdom()): proporciona una estimación de la posición y orientación del robot a partir de su movimiento. Esta estimación puede contener errores que se acumulan durante el desplazamiento.

La odometría devuelve tres valores:

- x: posición estimada en el eje horizontal.

- y: posición estimada en el eje vertical.

- yaw: orientación estimada del robot respecto al eje horizontal.

Cuando el robot se mueve, la odometría calcula su nueva posición a partir del movimiento realizado. Sin embargo, pequeños errores en las estimaciones de distancia y giro pueden provocar que la posición calculada se vaya separando progresivamente de la posición real.

Este fenómeno se conoce como deriva odométrica.

En esta práctica utilizamos `HAL.getOdom()` en los tres casos para estudiar cómo afecta el nivel de ruido a la construcción del mapa.

### Percepción del entorno mediante LIDAR

Cada medición contiene información sobre la distancia y la dirección en la que se encuentra un posible obstáculo.

Para utilizar estos datos en el mapa, es necesario transformar las mediciones relativas al robot en coordenadas globales, donde el procedimiento consiste en combinar:

- La posición estimada del robot.

- Su orientación (yaw).

- El ángulo relativo de cada rayo.

- La distancia medida por el sensor.

De esta forma podemos determinar dónde se encuentra cada obstáculo dentro del entorno.

Además, cada rayo proporciona información sobre dos tipos de regiones. Por un lado el espacio entre el robot y el punto de impacto se considera libre. Y por otro lado el extremo del rayo se considera ocupado cuando se ha detectado un obstáculo.

No se marca como libre el espacio situado detrás del obstáculo, ya que el sensor no dispone de información sobre esa región.

### Construcción del mapa probabilístico

El entorno se representa mediante una cuadrícula. Esta cuadrícula divide el espacio en pequeñas celdas que pueden representar tres situaciones:

- `Libre`: existe evidencia de que no hay obstáculos.

- `Ocupada`: existe evidencia de que hay un obstáculo.

- `Desconocida`: todavía no se dispone de información suficiente.

En lugar de asignar directamente un estado fijo a cada celda, utilizamos una representación probabilística basada en log-odds.

Esta representación permite acumular la información de diferentes mediciones. Cuando un rayo atraviesa una celda, aumenta la evidencia de que está libre. Cuando termina sobre un obstáculo, aumenta la evidencia de que está ocupada.

Los valores del mapa se interpretan de la siguiente manera. Valores negativos significan mayor evidencia de espacio libre. Valores positivos significan mayor evidencia de ocupación. Valores próximos a cero significan información desconocida.

Este sistema permite actualizar el mapa progresivamente a medida que el robot explora el entorno.


### Exploración autónoma mediante fronteras

Una vez construido el mapa, el robot necesita decidir hacia dónde debe desplazarse. Para ello utilizamos una estrategia denominada Frontier-Based Exploration (exploración basada en fronteras).

Una frontera es el límite entre una zona conocida y otra que todavía no ha sido explorada. La idea es dirigir el robot hacia estas regiones para descubrir nuevas partes del entorno.

El algoritmo identifica las fronteras disponibles, calcula un campo de distancias mediante una búsqueda BFS y selecciona un objetivo al que desplazarse.

Después, el robot calcula la orientación necesaria para alcanzar ese objetivo y ajusta sus velocidades lineal y angular.

Este proceso se repite continuamente hasta que no se encuentran más fronteras accesibles.

### Seguridad y control del movimiento

Durante la exploración, el robot debe evitar las colisiones con los obstáculos. Para ello, antes de aplicar las velocidades calculadas hacia el objetivo, se comprueban las distancias proporcionadas por el LIDAR.

Si algún obstáculo se encuentra demasiado cerca, se modifican las velocidades para detener el avance, girar o desplazarse lentamente. De esta manera, el algoritmo combina la exploración de zonas desconocidas con un mecanismo de seguridad que permite navegar por el entorno.

## Funciones 


## Estudio caso a caso

### CASO_1: Small Laser Mapping Warehouse 

#### Video


https://github.com/user-attachments/assets/5fd3de78-bb38-4532-aed7-5aa15db191a7






### CASO_2: Small Laser Mapping Warehouse - Medium Noise 

#### Video

https://github.com/user-attachments/assets/724f0d2e-f134-426a-b3e9-1d333085ae1b





### CASO_3: Small Laser Mapping Warehouse - Hihg Noise 

#### Video

https://github.com/user-attachments/assets/20d72eab-f621-417b-81f0-41760a31b623











