# PRACTICA 6

El objetivo de esta práctica es desarrollar un algoritmo de autolocalización probabilística mediante el método de Monte Carlo, utilizando un filtro de partículas y las mediciones de un sensor láser.

El robot debe ser capaz de estimar su posición y orientación dentro de un mapa conocido, incluso cuando inicialmente desconoce dónde se encuentra. Para ello, el algoritmo genera un conjunto de partículas que representan diferentes posiciones posibles del robot y actualiza progresivamente su probabilidad en función del movimiento y de las lecturas del sensor.

A medida que el robot se desplaza y obtiene nuevas observaciones, las partículas más compatibles con el entorno adquieren mayor peso, mientras que las menos probables pierden importancia. Mediante un proceso de remuestreo, las partículas tienden a concentrarse en las zonas que presentan mayor probabilidad de corresponder con la posición real.

La implementación también incorpora un mecanismo de recuperación que permite volver a explorar el mapa cuando se detecta una pérdida de localización.

<br>

## Funcionamiento del algotirmo

Cada partícula representa una posible posición del robot y contiene cuatro elementos: coordenadas X e Y, orientación (yaw) y peso o probabilidad.

El algoritmo sigue las siguientes etapas:

1. `Inicialización`: se generan 300 partículas aleatorias en las zonas libres del mapa, con orientaciones y pesos iniciales iguales.

2. `Movimiento`: se actualizan las partículas según el desplazamiento obtenido mediante la odometría, incorporando ruido para representar sus errores.

3. `Observación`: se compara el láser real con las distancias teóricas que se obtendrían desde cada partícula.

4. `Actualización`: las partículas cuyas mediciones se parecen más a las reales reciben mayor probabilidad.

5. `Remuestreo`: mediante el algoritmo de la ruleta, las partículas con mayor peso tienen más posibilidades de generar descendientes. Se introduce ruido para mantener cierta diversidad.

6. `Estimación`: se calcula la posición mediante una media ponderada y la orientación mediante una media circular.

7. `Recuperación`: si se detecta una pérdida de localización, se generan nuevamente 300 partículas por todo el mapa.

El número de partículas se adapta a la dispersión de la población: se utilizan 300 cuando existe incertidumbre y 100 cuando se considera que el robot está localizado.


<br>

## Implementación del código

El programa está desarrollado en Python y utiliza HAL para obtener información de los sensores y controlar el robot, y WebGUI para visualizar las partículas y la posición estimada.

### Gestión del mapa y las partículas

Primero obtenemos el mapa y lo transformamos en una matriz que permite distinguir las zonas libres de los obstáculos.

Las posiciones de las partículas las convertimos a coordenadas de píxel para comprobar su validez. Por ejemplo, antes de generar una partícula se verifica que su posición no corresponda a un obstáculo.

Durante el movimiento, todas las partículas siguen el desplazamiento obtenido mediante la odometría, incorporando pequeñas variaciones aleatorias.

### Procesamiento del láser

Para cada partícula simulamos el comportamiento del láser sobre el mapa, calculando la distancia hasta encontrar un obstáculo.

Estas distancias teóricas las comparamos con las mediciones reales. Por ejemplo, si desde una partícula el láser teórico detecta una pared aproximadamente a la misma distancia que el sensor real, esa partícula obtiene un peso mayor.

Para reducir el coste computacional se utiliza una selección de rayos en lugar de procesar todas las mediciones.

### Pesos y remuestreo

El error medio entre las distancias reales y teóricas lo transformamos mediante una función exponencial, asignando mayor peso a las partículas con menor error.

Posteriormente, aplicamos el algoritmo de la ruleta. Cada partícula ocupa una porción proporcional a su peso y puede ser seleccionada para generar descendientes.

Por ejemplo, una partícula con mayor peso tendrá más posibilidades de generar hijos que otra con menor probabilidad. A los descendientes se les añade ruido en su posición y orientación.

### Estimación y recuperación

La posición estimada la calculamos mediante la media ponderada de las partículas. Para la orientación se utiliza una media circular, evitando errores al promediar ángulos próximos a -π y π.

También calculamos la dispersión de la población para determinar si las partículas están suficientemente concentradas.

Si el algoritmo detecta que ha perdido la localización, vuelve a generar partículas aleatorias por el mapa para iniciar una nueva búsqueda global.

### Movimiento y visualización

El robot utiliza un comportamiento sencillo de avance y giro, de forma que, avanza cuando tiene espacio suficiente delante y gira a la izquierda cuando detecta un obstáculo cercano.

