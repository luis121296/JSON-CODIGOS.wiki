## ➡️ Guardar W y kWh en 1 pinza

### 🟢 Monitorizar 1 pinza - muestra sólo 1
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1374775224846778430) |
[Ajuste 1](https://discord.com/channels/594630635696553994/916674816852000838/1374671564024315986) |
[Ajuste 2](https://discord.com/channels/594630635696553994/916674816852000838/1374826787565211811)
* Mide kWh cada hora gracias a la acción `"50"` (PRIMER `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`) o hasta que se reinicie el relé.
* Mide W cada en los múltiplos de 5 gracias a la acción `"49"` (SEGUNDO `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 2000 lecturas (`"h":[ , ,20]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en cualquier pinza.

<details>
  <summary><b>👉 Añadir a casa - Monitorizar 1 pinza - muestra 1 pinza<b></summary>

```json
{"c":{"n":"Medidor X","io":[[[0,9],2],[[1],6,1],[[3],10,0,3]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":9,"b":[[1,5]],"ic":[[6,7,400]],"tt":[
[50,-1,0],
[49,-1,0],
[49,-1,5],
[49,-1,10],
[49,-1,15],
[49,-1,20],
[49,-1,25],
[49,-1,30],
[49,-1,35],
[49,-1,40],
[49,-1,45],
[49,-1,50],
[49,-1,55]
],"50":{"m":[[3],[2]]},"49":{"m":[[4]]}},"a":[
{"t":5,"nm":"Alerta Consumo","es":[
{"t":75,"nm":"Pinza 1","n":3,"dt":[0,56],"vf":0.0000303,"cf":0.0000117,"pf":0.006,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P1","x":0,"h":[-1,3,1]},
{"t":95,"nm":"Potencia W - P1","x":0,"h":[-2,2,1]},
{"t":22,"nm":"Temperatura","h":2,"n":5,"g":3,"j":10}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}
]}
```
</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 1 pinza - muestra 1 pinza<b></summary>

```json
{"c":{"n":"Medidor X","io":[[[0,9],2],[[1],6,1],[[3],10,0,3]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":9,"b":[[1,5]],"ic":[[6,7,400]],"tt":[
[50,-1,0],
[49,-1,0],
[49,-1,5],
[49,-1,10],
[49,-1,15],
[49,-1,20],
[49,-1,25],
[49,-1,30],
[49,-1,35],
[49,-1,40],
[49,-1,45],
[49,-1,50],
[49,-1,55]
],"50":{"m":[[3],[2]]},"49":{"m":[[4]]}},"a":[
{"t":5,"nm":"Alerta Consumo","es":[
{"t":75,"nm":"Pinza 1","n":3,"dt":[0,56],"vf":0.0000303,"cf":0.0000117,"pf":0.006,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P1","x":0,"h":[-1,3,4]},
{"t":95,"nm":"Potencia W - P1","x":0,"h":[-2,2,20]},
{"t":22,"nm":"Temperatura","h":2,"n":5,"g":3,"j":10}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}
]}
```
</details>



***

<details>
  <summary><b>NO USADOS<b></summary>



</details>



***
***

## ➡️ Guardar W y kWh en 2 pinzas
### 🟢 Monitorizar 2 pinzas
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1372890225130471465)
* Mide kWh cada hora gracias a la acción `"50"` (PRIMER Y TERCER `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`) o hasta que se reinicie el relé.
* Mide W cada en los múltiplos de 5 gracias a la acción `"49"`(SEGUNDO Y CUARTO `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 2000 lecturas (`"h":[ , ,20]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en cualquier pinza.

<details>
  <summary><b>👉 Añadir a casa - Monitorizar 2 pinzas - muestra 2 pinzas<b></summary>

```json
{"c":{"io":[[[0,9],2],[[1],6,1],[[3],10,0,3]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":9,"b":[[1,5]],"ic":[[6,7,400]],"tt":[
[50,-1,0],
[49,-1,0],
[49,-1,5],
[49,-1,10],
[49,-1,15],
[49,-1,20],
[49,-1,25],
[49,-1,30],
[49,-1,35],
[49,-1,40],
[49,-1,45],
[49,-1,50],
[49,-1,55]
],"50":{"m":[[3],[2],[6],[5]]},"49":{"m":[[4],[7]]}},"a":[
{"t":5,"es":[
{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000303,"cf":0.0000117,"pf":0.006,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[-1,3,1]},
{"t":95,"x":0,"h":[-2,2,1]},
{"t":75,"n":3,"cd":0.5,"dt":[0,56],"vf":0.0000303,"cf":0.0000117,"pf":0.006,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[-1,3,1]},
{"t":95,"x":0,"h":[-2,2,1]},
{"t":22,"h":2,"n":5,"g":3,"j":10}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}
]}
```
</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 2 pinzas - muestra 2 pinzas<b></summary>

```json
{"c":{"io":[[[0,9],2],[[1],6,1],[[3],10,0,3]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":9,"b":[[1,5]],"ic":[[6,7,400]],"tt":[
[50,-1,0],
[49,-1,0],
[49,-1,5],
[49,-1,10],
[49,-1,15],
[49,-1,20],
[49,-1,25],
[49,-1,30],
[49,-1,35],
[49,-1,40],
[49,-1,45],
[49,-1,50],
[49,-1,55]
],"50":{"m":[[3],[2],[6],[5]]},"49":{"m":[[4],[7]]}},"a":[
{"t":5,"es":[
{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000303,"cf":0.0000117,"pf":0.006,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[-1,3,4]},
{"t":95,"x":0,"h":[-2,2,20]},
{"t":75,"n":3,"cd":0.5,"dt":[0,56],"vf":0.0000303,"cf":0.0000117,"pf":0.006,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[-1,3,4]},
{"t":95,"x":0,"h":[-2,2,20]},
{"t":22,"h":2,"n":5,"g":3,"j":10}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}
]}
```
</details>



***

<details>
  <summary><b>NO USADOS<b></summary>



</details>



***
***