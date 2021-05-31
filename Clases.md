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
