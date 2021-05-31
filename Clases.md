
### Mi ejercicio  

``` javascript

// clase animales,(insecto, mamiferos).
// hacia abajo: abeja, abeja europea,....
// clases: insectos(abejas), mamiferos(ratas)

class animal {
  constructor(tipo) {
    this.tipo = tipo; // puede ser insecto mamifero...
  }
}

class insecto extends animal {
  constructor(tipo, pPatas, pAlas) {
    super(tipo);
    // this.especie = especie;
    this.patas = pPatas;
    this.alas = pAlas;
  }
}

class abeja extends insecto {
  constructor(tipo, pPatas, pAlas, pFunciones, pVida) {
    super(tipo, pPatas, pAlas);
    this.funciones = pFunciones;
    this.vida = pVida;
  }
  zumbar() {
    return `bzzz`;
  }
  get nPatas() {
    return this.pPatas;
  }
  set nPatas(x) {
    this.nPatas = x;
  }
}

const abejaeuropea = new abeja(insecto, 2, 6, "volador", "polinizar", 1);

```

***

### solucion del profe.  

```javascript  
/**
 *
 *
 * @class Insecto
 */
class Insecto {
  constructor(pNumPatas) {
    this.numPatas = pNumPatas;
  }

  sonido() {
    console.log("xxxx");
  }
}

class Abeja extends Insecto {
  #numAlas;
  #numAntenas;

  /**
   *
   * @param {number} pNumPatas Número de Patas del Insecto
   * @param {number} pNumAlas Número de Alas
   * @param {string} pNumAntenas Numero de Antenas
   */
  constructor(pNumPatas, pNumAlas, pNumAntenas) {
    super(pNumPatas);
    this.#numAlas = pNumAlas;
    this.#numAntenas = pNumAntenas;
  }
  sonido() {
    console.log("bzzzzz");
  }

  get numAlas() {
    return this.#numAlas;
  }

  getNumAntenas() {
    return this.#numAntenas;
  }

  set numAlas(pNumAlas) {
    this.#numAlas = pNumAlas;
  }
}

let abeja = new Abeja(6, 4, 2);
let cucaracha = new Insecto(6);

console.log(abeja.numAlas);
console.log(`El numero de Patas es ${abeja.numPatas}`);
console.log(`El Numero Antenas es ${abeja.numAntenas}`);
console.log(abeja.getNumAntenas());
console.log(cucaracha.sonido());
console.log(abeja.sonido());
abeja.numAlas = 2;
console.log(abeja.numAlas);
```

***
