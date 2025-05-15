## Puerta garaje
### 🟢 Opción 1
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1356905544572600453)
* Puerta garaje.
* Apertura en 18 segundos (`"d":18`) (incluir sin decimales).
* Cierre en 18 segundos (`"c":18`) (incluir sin decimales).
* Si se vuelve a activar mientras se está cerrando, se abre (durante el tiempo `"d"`).
* Interruptor virtual que se activa manualmente para bloquear la manipulación del accesorio `Garaje`. Debe estar apagado para poder actuar sobre `Garaje`.
* Registro de aperturas y cierres (`"t":95`). Guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`).
  * 0: Abierta.
  * 1: Cerrada.
  * 2: Abriendo.
  * 3: Cerrando.
* No tiene declarado el sensor de puerta cerrada, por lo que puede no mostrar el estado verdadero en Casa si se intercalan distintos tipos de apertura. Separadas las 2 partes máximo 2-3 mm.
* Aparece como cerrada automáticamente a los 120 segundos.

```json
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[
{"t":40,"d":18,"0":{"r":[[7,1,0.5]],"m":[[5,1]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"5":{"m":[[5,2]]},"b":[[10]],"es":[
{"s":5,"0":{"m":[[1,-10001]]},"1":{"m":[[1,-10000]]}},
{"t":22,"h":2,"n":5,"g":3,"j":10},
{"t":95,"x":0,"h":[1,0,1]}]},
{"h":0,"xa":0,"i":120,"0":{"m":[[1,11]]}}
]}
```

`
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[
{"t":40,"d":18,"0":{"r":[[7,1,0.5]],"m":[[5,1]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"5":{"m":[[5,2]]},"b":[[10]],"es":[
{"s":5,"0":{"m":[[1,-10001]]},"1":{"m":[[1,-10000]]}},
{"t":22,"h":2,"n":5,"g":3,"j":10},
{"t":95,"x":0,"h":[1,0,1]}]},
{"h":0,"xa":0,"i":120,"0":{"m":[[1,11]]}}
]}
`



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

`
{"c":{"io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"r":[[7,0,1.5],[7,1,0.5],[7,1,2]]},"3":{"a":2},"b":[[10]],"es":[{"t":22,"h":2,"n":5,"g":3,"j":10}]}]}
`

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

```json
{
  "c": {
    "io": [[[7,0],2], [[1],6,1], [[10],6,0,1], [[3],10,0,3]],
    "l": 0,
    "b": [[1,5]]
  },
  "a": [{
      "t": 40,
      "d": 18,                              <- Tiempo de apertura
      "0": { "r": [[7,1,0.5]] },            <- Cerrar una puerta abierta
      "1": { "a": 0 },                      <- Abrir una puerta cerrada
      "2": { "m": [[0,12]] },               <- Cerrar una puerta que se está abriendo
      "3": { "a": 0 },                      <- Abrir una puerta que se está cerrando
      "b": [[10]],
      "es": [
        { "t": 22, "h": 2, "n": 5, "g": 3, "j": 10 }
      ]
    }]
}
```
</details>



***
### 🔴 Opción 1
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1348735952826273903)
* Puerta garaje.
* Apertura en 18 segundos (`"d":18`) (incluir sin decimales).
* Cierre en 18 segundos (`"c":18`) (incluir sin decimales).
* Si se vuelve a activar mientras se está cerrando, se abre (durante el tiempo `"d"`).
* Interruptor virtual que se activa manualmente para bloquear la manipulación del accesorio `Garaje`. Debe estar apagado para poder actuar sobre `Garaje`.
* Registro de aperturas y cierres (`"t":95`). Guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`).
  * 0: Abierta.
  * 1: Cerrada.
  * 2: Abriendo.
  * 3: Cerrando.
* No tiene declarado el sensor de puerta cerrada, por lo que puede no mostrar el estado verdadero en Casa si se intercalan distintos tipos de apertura. Separadas las 2 partes máximo 2-3 mm.

```json
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"c":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"b":[[10]],"es":[{"s":5,"0":{"m":[[1,-10001]]},"1":{"m":[[1,-10000]]}},{"t":22,"h":2,"n":5,"g":3,"j":10},{"t":95,"x":0,"h":[1,0,1]}]}]}
```

`
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"c":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"b":[[10]],"es":[{"s":5,"0":{"m":[[1,-10001]]},"1":{"m":[[1,-10000]]}},{"t":22,"h":2,"n":5,"g":3,"j":10},{"t":95,"x":0,"h":[1,0,1]}]}]}
`

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

```json
{
  "c": {
    "tz": "CET-1CEST-2,M3.5.0/2,M10.5.0/3",
    "io": [[[7,0],2], [[1],6,1], [[10],6,0,1], [[3],10,0,3]],
    "l": 0,
    "b": [[1,5]]
  },
  "a": [{
      "t": 40,
      "d": 18,                              <- Tiempo de apertura
      "c": 18,                              <- Tiempo de cierre (si no está, coge el de apertura)
      "0": { "r": [[7,1,0.5]] },            <- Cerrar una puerta abierta
      "1": { "a": 0 },                      <- Abrir una puerta cerrada
      "2": { "m": [[0,12]] },               <- Cerrar una puerta que se está abriendo
      "3": { "a": 0 },                      <- Abrir una puerta que se está cerrando
      "b": [[10]],
      "es": [{
          "s": 5,
          "0": { "m": [[1,-10001]] },       <- Cuando está apagado, habilita el servicio
          "1": { "m": [[1,-10000]] }        <- Cuando está encendido, inhabilita el servicio
        },
        { "t": 22, "h": 2, "n": 5, "g": 3, "j": 10 },
        { "t": 95, "x": 0, "h": [1,0,1] }
      ]
    }]
}
```

</details>



***
### 🔴 Opción 2
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1348624955725582336)
* Puerta garaje.
* Apertura en 18 segundos (`"d":18`) (incluir sin decimales).
* Cierre en 18 segundos (`"c":18`) (incluir sin decimales).
* Si se vuelve a activar mientras se está cerrando, se abre (durante el tiempo `"d"`).
* Interruptor virtual que se activa manualmente para permitir la manipulación del accesorio `Garaje`. Debe estar encendido para poder actuar sobre `Garaje`.
* Registro de aperturas y cierres (`"t":95`). Guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`).
  * 0: Abierta.
  * 1: Cerrada.
  * 2: Abriendo.
  * 3: Cerrando.
* No tiene declarado el sensor de puerta cerrada, por lo que puede no mostrar el estado verdadero en Casa si se intercalan distintos tipos de apertura. Separadas las 2 partes máximo 2-3 mm.

```json
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"c":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"b":[[10]],"es":[{"s":5,"0":{"m":[[1,-10000]]},"1":{"m":[[1,-10001]]}},{"t":22,"h":2,"n":5,"g":3,"j":10},{"t":95,"x":0,"h":[1,0,1]}]}]}
```

`
{"c":{"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","io":[[[7,0],2],[[1],6,1],[[10],6,0,1],[[3],10,0,3]],"l":0,"b":[[1,5]]},"a":[{"t":40,"d":18,"c":18,"0":{"r":[[7,1,0.5]]},"1":{"a":0},"2":{"m":[[0,12]]},"3":{"a":0},"b":[[10]],"es":[{"s":5,"0":{"m":[[1,-10000]]},"1":{"m":[[1,-10001]]}},{"t":22,"h":2,"n":5,"g":3,"j":10},{"t":95,"x":0,"h":[1,0,1]}]}]}
`

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

```json
{
  "c": {
    "tz": "CET-1CEST-2,M3.5.0/2,M10.5.0/3",
    "io": [[[7,0],2], [[1],6,1], [[10],6,0,1], [[3],10,0,3]],
    "l": 0,
    "b": [[1,5]]
  },
  "a": [{
      "t": 40,
      "d": 18,                              <- Tiempo de apertura
      "c": 18,                              <- Tiempo de cierre (si no está, coge el de apertura)
      "0": { "r": [[7,1,0.5]] },            <- Cerrar una puerta abierta
      "1": { "a": 0 },                      <- Abrir una puerta cerrada
      "2": { "m": [[0,12]] },               <- Cerrar una puerta que se está abriendo
      "3": { "a": 0 },                      <- Abrir una puerta que se está cerrando
      "b": [[10]],
      "es": [{
          "s": 5,
          "0": { "m": [[1,-10000]] },       <- Cuando está apagado, inhabilita el servicio
          "1": { "m": [[1,-10001]] }        <- Cuando está encendido, habilita el servicio
        },
        { "t": 22, "h": 2, "n": 5, "g": 3, "j": 10 },
        { "t": 95, "x": 0, "h": [1,0,1] }
      ]
    }]
}
```

</details>

</details>



***
***