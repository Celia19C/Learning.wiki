## Copiar
Cuando trabajamos con **valores primitivos**, si asignamos a una variable otra con valor primitivo, esta crea una copia de la original. Si modificas el original, la copia no cambiará, ya que es otro ente diferente ahora. Y viceversa, aunque cambies la copia el original no varía.
Este ejemplo es con números, pero lo mismo ocurrirá con el resto de primitivos (**números, cadenas, booleanos, _undefined_ y _null_**)
```javascript 
let age = 100;
let age2 = age;
console.log(age, age2);
 => 100 100

age = 200;
console.log(age, age2);
 => 200 100 //modificamos age y age2 no cambia
```
## Referenciar 
Cuando trabajamos con arrays la cosa cambia. Si seguimos el mismo proceso que con los primitivos, lo que estaremos haciendo sera referenciando, apuntar al mismo sitio, no crear una copia. Por lo que cualquier cambio que hagamos tanto en el original como en el nuevo, modificará los dos **arrays**.
```javascript
const players = ['Wes', 'Sarah', 'Ryan', 'Poopy'];

//seguimos el mismo proceso que con el ejemplo de los números
const team = players;
console.log(players, team);
 => ['Wes', 'Sarah', 'Ryan', 'Poopy'] ['Wes', 'Sarah', 'Ryan', 'Poopy'] 

//imagina que ahora queremos cambiar el nombre Poopy del nuevo array creado team
team[3] = 'Lux'
console.log(players, team)
  => ['Wes', 'Sarah', 'Ryan', 'Lux'] ['Wes', 'Sarah', 'Ryan', 'Lux'] 
//hemos modificado los dos arrays, players y team
```
Esto mismo ocurre también con los **objetos**.
```javascript
const person = {
    name: 'Wes Bos',
    age: 80
};

const captain = person;
captain.number = 99;        
console.log(person, captain);
 => {name: 'Wes Bos', age: 99} {name: 'Wes Bos', age: 99} 
//se añade a los dos porque no es una copia, sino que hace referencia al original y lo añade
```
## Copiar un array
¿Qué podemos hacer para crear una copia de un array?
Si queremos copiar array tenemos varias opciones:
- **slice()**: Esta función creaba una copia de determinados elementos de una array indicándole el punto de inicio y el de final dentro del paréntesis, pero si no se le índica hace una copia de todo el array.
```javascript
const players = ['Wes', 'Sarah', 'Ryan', 'Poopy'];
const team2 = players.slice() //haces una copia del array original
```
- **concat()**: Crea un array a partir del que le dices entre paréntesis.
```javascript
const players = ['Wes', 'Sarah', 'Ryan', 'Poopy'];
const team3= [].concat(players);
```
- **Array.from()**: se crea un array nuevo copia del que se le índica entre paréntesis.
```javascript
const players = ['Wes', 'Sarah', 'Ryan', 'Poopy'];
const team5 = Array.from (players);
```
- **_Spread_** de ES6: Dentro de unos corchetes escribes puntos suspensivos y después el nombre del array que quieres copiar.
```javascript
const players = ['Wes', 'Sarah', 'Ryan', 'Poopy'];
const team4 = [...players]; 
```
## Copiar un objeto
¿Qué podemos hacer para crear una copia de un objeto? La manera que tenemos de copiar un objeto es utilizando **Object.assign()**. Esto lo que hace es que crea un objeto, que se lo pasamos vacío como primer parámetro, y como segundo le pasamos el array que queremos copiar. Si le queremos cambiar o añadir propiedades a la vez que creamos la copia, podemos hacerlo pasándoselo como tercer parámetro.
```javascript
const person = {
    name: 'Wes Bos',
    age: 80
};

const cap2 = Object.assign({}, person); // cap2 ya es una copia de person

const cap2 = Object.assign({}, person, {number: 99, age: 12});
console.log(cap2, person)
 => {name: "Wes Bos", age: 12, number: 99} {name: "Wes Bos", age: 80}
//tenemos la copia con las propiedades y métodos diferentes que le hemos indicado y el objeto original sigue intacto
```
Cuando hacemos esta copia de un obejto, estamos haciendo una **copia superficial**. Es decir, que si tuviéramos un objeto dentro del objeto esto no serviría, haría una referencia de ese objeto interno. Lo que tendríamos que hacer en ese caso es una **copia profunda**, un **_deepClone_**. Esto lo hacemos con **JSON.parse(JSON.stringify())**

Primero, convertimos en una cadena el objeto completo mediante JSON.stringify() para copiarlo, escribiendo en el paréntesis el nombre del objeto a copiar. Y después convertimos esa cadena copiada en objeto, lo _parseamos_ con JSON.parse().
```javascript
const wes = {
    name: 'Wes',
    age: 100,
    social: {
        twitter: '@wesbos',
        facebook: 'wesbos.developer'
    }
}

const wes2 = JSON.parse(JSON.stringify(wes)) 
//convierte el objeto en una cadena, la copia y luego la convierte a objeto, la parsea
```



