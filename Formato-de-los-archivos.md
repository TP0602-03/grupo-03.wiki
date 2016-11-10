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

