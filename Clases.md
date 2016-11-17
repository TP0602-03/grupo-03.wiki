# Clases Principales

## action

### Action
Clase abstracta que representa una acción a realizar sobre el tablero cuando se juega una celda.
### AddEdgeAction
Acción de agregar una arista a un grafo (internamente el tablero del juego está representado como un grafo, lo que facilita chequear algunas de las reglas de los juegos, por ejemplo que no haya ciclos).
### RemoveEdgeAction
Similar a la anterior, sólo que en vez de agregar una arista, la elimina.
### AffectAttributeAction
Acción de afectar un atributo de otra celda del juego, además de la celda actual. Por ejemplo, se utiliza en el juego Slitherlink: al setear la pared derecha de una celda, se setea también la pared izquierda de la celda a su derecha.

##controller

### ConsoleController
Permite "jugar" por consola.
### Controller
### JsonFileController
Lee las jugadas de un archivo JSON y las ejecuta sobre el Game.
### MouseCellHandler
Controlador que se encarga de realizar las llamadas correspondientes al modelo cuando se hace click sobre una celda, y pedirle a la vista que se actualice después de cada jugada.

##graph

### Coord
Clase auxiliar que representa un par ordenado de coordenadas en el tablero (similar a la clase Point de Java).
### GraphVertex
Representa un vértice del grafo el que se almacena la información sobre el estado actual del juego. Cada vértice tiene una lista de vértices adyacentes a él (conectados por una arista), y también un conjunto de pares (atributo, valor) que se utilizan para definir cómo se ve el tablero y verificar las reglas.
### GridGraph
Representa un grafo en forma de grilla rectangular. Es decir, los vértices están dispuestos en una matriz rectangular, lo que permite acceder a cada uno conociendo la fila y la columna en esta matriz.

## move

### InvalidMove
Jugada invalida, no se ejecuta.
### InvalidMoveException
Excepcion que se lanza cuando se quiere ejecutar una jugada invalida.
### Move
Encapsula un movimiento en el tablero. El mismo se caracteriza por un atributo, un valor y una posicion del tablero.
### MoveFactory
Crea jugadas validas o invalidas segun los valores que se quieren aplicar al tablero esten o no permitidos y las posiciones sean editables
### ValidMove
Jugada valida. Modifica al tablero.

## parser
### ActionParser
Se encarga de parsear el objeto JSON que define una acción <Action> a realizar en cada jugada.
### GraphVertexParser
Se encarga de parsear la definición de los atributos que contienen los vértices del grafo del juego inicialmente. Por ejemplo, en el Sudoku, estos atributos son los números que están inicialmente en el tablero.
### PositionParser
Auxiliar, para obtener la fila y la columna de un <GraphVertex> a partir de un objeto JSON.
### RestrictionsParser
Parsea las restricciones que hay sobre el tablero. Es decir, qué celdas son "jugables", cuáles atributos se pueden modificar, y cuáles son los valores posibles para cada uno.
### RuleParser

### RegionParser
Parser para obtener una región completa del tablero, junto con las reglas que aplican sobre esa región.
### Parser
Se encarga de parsear un archivo JSON que contiene la definición de un juego <Game>, usando los otros objetos de este package.

## rule
### Rule
Clase abstracta que representa una regla a chequear. Cuando todas las reglas se cumplen termina el juego. Sólo se especifica el método check, que recibe una lista de <GraphVertex> y devuelve true si la regla se cumple o false si no.

### RuleAllVerticesHaveAttribute
Chequea que todos los vértices recibidos tengan un atributo determinado.

*Parámetros* (que deben incluirse en el Json del juego):

* "attribute": nombre del atributo sobre el que se quiere chequear la regla.

### RuleCheckOperationResult
Chequea que el resultado de una operación aplicada en cadena sobre todos los vértices tenga el resultado esperado. Por ejemplo, en el juego Inshi No Heya, la operación es el producto de los números en las celdas de cada región, y el valor esperado es el número de esa región.

*Parámetros* (que deben incluirse en el Json del juego):

* "operator": operación a realizar. Puede ser "sum" (suma) o "product" (multiplicación).
* "attribute": nombre del atributo sobre el cual se realizará la operación.
* "expected": resultado esperado de la operación sobre todos los vértices.

### RuleCountSetAttributes
Chequea que el número atributos con valor para cada vértice sea igual a un valor esperado. Por ejemplo, esto sirve para chequear que en el Slitherlink cada celda tenga exactamente la cantidad indicada de "paredes" a su alrededor.

*Parámetros* (que deben incluirse en el Json del juego):

* "attributes": listado de atributos que se verificarán.
* "attribute": atributo que contiene la cantidad esperada.

