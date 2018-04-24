3.

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/ejer2.png)


Tenemos esta función con dos parámetros que nos devuelve otra función con un parámetro, que a su vez nos devuelve otra cosa. Si analizamos lo que nos devuelve la función interna, nos damos cuenta de que a y b son funciones, es decir, los 2 parámetros de la función compose son también funciones (esto lo sabemos porque van seguidas de paréntesis en el return). Una vez entendido eso, vamos a sustituir cada parámetro.

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/ejer2a.png)

Ya tenemos los parámetros definidos. Ahora los sustituimos al invocarla e invocamos a la función interna también (se puede hacer dentro de la primera función, al final; o fuera, después de invocar la función compose). Teniendo en cuenta que las funciones se resuelven de dentro para fuera, el resultado total sería 8.

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/ejer2bee.png)

******

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/ejer1.png)

Esto es lo que se llama una **función recursiva**, una función que se llama a si misma.

Cuando damos el valor 5 al parámetro nos devuelve false porque cada vez que nos metemos en la función de nuevo, hasta llegar a 0 === 0, tenemos la exclamación delante, por lo tanto, es lo contrario (si es true, lo contrario es false y viceversa). Entonces cada vez que nos vamos metiendo en la función porque el valor sigue sin ser idéntico a 0, se van _acumulando_ las exclamaciones. De esta forma, se llega a que cuando n vale 5 nos devuelve false.
Y, de igual manera cuando n vale 2 las exclamaciones acumuladas acaban por devolver un true. 

Por lo tanto, vemos cómo con los número impares devuelve false y con los pares true. 

En las imágenes se muestra cómo se acumularían las exclamaciones partiendo del true inicial. La imagen de la izquierda corresponde a lo que sucedería al darle el valor 5 a n y la de la derecha dándole el valor 2.

![](https://github.com/Celia19C/Learning/blob/master/wiki-img/ejer1a.png)
![](https://github.com/Celia19C/Learning/blob/master/wiki-img/ejer1b.png)