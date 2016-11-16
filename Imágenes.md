Los atributos de las celdas definidos en los archivos Json de los juegos son necesarios para, además del chequeo de las reglas, la parte visual del juego. En el archivo *images.json*, hay un array de la forma:

    [
        {"attribute":"num",
         "images":[
             {"value":1,"image":"_1"},
             {"value":2,"image":"_2"},
             ...
                  ]
        },
        ...
    ]

Cada elemento de este array indica para cada atributo, cómo se verá reflejado en la vista para cada valor que tome. Es decir, en el lugar de cada celda, se graficarán las imágenes correspondientes a sus atributos y los valores de esos atributos. En el ejemplo anterior, decimos que para el valor *1* del atributo *"num"*, se utilizará la imagen *"_1"*, para el valor *2*, se utilizará la imagen *"_2"*, etc.

Cuando una celda tiene varios atributos, todas las imágenes para cada uno de ellos serán superpuestos, es por esto que las imágenes utilizadas deberán ser "transparentes". Las imágenes deberán encontrarse en el directorio *gameFiles/images*, y estar en formato .PNG y tener un tamaño de 128 x 128 px. (No se debe incluir la extensión .png a los valores del atributo "image")

Veamos un ejemplo:

En el juego [country.json](https://github.com/TP0602-03/grupo-03/blob/master/gameFiles/country.json), las celdas tienen el atributo "lines" editable, con los siguientes valores posibles: "se","ne","nw","sw","ns","we","". En la seccion "cells" tenemos además que la celda en la fila 0, columna 0, tiene el atributo "num" con el valor *2*, y el atributo "regionRight" con el valor "true". (Solo "lines" es editable).

Por otro lado, en [images.json](https://github.com/TP0602-03/grupo-03/blob/master/gameFiles/images.json), tenemos lo siguiente:

    {
        "attribute": "num",
        "values": [
          {
            "value": "0",
            "image": "_0"
          },
          {
            "value": "1",
            "image": "_1"
          },
          {
            "value": "2",
            "image": "_2"
          },
          {
            "value": "3",
            "image": "_3"
          },
          {
            "value": "4",
            "image": "_4"
          },
          {
            "value": "5",
            "image": "_5"
          },
          {
            "value": "6",
            "image": "_6"
          },
          {
            "value": "7",
            "image": "_7"
          },
          {
            "value": "8",
            "image": "_8"
          },
          {
            "value": "9",
            "image": "_9"
          },
          {
            "value": "",
            "image": "NullContent"
          }
        ]
      }


     {
        "attribute": "lines",
        "values": [
          {
            "value": "se",
            "image": "southEastPipe"
          },
          {
            "value": "ne",
            "image": "northEastPipe"
          },
          {
            "value": "nw",
            "image": "northWestPipe"
          },
          {
            "value": "sw",
            "image": "southWestPipe"
          },
          {
            "value": "ns",
            "image": "midVerticalPipe"
          },
          {
            "value": "we",
            "image": "midHorizontalPipe"
          },
          {
            "value": "",
            "image": "NullContent"
          },
          {
            "value": "black",
            "image": "black_1"
          }
        ]
      }


      {
        "attribute": "regionRight",
        "values": [
          {
            "value": "true",
            "image": "regionRight"
          }
        ]
      }

Para la celda (0,0), entonces, si se selecciona la siguiente jugada en la vista del juego

![](https://github.com/TP0602-03/grupo-03/blob/master/gameFiles/images/northEastPipe.png)

esto equivale a setear el atributo "lines" de la celda a "northEastPipe". Por lo tanto, de acuerdo a *images.json*, se utilizará la imagen *northEastPipe.png*, que se encuentra en *gameFiles/images*. Además esta celda también tiene el atributo "num" con valor 2, por lo que también se verá la imagen *_2.png*, y "regionRight" con valor "true", correspondiente a la imagen *regionRight.png*. Superponiendo las siguientes imágenes:

lines = northEastPipe

![lines = northEastPipe](https://github.com/TP0602-03/grupo-03/blob/master/gameFiles/images/northEastPipe.png)

num = 2

![num = 2](https://github.com/TP0602-03/grupo-03/blob/master/gameFiles/images/_2.png)

rightRegion = true


![rightRegion = true](https://github.com/TP0602-03/grupo-03/blob/master/gameFiles/images/regionRight.png)

el resultado final será el siguiente:

![celda de ejemplo](https://github.com/TP0602-03/grupo-03/blob/master/gameFiles/images/sampleCell.png)

(Es *muy importante* que las imágenes tengan transparencia porque si no la última imagen dibujada va a tapar a las demás)

