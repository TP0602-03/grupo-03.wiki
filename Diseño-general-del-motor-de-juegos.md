A continuación mostramos un diagrama de clases muy general del modelo del motor de juegos. Consideramos que lo más importante es cómo se modeló la cuestión de las reglas y la lógica, y cómo pueden combinarse para crear nuevos juegos, por lo que no incluímos clases relacionadas con el parseo de los archivos, la vista o el controlador.

[ ![](https://github.com/TP0602-03/grupo-03/blob/valuePicker/TP%20-%20T%C3%A9cnicas%20de%20dise%C3%B1o.png) ](https://github.com/TP0602-03/grupo-03/blob/valuePicker/TP%20-%20T%C3%A9cnicas%20de%20dise%C3%B1o.png)

Para facilitar el chequeo de algunas reglas, por ejemplo en el Country Road, en el que hay que dibujar un ciclo, o en el Gokigen Naname, en el que _no_ tiene que haber un ciclo, decidimos modelar todo el tablero como un grafo en forma de grilla. Por ejemplo, para un tablero de 3x3 celdas, tenemos los siguientes nodos:

[ ![](https://github.com/TP0602-03/grupo-03/blob/valuePicker/grafo.png) ](https://github.com/TP0602-03/grupo-03/blob/valuePicker/grafo.png)

Inicialmente los nodos están desconectados, o sea, no hay ninguna arista. En algunos juegos, como el Country Road o Slitherlink, al realizar una jugada se van agregando aristas sobre este grafo. Dependiendo del juego, se utilizan sólo los nodos centrales de cada celda, mientras que en otros juegos se utilizan los nodos de las esquinas de cada celda, o los nodos de los laterales.