El trabajo se ha realizado con el fin de poder organizar y tratar los datos sobre la generación de energías durante los años 2021 y 2022. Los datos venían guardados en un fichero .csv del cual los hemos tenido que extraer y ordenar para poder trabajar de forma adecuada.

Para la obtención de estos datos hay que abrir el archivo en modo lectura “datos=fopen("generacion_por_tecnologias_21_22_puntos_simplificado.csv", "r")”, si no se puede abrir correctamente se muestra un mensaje de archivo no abierto.
a continuación hemos inicializado una matriz tridimensional “matrizdatos” en la cual se inicializan todos los elementos en 0 y es donde almacenaremos los elementos del archivo.

Después se crea un bucle while hasta el final del archivo “ while (!feof(datos))” donde se leen los caracteres del archivo y se guardan en la variable “c”.
Si “c” es una , se asigna un 0 al elemento correspondiente de la matriz “matrizdatos” y se suma uno a “numcomas”, si “numcomas” es mayor que “maxcomas” esta se actualiza y “i” se iguala a 0.
Si “c” es \n significa que se ha llegado al final de una línea en el archivo y se suma 1 a “n” para pasar de fila también en la matriz “matrizdatos” y “numcomas” e “i” se igualan a 0.
Si “c” no es una , ni \n significa que ha leido un carácter válido por lo tanto lo almacena en la matriz “matrizdatos” y se suma 1 a “i”. Una vez completada la lectura se cierra el archivo “fclose(datos)”.

Para poder trabajar con esos datos es necesario que estén en forma de números, para ello se realiza un bucle “for” donde cada elemento numérico de la matriz “matrizdatos” pasan a número real con la función “atof” y se guardan en otra matriz en la cual solo tiene los datos “matriz”.

Una vez completada la recogida de datos creamos un menú de opciones con “swich-case” en el cual mostraremos al usuario todas las opciones del programa a la cual se le asigna un un numero y es el usuario el cual tiene que elegir, este menú se repite hasta que el usuario elija la opción de fin.

La primera opción del menú es la muestra de datos en el cual se crea un bucle “for” anidado donde se muestran todos los elementos de la matriz “matriz”.

La segunda opción sirve para calcular el beneficio que genera cada tipo de energía, para ello es importante saber que en España el Kw/h está en torno a 0,12€.
Primero se llama a la función “beneficioaprox” en la cual se crea un bucle anidado en el cual la suma de todos los elementos multiplicados por 0,12 de cada fila de la matriz “matriz” se guardan en el vector “beneficio”. Después se muestra el nombre de cada energía usando la matriz “matrizdatos” y a su lado el beneficio total obtenido usando el vector “beneficio”.
La siguiente opción del menú es el consumo de energía por mes. Para ello se muestra otro menú de con la misma estructura que el principal en el cual se muestran todos los tipos de energía enumeradas y es el usuario el cual elige de qué tipo de energía quiere ver su consumo en todos los meses. 
A continuación se utiliza un doble bucle “for” para recorrer los meses con la variable “j” utilizando la matriz “matriz” y la variable “k” para los nombres de cada energía utilizando la matriz “matrizdatos” y mostrar el nombre de cada energía junto a su consumo de cada mes.

La cuarta opción del menú principal es el cálculo de la media de energía producida por mes de cada energía.
Para ello se llama a la función “calculomedia” en donde hay un bucle anidado para recorres las filas y columnas de la matriz “matriz” , en el bucle se suman todos los elementos de una fila de la matriz “matriz” y se divide entre el número de elementos para guardarlos en el vector “media” en el cual cada elemento es la media de energía consumida por mes de cada una de las energías.
Por último se utiliza un bucle “for” para imprimir el nombre de cada energía usando la matriz “matrizdatos” y a su lado la media usando el vector “media”.

La siguiente opción sirve para ordenar de mayor a menor el consumo de cada energía. Para ello se llama a la función ordenar donde se utiliza un bucle “for” anidado para recorrer las filas y columnas de la matriz “matriz”, dentro del primer bucle se acumulan la suma de los elementos de una fila en el vector “suma” que se copia al vector “orden” en el cual se ordenan todos sus elementos de forma descendente utilizando un bucle anidado que va comparando los elementos de este vector con el elemento siguiente y cambiandolos si fuera necesario.
Después se muestran los resultados ya en orden junto a su correspondiente tipo de energía.

La última opción del menú es el cálculo de la media de residuos producidos al mes.
Esto se realiza igual que el cálculo de la media de energías pero solo se utilizan las dos últimas filas de la matriz “matriz” las cuales corresponden a los dos tipos de residuos

Por último al final de cada opción del menú principal el programa da al usuario la posibilidad de guardar los resultados en otro fichero.