Además, se mantiene un historial de odometría para compensar el retraso aproximado de medio segundo de las lecturas del láser. Así se comparan mediciones y movimientos correspondientes al mismo instante.

Finalmente, WebGUI representa las partículas y muestra la posición estimada cuando el algoritmo considera que el robot está localizado.

### Funciones 

### Tabla de funciones

| Función | Descripción |
|---|---|
| `leer_mapa()` | Carga el mapa del entorno. |
| `a_pixel()` | Convierte coordenadas del mundo a píxeles. |
| `es_valida()` | Comprueba si una posición está libre de obstáculos. |
| `normalizar()` | Normaliza los ángulos. |
| `particula_aleatoria()` | Genera una partícula en una posición libre. |
| `tirar_particulas()` | Genera un conjunto de partículas. |
| `mover_particulas()` | Actualiza el movimiento de las partículas. |
| `leer_laser()` | Obtiene las mediciones del láser. |
| `distancia_teorica()` | Calcula la distancia hasta un obstáculo en el mapa. |
| `calcular_peso()` | Calcula el peso de una partícula. |
| `calcular_pesos()` | Actualiza los pesos de todas las partículas. |
| `ruleta()` | Realiza el remuestreo de partículas. |
| `estimar_posicion()` | Calcula la posición estimada del robot. |
| `dispersion()` | Calcula la dispersión de las partículas. |
| `mostrar_particulas()` | Visualiza las partículas en WebGUI. |
| `leer_odometria()` | Obtiene la odometría del robot. |
| `odometria_de_hace()` | Recupera una lectura anterior de odometría. |
| `choca_gira()` | Controla el avance y giro del robot. |


<br>

## Casos de prueba y resultados 

Hemos realizado tres pruebas en Gazebo para evaluar diferentes aspectos del algoritmo.

### CASO_1: Localización inicial

`Objetivo`: comprobar la capacidad de localización global.

`Procedimiento`: iniciamos el robot sin una posición conocida por el algoritmo y se distribuyen 300 partículas aleatoriamente por las zonas libres del mapa.

`Resultados`: inicialmente las partículas aparecen dispersas, pero mediante las mediciones del láser y el remuestreo comienzan a concentrarse alrededor de una posición.

`Conclusión`: el algoritmo consigue localizar al robot partiendo de una distribución inicial desconocida.

#### Video



https://github.com/user-attachments/assets/53027beb-f888-474a-92e8-d23cab24d3ac



### CASO_2: Aumento de velocidad

`Objetivo`: comprobar la robustez del algoritmo ante movimientos más rápidos.

`Procedimiento`: aumentamos la velocidad del robot manteniendo el resto de la configuración del filtro.

`Resultados`: observamos una mayor exigencia para mantener las partículas concentradas, debido a los errores de movimiento y odometría. El algoritmo puede experimentar dispersiones y activar mecanismos de recuperación.

`Conclusión`: la prueba permite evaluar el comportamiento del filtro ante movimientos más exigentes.

#### Video 



https://github.com/user-attachments/assets/3d8733cd-baa7-419d-80fb-2da60af384d7



### CASO_3: Secuestro del robot 

`Objetivo`: comprobar la recuperación tras una pérdida brusca de localización.

`Procedimiento`: una vez localizado el robot, modificamos bruscamente su posición para comprobar la respuesta del algoritmo.

`Resultados`: las partículas dejan de representar correctamente la nueva posición y se activa el mecanismo de recuperación, generando una nueva población distribuida por el mapa. Posteriormente, vuelven a concentrarse mediante las observaciones del láser.

`Conclusión`: el algoritmo es capaz de detectar la pérdida de localización e iniciar una nueva búsqueda global.

#### Video 




https://github.com/user-attachments/assets/f1128d6c-3a71-47e3-b518-1eab794dd57e



<br>

# Conclusiones 

En esta práctica hemos desarrollado un sistema de autolocalización basado en filtros de partículas de Monte Carlo, combinando la información de la odometría y del sensor láser.

La implementación permite actualizar las posiciones de las partículas, calcular sus probabilidades y realizar un remuestreo para concentrarlas en las regiones más probables. También incorpora ruido, adaptación del número de partículas y un mecanismo de recuperación ante pérdidas de localización.

Los tres casos de prueba han permitido comprobar el funcionamiento de la localización inicial, la respuesta ante movimientos más rápidos y la recuperación tras el secuestro del robot.

En conjunto, los resultados obtenidos en Gazebo muestran que el algoritmo consigue localizar al robot, seguir su movimiento y recuperar la estimación cuando pierde su referencia anterior.










