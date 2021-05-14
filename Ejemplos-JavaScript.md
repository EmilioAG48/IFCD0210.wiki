 ### ------------------ RELLENAR LISTA (ul, ol) DESDE JAVASCRIPT.  a partir de una ARRAY ------------
```javascript


// En el HTML debo tener esta declaración.
// <div>   <------- Si a esta div le declaramos una clase, en css le podemos asignar color y tamaño por ejemplo.
//   <ol id='ejercicio4'></ul>
// </div>

const rellenarUl = () => {
    //Declaro el array con los deportes
    const deportes = ["baloncesto", "tenis", "volleyball", "futbol", "pingpong"];
    // Creo un fragmento para añadir los LI que hago
    const fragment = document.createDocumentFragment();

    //Uso un bucle for porque es un numero limitado de elementos
    //Uso un bucleo for of porque iterar todo el array
    for (const deporte of deportes) {
        //Para cada item creo un LI
        const itemList = document.createElement("LI");
        //Igualo el contenido del LI a al deporte (String) correspondiente
        itemList.textContent = deporte;
        //Añado el LI al Fragmento
        fragment.appendChild(itemList);
    }

    // Obtengo el UL donde voy inserlar los LI
    const ulEjer4 = document.getElementById("ejercicio4");
    //Inserto el fragmento
    ulEjer4.appendChild(fragment);
};

rellenarUl();
```

***
### // ---------------- CONCATENAR TEXTO  CON UNA FUNCION DE JAVASCRIPT -------------------

```javascript

//  esta subrutina recibe dos cadenas de texto y las displaya en la consola concatenadas.

const divJS = document.getElementById("javascript");

// Ejercicio 2
const concatenarStrings = (cadena1, cadena2) => {
    let mensaje = "";
    mensaje = cadena1 + " " + cadena2;
    console.log(mensaje.toLowerCase());
};

concatenarStrings("Hola", "Focyl");
```

***

```javascript
// ------- COMPARAR DOS NUMEROS Y DISPLAYAR SI SON IGUALES,MAYOR,MENOR QUE EL OTRO.

const compararNumeros = () => {
    let num1 = parseInt(prompt("Introduce numero1"));
    let num2 = parseInt(prompt("Introduce numero2"));

    if (num1 === num2) {
        alert(`${num1} es igual a ${num2}`);
    } else if (num1 > num2) {
        alert(`${num1} es mayor que ${num2}`);
    } else {
        alert(`${num1} es menor que ${num2}`);
    }
};
compararNumeros();
```