# Descripción detallada de los algoritmos desarrollados

- QuickSort 

El primer algoritmo que se utilizó fue el quicksort el cual se utilizó para lograr ordenar los individuos de una población según el fitness que poseen para así poder elegirlos a la hora de hacer el cruce entre individuos de una población. Entonces el quicksort nos permitió ordenar estos individuos de manera que cuando se hace el cruce se hacen con los individuos que poseen mejor fitness.

- Fitness

Implementamos un algoritmo de fitness el cual consiste en encontrar coincidencias entre los genes del target y el individuo con uno de sus canales, al encontrarse alguna, el multiplicador se incrementará en 1, aumentando el fit. Así generan el fitness de los individuos. 

![](https://github.com/PabloRamosM/PagesTareaCorta/blob/main/fitness.jpeg)

- Crossover
 
Además también implementamos un algoritmo de crossovers, este buscará alguna coincidencia entre alguno de los padres con respecto al objetivo, al encontrarse, esta tendrá una alta probabilidad de mantenerse para el hijo, de no encontrarse una coincidencia, aleatoriamente se añadirá un genoma de alguno de los padres.



- Mutate 

Por último tenemos el algoritmo de mutate este algoritmo recorrerá cada gen y le asignará un valor aleatorio, si este es igual al preestablecido, entonces ese gen tendrá una mutación

![](https://github.com/PabloRamosM/PagesTareaCorta/blob/main/mutate.jpeg)