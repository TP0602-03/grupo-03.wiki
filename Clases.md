# tp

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
### Controller
### JsonFileController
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
### InvalidMoveException
### Move
### MoveFactory
### ValidMove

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
### RuleAllVerticesHaveAttribute
### RuleCheckOperationResult
### RuleCountSetAttributes
### RuleCountVertexEdges
### RuleCountVertWithAttributeValue
### RuleDistinctValues
### RuleGraphAdjacentDontShareAttributeValue
### RuleGraphHasNoCycles
### RuleGraphHasOneCycle
### RuleOneEntryOneExit
### RuleTotalVertexWithAttributeEqual
### RuleTwoDontShareAttributeValue

## view
### BoardGameView
### BoardViewCreator
### CellView
### IconValue
### ImageManager
### ImageResizer
### ImageTranslator
### JsonFileView
### MainValuePicker
### Game
### Main
### MainWindow
### Region