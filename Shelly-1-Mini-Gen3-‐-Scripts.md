## Controlar garaje
### 🟢 Cargado en relé
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1348624955725582336)
* Puerta garaje.
* Apertura y cierre con el mismo botón del mando en 18 segundos (`"d":18`) (incluir sin decimales).
* No puede pararse la apertura o cierre.
* Si se le da al botón mientras se está cerrando, se abre. Si se le da mientras se está abriendo, no hace nada.
* Interruptor virtual (se activa manualmente) para desactivar el interruptor de Casa e impedir aperturas accidentales, lo que no impide que los mandos funcionen.
* Registro de aperturas y cierres (`"t":95`). Guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`).
* No tiene declarado el sensor de puerta cerrada por lo que puede no mostrar el estado verdadero en Casa si se intercalan distintos tipos de apertura.

```json
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"b":[[10]],"es":[{"s":5,"0":{"m":[[1,-10000]]},"1":{"m":[[1,-10001]]}},{"t":22,"h":2,"n":5,"g":3,"j":10},{"t":95,"x":0,"h":[1,0,1]}]}]}
```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"b":[[10]],"es":[{"s":5,"0":{"m":[[1,-10000]]},"1":{"m":[[1,-10001]]}},{"t":22,"h":2,"n":5,"g":3,"j":10},{"t":95,"x":0,"h":[1,0,1]}]}]}
`

</details>



### 🟢 Cargado en relé
[ENLACE DISCORD]()
* Puerta garaje.
* Apertura y cierre con el mismo botón del mando en 18 segundos (`"d":18`) (incluir sin decimales).
* No puede pararse la apertura o cierre.
* Si se le da al botón mientras se está cerrando, se abre. Si se le da mientras se está abriendo, no hace nada.
* Interruptor virtual (se activa manualmente) para desactivar el interruptor de Casa e impedir aperturas accidentales, lo que no impide que los mandos funcionen.
* Registro de aperturas y cierres (`"t":95`). Guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`).
* Tiene declarado el sensor de puerta cerrada por lo que puede no mostrar el estado verdadero en Casa si se intercalan distintos tipos de apertura. Separado máximo 2-3 mm.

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