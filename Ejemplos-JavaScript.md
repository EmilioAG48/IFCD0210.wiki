### --------------- Pulsadores con Div`s --------------------  
en este vídeo además explica (preventdefault) y temas relacionados con (addeventlistener);  

https://www.youtube.com/watch?v=UVPnw_APpAk&list=PLROIqh_5RZeBAnmi0rqLkyZIAVmT5lZxG&index=28  
https://github.com/DorianDesings/js2018/commit/ebb02be43aedff10f707643b2e6fce17d766e8ad  

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <title>Objeto evento</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <div id="gallery" class="gallery">
      <div class="gallery__item">1</div>
      <div class="gallery__item">2</div>
      <div class="gallery__item">3</div>
      <div class="gallery__item">4</div>
      <div class="gallery__item">5</div>
      <div class="gallery__item">6</div>
      <div class="gallery__item">7</div>
      <div class="gallery__item">8</div>
      <div class="gallery__item">9</div>
    </div>

    <script src="scripts.js"></script>
  </body>
</html>
```

***

```javascript
const gallery = document.getElementById('gallery')
gallery.addEventListener('click', (e) => {
    e.target.classList.add('red')
})
```

***

```css
.gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-gap: 10px;
}

.gallery__item {
    display: flex;
    justify-content: center;
    align-items: center;
    border: 1px solid black;
    cursor: pointer;
}

.red {
    background: red;
}
```

***

 ### ------------------ Rellenar lista (ul, ol) desde JavaScript a partir de una ARRAY ------------
```javascript

// En el HTML debo tener declarado este <div> el <ol> con su id.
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
### //DOM. Rellenar elemento (select) a partir de una array
```javascript

// < h1 id = "title" > DOM - Crear e insertar elementos I < /h1> <--- declarar esto si quiero modificarl mas abajo.
//     select id = "daysSelect" > < /select> <--- debo tener esta declaracion para poder añadir la (option).

const rellenarSelect = () => {
    // Esto no es más que para cambiar el texto del h1. es opcional.
    title.innerHTML = 'DOM - insertar option en elemento select'

    // Declaro y relleno una array;
    const days = ['Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado', 'Domingo']

    // obtengo el (selector) donde voy a insertar los valores (option)
    const selectDays = document.getElementById('daysSelect')
    //--------------------------------------------------------------------
    // creo el fragmento donde voy a insertar los (option), para almacenarlos antes de displayarlos todos juntos.
    // y acontinuacion con un for los voy añadiendo.
    const fragment = document.createDocumentFragment()

    for (const day of days) {
        const selectItem = document.createElement('OPTION')

        // selectItem.setAttribute('value', day.toLowerCase()) // esta funcion asi no hace minusculas.

        // selectItem.textContent = day // esto deberia estar con su linea de arriba pero no hace lowerCase.
        selectItem.textContent = day.toLowerCase() // he probado esto y asi si hace lowercase.
        fragment.appendChild(selectItem)
    }
    //---------------------------------------------------------------------------
    // finalmente inserto de una sola vez todo el contenido.
    selectDays.appendChild(fragment);
}
rellenarSelect();
```
***
### ---------------- Concatenar texto con una funcion JavaScript  -------------------

```javascript

//  esta subrutina recibe dos cadenas de texto y las displaya en la consola concatenadas.

const divJS = document.getElementById("javascript");

const concatenarStrings = (cadena1, cadena2) => {
    let mensaje = "";
    mensaje = cadena1 + " " + cadena2;
    console.log(mensaje.toLowerCase());
};

concatenarStrings("Hola", "Focyl");
```

***
### -------------- Comparar dos números -------------------------
```javascript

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

***
### // -------- Crear OBJETO con datos (película o libro favorito, etc) displayar sus datos. ----

```javascript

//   < div id = "divJS" >  ------------ en html debo tener declarado este div con su id.
//   </div>

const rellenarPeliFav = () => {
    const peliculaFav = {
        title: "Baby Driver",
        director: "Mustang",
        year: 1969,
        duration: 145,
        img: "https://www.nacionrex.com/__export/1513982279509/sites/debate/img/2017/12/22/baby_driver_poster.jpg_458947530.jpg",
        genre: "scifi",
    };

    const parrafoPelicula = document.createElement("P");
    parrafoPelicula.innerHTML = `Mi película favorita es <strong>${peliculaFav.title}</strong> cuyo director es <em>${peliculaFav.director}
</em> su duraccion es <span class="pelicula">${peliculaFav.duration}</span><br>
<img src="${peliculaFav.img}" alt="${peliculaFav.title}">
`;

    divJS.appendChild(parrafoPelicula);
};

rellenarPeliFav();
```
***

### // Crear una CLASE para calcular el área, instanciarla y displayar creando un elemento (p).

```javascript

//   < div id = "divJS" >  ------------ en html debo tener declarado este div con su id.
//   </div>

class Figura {
    constructor(tipo, altura, anchura) {
        this.tipo = tipo;
        this.altura = altura;
        this.anchura = anchura;
    }

    calcularArea() {
        return this.altura * this.anchura;
    }
    imprimir() {
        return `Soy un ${this.tipo} mi anchura es ${this.anchura} y mi altura es ${this.altura}.`;
    }
}

const rectangulo = new Figura("rectangulo", 12, 48);

const parrafoObjeto = document.createElement("P");

let mensajeObjeto = rectangulo.imprimir();
mensajeObjeto += ` mi area es igual a ${rectangulo.calcularArea()}`;
parrafoObjeto.textContent = mensajeObjeto;

divJS.appendChild(parrafoObjeto);

```

***
