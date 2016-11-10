Tomando como ejemplo el archivo slitherlink.json, vemos cómo es la estructura del archivo y qué significa cada cosa:

Aquí definimos el nombre del juego y el tamaño del tablero (cantidad de celdas a lo ancho y a lo alto).

     "name": "Slitherlink",
     "size": {
         "width": 3,
         "height": 3
     },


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