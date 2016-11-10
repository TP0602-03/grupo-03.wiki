A continuación mostramos un diagrama de clases muy general del modelo del motor de juegos. Consideramos que lo más importante es cómo se modeló la cuestión de las reglas y la lógica, y cómo pueden combinarse para crear nuevos juegos, por lo que no incluímos clases relacionadas con el parseo de los archivos, la vista o el controlador.


[ ![](https://github.com/TP0602-03/grupo-03/blob/valuePicker/TP%20-%20T%C3%A9cnicas%20de%20dise%C3%B1o.png) ](https://github.com/TP0602-03/grupo-03/blob/valuePicker/TP%20-%20T%C3%A9cnicas%20de%20dise%C3%B1o.png)


Para facilitar el chequeo de varias reglas, por ejemplo en el Country Road, en el que hay que dibujar un ciclo, o en el Gokigen Naname, en el que _no_ tiene que haber un ciclo, decidimos modelar todo el tablero como un grafo en forma de grilla **GridGraph**. Por ejemplo, para un tablero de 3x3 celdas, tenemos los siguientes nodos **GraphVertex**:


[ ![](https://github.com/TP0602-03/grupo-03/blob/valuePicker/grafo.png) ](https://github.com/TP0602-03/grupo-03/blob/valuePicker/grafo.png)


Inicialmente los nodos están desconectados, o sea, no hay ninguna arista. En algunos juegos, como el Country Road o Slitherlink, al realizar una jugada se van agregando aristas sobre este grafo. Dependiendo del juego, se utilizan sólo los nodos centrales de cada celda, mientras que en otros juegos se utilizan los nodos de las esquinas de cada celda, o los nodos de los laterales.


Cada nodo tiene asociado un conjunto de atributos y valores para esos atributos. Por ejemplo, para el Slitherlink los nodos centrales de las celdas tienen los atributos "left", "right", "top", "bottom", que toman valor si se marca la "pared" correspondiente en esa celda. Los atributos y los valores luego son utilizados por la vista para saber cómo mostrar cada celda en la pantalla (la vista hace un mapeo de atributo-valor a imágenes que luego se superponen).


En el archivo JSON de cada juego, además de definir los atributos y los valores posibles, se definen las acciones **Action** a tomar para cada opción. Estas pueden ser agregar una arista **AddEdgeAction**, eliminar una arista **RemoveEdgeAction**, o afectar un atributo de otra celda **AffectAttributeAction**. 


Por otro lado, se definen las regiones **Region**, que son conjuntos de vértices **GraphVertex** sobre los cuales se aplican las reglas **Rule**. Un juego, **Game**, conoce su grafo y también todas las regiones con reglas. Una jugada en la vista, por ejemplo poner un número "1" en una celda, consiste en setear el atributo correspondiente al valor "1" para esa celda. Todas las jugadas realizadas consisten en setear un atributo a una celda, a través el método **playCell(row,col,attribute,value)** de **Game**. En este método, además de setear el atributo, se ejecutan todas las acciones asociadas a ese atributo-valor, según lo especificado en el JSON.


La validación de las reglas se hace a través del método **validateRules()** de **Game**. Aquí lo que se hace es recorrer todas las regiones definidas, y chequear, con el método **validate()** de **Region** que todas las reglas se cumplan. Internamente, a su vez, en cada región se llama a **check(GraphVertex[])** de cada regla **Rule** pasando como argumento los vértices de esa región.


La acción de deshacer una jugada se resuelve simplemente con una pila. Cada vez que se realiza una jugada, se guarda en esta pila el valor anterior del atributo modificado en la jugada.


**Rule** y **Action** son clases abstractas, pero bien podrían ser interfaces, ya que en el único método que se declara en ellas no hay ninguna implementación, que se delega a las reglas y acciones concretas, **RuleXXX** y **XXXAction**. Las interfaces/clases abstractas **Rule** y **Action** se crearon para que sea posible agregar y modificar fácilmente reglas y acciones, sin tener que alterar de ninguna forma **Game** o **Region**, ya que ellos sólo saben que las reglas se pueden chequear con el método **check()**, y que las acciones se pueden ejecutar con **run()**.

Resumiendo: un juego consiste de un grafo donde cada nodo tiene atributos con valores. Una jugada consiste en setear un valor a un atributo de uno de los nodos, y realizar ciertas acciones sobre otros nodos o aristas. La validación de reglas se lleva a cabo por regiones: cada región consiste de un conjunto de nodos, y ciertas reglas que deben cumplirse para esos nodos.

