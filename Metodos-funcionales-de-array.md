4.

### Map
Nos permite aplicar una función a todos los elementos de un array y devuelve otro array de la misma longitud con los resultados de aplicar esa función sobre cada elemento. Realiza como un bucle for.

Por ejemplo, tenemos un array con nombres _names_ y queremos obtener otro array con los nombres en mayúscula _capitalNames_:

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/map.png)

Pintaría

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/consomap.png)

### Filter

Nos filtra un array según el criterio dado y nos devuelve otro array de igual o menor longitud que el original. Funciona de forma muy parecida a map ya que toma como único argumento una función que se aplica sobre cada elemento del array. Si al ejecutar la función sobre un elemento esa función devuelve true el elemento se mantiene en el array de resultados, pero si es false, no se meterá. Por tanto, el array que crea filter va a tener como máximo los elementos del original y como mínimo estará vacío.

Por ejemplo, tenemos el array de nombre de antes, y vamos quedarnos sólo con los que tengan 7 letras o más:

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/filter.png)

Pintaría

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/consofilter.png)

### Reduce
Nos permite realizar cálculos o acciones que requieran utilizar varios elementos de un array. A diferencia de map o filter el resultado de reduce no es un array sino un valor. Aplica una función a un acumulador y a cada valor de un array para reducirlo a un único valor. 

Por ejemplo, queremos calcular la suma de los años que han vivido estos inventores.

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/reduce.png)

Pintaría

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/consoreduce.png)

### Sort
Nos permite ordenar los elementos de un array. Es diferente de los anteriores en que, en lugar de devolver un nuevo array, modifica directamente el array original.

Para ordenar valores que son cadenas, no es necesario usar ninguna función de ordenación ya que por defecto sort ordena los elementos de un array alfabéticamente. En el ejemplo de los nombres, sería simplemente así: names.sort().

Si queremos realizar otro tipo de orden, tendremos que pasar al método sort una función que sepa qué hacer para ordenar 2 elementos. Esta función toma 2 parámetros (a y b) que son 2 elementos cualquiera del array y tenemos que devolver:
- un número negativo si queremos que _a_ se posicione antes que _b_ en el array
- un número positivo si queremos que _b_ se posicione antes que _a_ en el array
- cero si queremos se comporten como valores iguales y en la ordenación aparezcan juntos.

Entonces, en el ejemplo anterior de los inventores, si queremos ordenarlos por orden de nacimiento, del más antiguo al más contemporáneo, haremos lo siguiente:

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/sort.png)

Pintaría

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/consosort.png)