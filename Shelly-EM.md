# Scripts
## Medir W y kWh en 1 pinza
### Para añadirlo a _“Casa”_
https://discord.com/channels/594630635696553994/916674816852000838/1342259296536100866
* Limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado

```json

{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":6900}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"j":120,"h":[2,2,1]}]},{"t":5},{"h":0,"s":1,"d":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}

```

#### En varias líneas para entender **(NO CARGAR ASÍ)**
<details>
  <summary>Ver JSON completo</summary>

```json
{
  "c": {
    "io": [
      [[15, 2], 2],
      [[4], 6]
    ],
    "tz": "CET-1CEST-2,M3.5.0/2,M10.5.0/3",
    "l": 2,
    "i": 0,
    "b": [[4, 5]],
    "ic": [[14, 12, 100]],
    "tt": [
      [50, -1, 0],
      [49, 0, 0, -1, 1]
    ],
    "50": {
      "m": [
        [4],
        [2]
      ]
    },
    "49": {
      "m": [
        [3]
      ]
    }
  },
  "a": [
    {
      "0": {
        "r": [
          [15]
        ]
      },
      "1": {
        "r": [
          [15, 1]
        ]
      },
      "b": [[4]],
      "es": [
        {
          "t": 75,
          "cd": 2,
          "n": 2,
          "dt": [0, 56],
          "vf": 0.0000382602,
          "vo": -0.068,
          "cf": 0.0000119088392,
          "co": -0.017,
          "pf": 0.00768009,
          "y2": [
            {
              "v": -10000,
              "r": 1,
              "0": {
                "m": [
                  [7, 1],
                  [7, -1]
                ]
              }
            },
            {
              "v": 6900
            }
          ]
        },
        {
          "t": 75,
          "n": 3,
          "dt": [0, 56],
          "vf": 0.0000382602,
          "vo": -0.068,
          "cf": 0.0000119088392,
          "co": -0.017,
          "pf": 0.00768009
        },
        {
          "t": 95,
          "h": [2, 3, 1]
        },
        {
          "t": 95,
          "j": 120,
          "h": [2, 2, 1]
        }
      ]
    },
    {
      "t": 5
    },
    {
      "h": 0,
      "s": 1,
      "d": 300,
      "0": {
        "m": [
          [-1, 1]
        ]
      },
      "1": {
        "m": [
          [-1]
        ]
      }
    }
  ]
}

```
</details>




### Ajustado por mi 1 pinza
* Mide kWh cada hora gracias a la acción `"50"`.
* Mide W cada 300 segundos (`"j":300`). Guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"d":10`).

```json

{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"j":300,"h":[2,2,10]}]},{"t":5},{"h":0,"s":1,"d":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}

```

## Medir W y kWh en 2 pinzas
### Para añadirlo a _“Casa”_
https://discord.com/channels/594630635696553994/916674816852000838/1343161879303819325
* Limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado

```json

{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":6900}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"h":[3,3,1]},{"t":95,"j":300,"h":[2,2,1]},{"t":95,"j":300,"h":[3,2,1]}]},{"t":5},{"h":0,"s":1,"i":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}

```

### Ajustado por mi 2 pinzas
* Mide kWh cada hora gracias a la acción `"50"` (2 primeros `"t":95`).
* Mide W cada 300 segundos (`"j":300`) (2 segundos `"t":95`). Guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.

```json

{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"h":[3,3,2]},{"t":95,"j":300,"h":[2,2,4]},{"t":95,"j":300,"h":[3,2,4]}]},{"t":5},{"h":0,"s":1,"i":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}

```



***

# Flashear
* U0TXD -> RX
* U0RXD -> TX
* +3.3_ESP -> VCC (3,3V)
* GPIO0 -> GND
* GND -> GND (un mismo cable para los 2)

***Shelly Plus***<img src="https://github.com/user-attachments/assets/2c74b36e-4a03-4de2-a75c-f1c36f5b78cf" 
     alt="Descripción de la imagen" 
     width="300">

***Shelly EM***<img src="https://github.com/user-attachments/assets/b57752ae-f5b0-4215-b989-0050432d7032" 
     alt="Descripción de la imagen" 
     width="500">



***

# Instalar

<img src="https://github.com/user-attachments/assets/7a802390-95e0-458f-9fd6-3bac806a90a5" alt="Descripción de la imagen" width="500">
