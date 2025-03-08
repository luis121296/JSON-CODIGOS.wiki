## Controlar 1 interruptor
### 🟢 Cargado en relé
[ENLACE DISCORD]()
* Puerta garaje.
* Apertura y cierre con el mismo botón del mando.
* No puede pararse la apertura o cierre.
* Si se le da al botón mientras se está cerrando, se abre. Si se le da mientras se está abriendo, no hace nada.
* Interruptor virtual (se activa manualmente) para desactivar el interruptor de Casa e impedir aperturas accidentales, lo que no impide que los mandos funciones.
* Registro de aperturas y cierres (`"t":95`). Guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`).

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`

`

  ```json

```

</details>



***
***

<details>
  <summary><b>NO USADOS<b></summary>

### 🔴 Cargado en GitHub RavenSystem
[ENLACE GITHUB](https://github.com/RavenSystem/esp-homekit-devices/wiki/shelly-devices)
* Puerta garaje.
* Tarda 18 segundos en abrir/cerrar.

```json
{"c":{"io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"r":[[7,0,1.5],[7,1,0.5],[7,1,2]]},"3":{"a":2},"b":[[10]],"es":[{"t":22,"h":2,"n":5,"g":3,"j":10}]}]}
```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`
{"c":{"io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"r":[[7,0,1.5],[7,1,0.5],[7,1,2]]},"3":{"a":2},"b":[[10]],"es":[{"t":22,"h":2,"n":5,"g":3,"j":10}]}]}
`

```json
{
  "c":{
    "io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],
    "l":0,"b":[[1,5]]
  },
  "a":[{
    "t":40,
    "d":18,
    "0":{"r":[[7,1,0.5]]},
    "1":{"a":0},
    "2":{"r":[[7,0,1.5],[7,1,0.5],[7,1,2]]},
    "3":{"a":2},
    "b":[[10]],
    "es":[
      {"t":22,"h":2,"n":5,"g":3,"j":10}
     ]
  }]
}
```

</details>
</details>



***
***