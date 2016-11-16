#Trabajo Practico de la materia Técnicas de Diseño de la Facultad de Ingeniería de Buenos Aires.

#Integrantes
- Christian Pedersen
- Manuel Battan
- Sebastian Elizalde
- Martin Volpe
- Jonathan Moguilevsky
- Luciano Raineri Marchina


#Introducción
El trabajo se basa en el desarrollo de un motor de creación de juegos de tipo Nikoli. Permite, a partir de un archivo de configuración generar juegos de dicho estilo.

Ademas, incluye una interfaz gráfica para poder visualizar los juegos generados e interactuar con los mismos para probarlos.

El software se logro de forma tal de proveer la mayor libertad posible a la hora de definir los juegos y que todo se configure a partir de un archivo, sin necesidad de modificar el código fuente del motor.

Ejemplos de juegos posibles a desarrollar con el mismo son:
- Sudoku
- Kakuro
- Inshi No Heya
- Country Road
- SlitherLink
- Gokigen Noname

 

# Archivo de configuración
## Reglas
## Tablero
## Celdas
## Atributos
## Editables
## Restricciones
En el archivo se deben definir las "restricciones", refiriéndose a las celdas que se pueden editar y los valores que se admiten dichas celdas.

Por ejemplo, en un Sudoku de 3x3:
```json
    restrictions ": [ {
        "attribute": "num",
        "allowedPositions": [
	    [0, 3],
	    [1, 0],
	    [1, 2],
	    [1, 3],
	    [2, 0],
	    [2, 1],
	    [2, 3],
	    [3, 0]
        ],
        "allowedValues": ["1", "2", "3", "4", "5", "6", "7", "8", "9"]
    }]
```
Donde todas las celdas son editables excepto las que contienen los hints y donde el atributo que se puede editar es el "num" con valores de 1 a 9.
Si hubiera mas atributos editables, se debe definir por cada uno un JsonObject en "restrictions" que contenga las celdas donde se puede editar y sus valores posibles.



## Regiones

# Agregar nuevos juegos

## Interfaz Gráfica

[Nikoli](https://en.wikipedia.org/wiki/Nikoli)