### RuleCountVertexEdges
Chequea que la cantidad de aristas de un vértice sea igual al número indicado por otro atributo de ese vértice. Por ejemplo, en el juego Gokigen Naname, se espera que la cantidad de aristas en cada círculo de las intersecciones sea igual al número allí indicado.

*Parámetros* (que deben incluirse en el Json del juego):

* "attribute": atributo que indica la cantidad de vértices esperada.

### RuleCountVertWithAttributeValue
Chequea que la cantidad de vértices con determinado valor para un atributo sea igual a un número esperado. Por ejemplo, en el juego Yajilin, en la región indicada por cada una de las celdas iniciales, las que tienen un número y una flecha, se espera que la cantidad de celdas negras sea igual a ese número.

*Parámetros* (que deben incluirse en el Json del juego):

* "attribute": nombre del atributo.
* "value": valor del atributo que se va a contar en la región.
* "expected": cantidad de vértices con ese valor para ese atributo esperado en la región.

### RuleDistinctValues
Chequea que todos los vértices tengan un valor diferente para cierto atributo. Por ejemplo, en el Sudoku, en cada fila, columna o cuadrado todas las celdas deben tener un número distinto.

*Parámetros* (que deben incluirse en el Json del juego):

* "attribute": nombre del atributo.

### RuleGraphAdjacentDontShareAttributeValue
Chequea que dos vértices adyacentes no compartan el mismo valor para un atributo. Por ejemplo, en el Yajilin, no puede haber dos celdas adyacentes que sean ambas negras.

*Parámetros* (que deben incluirse en el Json del juego):

* "attribute": nombre del atributo.
* "value": valor del atributo que no se puede compartir entre dos vértices.

### RuleGraphHasNoCycles
Chequea que el grafo formado por los vértices no tenga ciclos. Por ejemplo, en el Gokigen Naname, las diagonales dibujadas en cada celda no pueden formar un ciclo.

*Parámetros* (que deben incluirse en el Json del juego):

* -

### RuleGraphHasOneCycle
Chequea que el grafo formado por los vértices tenga exactamente un ciclo, y el grafo _sea_ sólo un ciclo, por ejemplo en el Slitherlink o el Country Road.

*Parámetros* (que deben incluirse en el Json del juego):

* -

### RuleOneEntryOneExit
Chequea que los vértices recibidos tenga exactamente dos conexiones hacia el exterior. Por ejemplo, en el Country Road, el ciclo puede entrar y salir de una región una sola vez.

*Parámetros* (que deben incluirse en el Json del juego):

* -

### RuleTotalVertexWithAttributeEqual
Chequea que el número de vértices con determinado atributo sea igual a un valor esperado. Por ejemplo, en el juego Country Road, verifica que la cantidad de celdas en una región que tienen una linea sea igual al número que se indica en esa región.

*Parámetros* (que deben incluirse en el Json del juego):

* "attribute": nombre del atributo.
* "value": cantidad esperada de vértices con ese atributo.

### RuleTwoDontShareAttributeValue
Chequea que los dos vértices recibidos no compartan el mismo valor para un atributo. Por ejemplo, en el Country Road dos celdas adyacentes no pueden estar ambas vacías si están en distintas regiones.

*Parámetros* (que deben incluirse en el Json del juego):

* "attribute": nombre del atributo.
* "value": valor del atributo que no pueden compartir.

## view

### BoardGameView
Representa la vista del tablero. Se encarga de dibujar tanto las celdas como los vértices.
### BoardViewCreator
A partir de un juego, se encarga de crear la vista del tablero.
### CellView
Representa la vista de una celda. Se encarga de mostrar las imágenes correspondientes según los valores que adopte la celda en el modelo.
### IconValue
Representa una característica del modelo, para que pueda ser utilizado por la vista.
### ImageManager
Se encarga de obtener y cargar las imágenes correspondientes a las características de las celdas del modelo.
### ImageResizer
Se encarga de ajustar y normalizar a las imágenes según las dimensiones del monitor donde se esté corriendo el juego.
### ImageTranslator
Se encarga de relacionar características del modelo con imágenes. Dada una característica, la 'traduce' en su equivalente imagen.
### JsonFileView
Imprime el estado del tablero a un archivo, junto con la lista de jugadas que se realizaron y sus atributos.
### MainValuePicker
Se encarga de proveer un input al usuario: es la clase encargada de mostrar las jugadas posibles en la vista.

## Main Classes
### Game
Se encarga de ser el nexo entre el modelo y la vista. Como si fuera un facade.
### Main
Representa la clase principal. Hace correr la aplicación.
### MainWindow
Representa la ventana principal. Tiene como responsabilidad capturar los eventos que genere el usuario, en orden de realizar jugadas.
### Region
Se encarga de chequear las reglas asociadas a un conjunto determinado de celdas.