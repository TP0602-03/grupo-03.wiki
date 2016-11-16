Tomando como ejemplo el archivo slitherlink.json, vemos cómo es la estructura del archivo y qué significa cada cosa:

Aquí definimos el nombre del juego y el tamaño del tablero (cantidad de celdas a lo ancho y a lo alto).

     "name": "Slitherlink",
     "size": {
         "width": 3,
         "height": 3
     },


***

En "editables" definimos cuáles son los atributos editables y cuáles son los valores posibles para cada uno. También definimos las acciones a realizar para cada valor de cada atributo. Vemos que acá al setear el atributo "left" a "leftVerticalPipe" de una celda de Slitherlink (equivale a marcar la pared izquierda de la celda), se agrega una arista ("add_edge") entre el vértice los dos vértices izquierdos de la celda (sus esquinas, "bottomLeft" y "topLeft"), y a su vez seteamos el atributo "right" de su celda vecina izquierda a "rightVerticalPipe". Cuando se setea "left" a "" (se borra la pared izquierda de la celda), se hace lo mismo con el "right" de su vecina izquierda, y se remueve la arista ("remove_edge") agregada anteriormente.

	"editables": [
		{
		  "attribute": "left",
		  "values": [
		    "leftVerticalPipe",
		    ""
		  ],
		  "actions": [
		    [
		      {
		        "type": "add_edge",
		        "src": "bottomLeft",
		        "dst": "topLeft"
		      },
		      {
		        "type": "affect",
		        "dst": "left",
		        "attribute": "right",
		        "value": "rightVerticalPipe"
		      }
		    ],
		    [
		      {
		        "type": "remove_edge",
		        "src": "bottomLeft",
		        "dst": "topLeft"
		      },
		      {
		        "type": "affect",
		        "dst": "left",
		        "attribute": "right",
		        "value": ""
		      }
		    ]
		  ]
		},
        ...
    ]

***

En "cells" seteamos los valores iniciales de los atributos de las celdas. Aquí vemos que la celda en la fila 0 y columna 0 (esquina superior izquierda del tablero), inicialmente los atributos "left", "right", "bottom" y "top" tienen el valor "", porque ninguna de las 4 paredes de la celda está marcada. La celda en la fila 0 y columna 1 además, tiene el atributo "num" con valor 3, que es el número central de esa celda.

	"cells": [
		{
		  "r": 0,
		  "c": 0,
		  "attributes": {
		    "left": "",
		    "right": "",
		    "top": "",
		    "bottom": ""
		  }
		},
		{
		  "r": 0,
		  "c": 1,
		  "attributes": {
		    "num": 3,
		    "left": "",
		    "right": "",
		    "top": "",
		    "bottom": ""
		  }
		},
		{
		  "r": 0,
		  "c": 2,
		  "attributes": {
		    "left": "",
		    "right": "",
		    "top": "",
		    "bottom": ""
		  }
		},
        ...
    ]

***

En la seccion "regions" se definen las distintas regiones del tablero y qué reglas deben cumplirse en cada una. Aquí decimos que en la región "all_corners" (el grafo formado por todas las esquinas de las celdas como vértices, que se van uniendo con aristas al jugar) el grafo debe cumplir la regla <RuleGraphHasOneCycle>; también, en la región "all_cells" (todas las celdas del tablero) se debe cumplir la regla <RuleCountSetAttributes>, cada celda debe tener la misma cantidad de paredes que el número que tiene en su interior.

	 "regions": [
		{
		  "region": {
		    "type": "all_corners",
		    "rules": [
		      {
		        "rule": {
		          "name": "RuleGraphHasOneCycle"
		        }
		      }
		    ]
		  }
		},
		{
		  "region": {
		    "type": "all_cells",
		    "rules": [
		      {
		        "rule": {
		          "name": "RuleCountSetAttributes",
		          "attribute": "num",
		          "attributes": [
		            "left",
		            "right",
		            "top",
		            "bottom"
		          ]
		        }
		      }
		    ]
		  }
		}
	  ]

Para ver las reglas disponibles, ir a [Reglas](https://github.com/TP0602-03/grupo-03/wiki/Clases#rule). Allí además se explica qué campos o atributos debe tener cada objeto "rule" en el archivo Json.

Los tipos de regiones (*"type"* de cada región) disponibles son:

* *all_cells*: todas las vértices del grafo correspondientes a las celdas.
* *all_edges*: todos los vértices del grafo correspondientes a los bordes de las celdas.
* *all_corners*: todas los vértices del grafo correspondientes a las esquinas de las celdas.
* *edges*: vértices del grafo correspondientes a todos los bordes de las celdas especificadas.
* *corners*: vértices del grafo correspondientes a todas las esquinas de las celdas especificadas.
* *custom*: vértices del grafo correspondientes a todas las celdas especificadas. Cuando las celdas forman un rectángulo, puede reemplazarse por *rectangle* para ahorrar líneas. Si son todas las celdas de una columna o fila, puede reemplazarse por *column* o *row*, respectivamente.

Para todos los tipos anteriores, hay que agregar un atributo "cells" a la región para indicar cuáles celdas serán incluídas (o esquinas o bordes de qué celdas), de la siguiente forma:

        {
          "region": {
            "type": "custom",
            "cells": [
              {
                "r": 2,
                "c": 0
              },
              {
                "r": 2,
                "c": 1
              },
              {
                "r": 2,
                "c": 2
              }
            ],
            "rules": [
              {
                "rule": {
                  "name": "RuleTotalVertexWithAttributeEqual",
                  "attribute": "lines",
                  "value": 2
                }
              }
            ]
          }
        }

* *rectangle*: vértices del grafo correspondientes a las celdas que forman un rectángulo. Por ejemplo, para una región que incluye las celdas (0,0),(0,1),(0,2),(1,0),(1,1),(1,2) se puede definir:

    "region": {
        "type": "rectangle",
        "rectangle": {
          "r_min": 0,
          "c_min": 0,
          "r_max": 1,
          "c_max": 2
        },
        ...
    }

(Se indican la celda superior izquierda y la inferior derecha)

* *row*: vértices del grafo correspondientes a todas las celdas de una fila. Por ejemplo, para todas las celdas de la fila 0:

    "region": {
        "type": "row",
        "row": 0
        ...
    }

* *column*: igual al anterior, pero para columnas, cambiando "row" por "column".

***

En la seccion "restrictions" definimos cuáles atributos se pueden modificar de cada celda, y cuáles son los valores posibles para cada uno. Acá decimos que el atributo "left" puede modificarse en todas las celdas del tablero y sólo puede tomar los valores "leftVerticalPipe" o "".

	"restrictions": [
		{
		  "attribute": "left",
		  "allowedPositions": [
		    [0, 0], [0, 1], [0, 2], [1, 0], [1, 1], [1, 2], [2, 0], [2, 1], [2, 2]
		  ],
		  "allowedValues": [
		    "true",
		    "false"
		  ]
		},
		...
	]

***

La parte visual de los juegos, cómo se ve cada celda, depende de los atributos de la misma. A partir de los atributos de cada celda, se determina qué imágenes se graficarán en la región de la pantalla correspondiente a la celda. Por lo tanto, todos los atributos que deban ser visibles al jugador deben estár incluidos en el archivo *images.json* y se debe definir cómo se verá cada valor de cada atributo. Para información específica sobre este tema, ir a [Vista](https://github.com/TP0602-03/grupo-03/wiki/Vista).