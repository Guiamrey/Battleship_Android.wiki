# Bienvenidos a Android-inteligence-battleship wiki!

Esta wiki servirá para ir comentando todas las decisiones de diseño relevantes y así tenerlas en un único lugar.

## Arquitectura

### Matriz

La matriz sera un array tridimensional, donde cada dimensión representara lo siguiente: 

* Matriz[10][10][3]
* Primera dimensión.
    * Filas del tablero.
* Segunda dimensión.
    * Columnas del tablero.
* Tercera dimensión.
    * Indice 0: define los barcos en el tablero, por ahora 0 agua 1 barco, probablemente sea necesario definir mas valores, por ej. 
        * 0: agua
        * 2: destructor (2 casillas)
        * 3: buque 1 (3 casillas)
        * 4: buque 2 (3 casillas)
        * 5: acorazado (4 casillas)
        * 6: portaaviones (5 casillas)
        
     Será necesario asignar varios valores para un mismo tipo de barco para poder distinguir uno de otro en el caso de que se sitúen de forma adyacente.
    * Indice 1: definirá el estado de la casilla en el tablero, no disparado/disparado 0/1 false/true.
    * Indice 2: mostrara el valor de la probabilidad asociada a esa casilla. (Pendiente de definir si de 0 a 1, de 0 a 10 etc...

    Puede que sea conveniente revisar este planteamiento y compararlo usar con un único indice en la tercera dimensión, asignando rangos de valores para los diferentes casos como menciono Quique, un problema es contemplar todas las posibles combinaciones y asignar un valor para cada una. En la actual, cada situación es "independiente" del resto y el cruce de datos se hace en código, en la otra alternativa esto se hace en el diseño asignándole un valor por situación.


### Barcos
* Portaaviones (5 casillas) x1
* Acorazado (4 casillas) x1
* Buque (3 casillas) x2
* Destructor (2 casillas) x1

