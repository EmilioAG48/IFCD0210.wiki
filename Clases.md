``` javascript
class insecto {
  constructor() {}
}

class abeja {
  constructor(pAlas, pPatas, pTypo, pFunciones, pVida) {
    this.alas = pAlas;
    this.patas = pPatas;
    this.typo = pTypo;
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

const saltamontes = new abeja(2, 6, "volador", "polinizar", 1);
```

***
