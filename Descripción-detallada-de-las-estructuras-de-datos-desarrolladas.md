# Descripción detallada de las estructuras de datos desarrolladas

En el proyecto se usaron estas estructuras de datos:

- Vec3b

La estructura de datos Vec3b pertenece a la biblioteca de OpenCV en donde se comporta similarmente a un vector normal pero la diferencia está en la que es un vector con tres entradas de bytes de tal forma que ahí viene su nombre en inglés “vector with 3 byte entries”. 
El Vec3b se usó para representar los genes de los individuos debido a que así podemos representar mediante mediante una tripleta de colores RGB el individuo, además cada entrada de la tripleta acepta los valores de 0-255 permitiéndonos hacer una representación de tipo RGB de los individuos.

La razón del porqué se usó esa estructura tan particular se debe a que permite representar los genes de los individuos mediante una tripleta RGB por lo cual nos permite representar gran cantidad de colores y también nos permite modificar esa tripleta para que los colores del individuo convergen con los colores y patrones de la imagen,además nos permite aplicar los conceptos de cruce, mutación,inversión y selección debido a la facilidad la cual se puede manejar el Vec3b de OpenCV, esta fue una de la razones del porqué elegimos trabajar con esta estructura de datos. 

Algunos ejemplos de implementación

Scrrenshot 1 | Scrrenshot 2
:----------: | :--------:
![](https://github.com/PabloRamosM/PagesTareaCorta/blob/main/1.png) | ![](https://github.com/PabloRamosM/PagesTareaCorta/blob/main/3.png)

Vemos como en el método de fitness podemos modificar de manera sencilla la tripleta de Vec3b de los genes.

- Punteros

El puntero target: Es un puntero que alberga como una matriz la información,del objetivo para el fitness. Luego está el puntero llamado genes el cual es es un puntero que almacena cada matriz de datos de los individuos.  Luego está el puntero llamado n_genes el cual almacena la información de la nueva generación. Por último está el puntero llamado population el cual almacena cada individuo de una población.

Scrrenshot 1 | Scrrenshot 2
:----------: | :--------:
![](https://github.com/PabloRamosM/PagesTareaCorta/blob/main/12.jpeg) | ![](https://github.com/PabloRamosM/PagesTareaCorta/blob/main/13.jpeg)