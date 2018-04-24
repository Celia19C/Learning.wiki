2. 
**Variable libre**: Variable que está definida fuera de una función.

**Función pura**: Toda la información que necesita está dentro de su scope, ya sea como variable definida ahí o como argumento.

**Clousure**: Es una función que utiliza información que no está en su scope, es decir, contiene variables libres. La información que necesita está fuera de la función.

![](https://github.com/Celia19C/Learning/blob/master/Captura%20de%20pantalla%20de%202018-04-24%2014-19-36.png)

- Cuando redefinimos una variable es como si fuera una variable nueva. Si la redefinimos dentro de una función solamente existirá con ese valor en el scope de esa función.
- Cuantas menos variable globales tengamos, mejor. 
- Es más conveniente que se repita la variable como parámetro para que sea una función pura, aunque repitamos la variable.
- Pasar un argumento es exactamente igual que definir la variable dentro de la función.
- En ES6 hay scope a nivel de bloque, es decir, si haces un _if_ dentro de una función el _if_ tiene su propio scope. En ES5 no.
  
![ES6/ES5](https://github.com/Celia19C/Learning/blob/master/Captura%20de%20pantalla%20de%202018-04-24%2014-25-57.png)