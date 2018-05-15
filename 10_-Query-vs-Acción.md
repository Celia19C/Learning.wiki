## Query
Una función que siempre quieres que te devuelva algo, quieres un resultado. Tiene _return_.
```javascript
function square(number) {
  return number * number;
};
```

## Acción
Una función que **modifica** algo pero no devuelve nada. No tiene _return_ (devolvería _undefined_ al no tener _return_).
```javascript
//Un objeto con 2 propiedades en donde vamos a guardar un array de nombres y un array de números.
let score = { 
        names:
            [],
        points:
            []
};

//Esta función guarda la información en el objeto anterior, pero no devuelve nada.
function saveScoreAndName() { 
   let name = document.querySelector('#inputNameId').value; //Valor del input con el nombre
        
   score.names.push(name);
   let listNames = score.names;
  
   score.points.push(totalPoints);
   let sumPoints = score.points;
};
```
