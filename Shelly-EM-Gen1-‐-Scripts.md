## ➡️ Guardar W y kWh en 1 pinza

### 🟢 Monitorizar 1 pinza - muestra sólo 1
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1372891625579348048)
* Mide kWh cada hora gracias a la acción `"50"` (PRIMER `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) o hasta que se reinicie el relé.
* Mide W cada en los múltiplos de 5 gracias a la acción `"49"` (SEGUNDO `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 1000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en cualquier pinza.

<details>
  <summary><b>👉 Añadir a casa - Monitorizar 1 pinza - muestra 1 pinza<b></summary>

```json
{"c":{"n":"Medidor X","io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"t":5,"es":[
{"t":75,"nm":"Pinza 1","n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[5,1],[5,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P1","x":0,"h":[-1,3,1]},
{"t":95,"nm":"Potencia W - P1","x":0,"h":[-2,2,1]}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}
]}
```
</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 1 pinza - muestra 1 pinza<b></summary>

```json
{"c":{"n":"Medidor X","io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"t":5,"es":[
{"t":75,"nm":"Pinza 1","n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[5,1],[5,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P1","x":0,"h":[-1,3,2]},
{"t":95,"nm":"Potencia W - P1","x":0,"h":[-2,2,10]}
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
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1372889426572611584)
* Mide kWh cada hora gracias a la acción `"50"` (PRIMER Y TERCER `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) o hasta que se reinicie el relé.
* Mide W cada en los múltiplos de 5 gracias a la acción `"49"` (SEGUNDO Y CUARTO `"t":95` ([servicios](https://github.com/RavenSystem/esp-homekit-devices/wiki/power-monitor#service-characteristics))). Guarda en memoria las últimas 1000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en cualquier pinza.

<details>
  <summary><b>👉 Añadir a casa - Monitorizar 2 pinzas - muestra 2 pinzas<b></summary>

```json
{"c":{"n":"Medidor X","io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"t":75,"nm":"Pinza 1","cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[8,1],[8,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P1","x":0,"h":[-1,3,1]},
{"t":95,"nm":"Potencia W - P1","x":0,"h":[-2,2,1]},
{"t":75,"nm":"Pinza 2","n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[8,1],[8,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P2","x":0,"h":[-1,3,1]},
{"t":95,"nm":"Potencia W - P2","x":0,"h":[-2,2,1]}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}
]}
```
</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 2 pinzas - muestra 2 pinzas<b></summary>

```json
{"c":{"n":"Medidor X","io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"t":75,"nm":"Pinza 1","cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[8,1],[8,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P1","x":0,"h":[-1,3,2]},
{"t":95,"nm":"Potencia W - P1","x":0,"h":[-2,2,10]},
{"t":75,"nm":"Pinza 2","n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[8,1],[8,-1]]}},{"v":4200}]},
{"t":95,"nm":"Consumo kWh - P2","x":0,"h":[-1,3,2]},
{"t":95,"nm":"Potencia W - P2","x":0,"h":[-2,2,10]}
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


<details>
  <summary><b>ANTERIORES<b></summary>

## ➡️ Guardar W y kWh en 1 pinza

### 🟢 Monitorizar 1 pinza - muestra sólo 1 pinza sin interruptor (múltiplos de 5)
* Únicamente el medidor. Sin interruptor.
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas).
* Mide W cada 300 segundos (`"j":300`) a los minutos múltiplos de 5 (hay un error que puede causar dobles lecturas que se corregirá próximamente [ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1347299516847493130)) y guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.
* El de "Añadir a casa" limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado.

<details>
  <summary><b>👉 Añadir a casa 1 pinza - muestra 1 pinza con interruptor<b></summary>

[ENLACE DISCORD]()

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"t":5,"es":[
{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[2,3,1]},
{"t":95,"x":0,"h":[2,2,1]}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}
]}
```
</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 1 pinza - muestra 1 pinza con interruptor<b></summary>

[ENLACE DISCORD]()

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"t":5,"es":[
{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[2,3,2]},
{"t":95,"x":0,"h":[2,2,10]}
]},
{"h":0,"s":1,"i":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}
]}
```
</details>



***
***

<details>
  <summary><b>NO USADOS<b></summary>

### 🔴 Original para 1 pinza - muestra ambas pinzas con interruptor
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1342255348337344542)
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas).
* Mide W cada 120 segundos (`"j":120`) y guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 6.900 W (`"v":6900`) durante 300 segundos (`"d":300`).

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":6900}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"j":120,"h":[2,2,10]}]},{"t":5},{"h":0,"s":1,"d":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":6900}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"j":120,"h":[2,2,10]}]},{"t":5},{"h":0,"s":1,"d":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
`


***
### 🔴 Monitorizar 1 pinza - muestra ambas pinzas con interruptor
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas) o hasta que se reinicie el relé.
* Mide W cada 300 segundos (`"j":300`) y guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"d":10`).
* El de "Añadir a casa" limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado.

<details>
  <summary><b>👉 Añadir a casa 1 pinza - muestra ambas pinzas con interruptor<b></summary>

[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1342259296536100866)

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"j":120,"h":[2,2,1]}]},{"t":5},{"h":0,"s":1,"d":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"j":120,"h":[2,2,1]}]},{"t":5},{"h":0,"s":1,"d":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
`

</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 1 pinza - muestra ambas pinzas con interruptor<b></summary>

[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1342255348337344542)

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"j":300,"h":[2,2,10]}]},{"t":5},{"h":0,"s":1,"d":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[7,1],[7,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"j":300,"h":[2,2,10]}]},{"t":5},{"h":0,"s":1,"d":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
`

</details>


***
### 🔴 Monitorizar 1 pinza - muestra ambas pinzas sin interruptor
* Únicamente el medidor. Sin interruptor.
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 8 horas, o hasta que se reinicie el relé).
* Mide W cada 300 segundos (`"j":300`) y guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`) (3 días, 11 horas y 20 minutos, o hasta que se reinicie el relé).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"d":10`).
* El de "Añadir a casa" limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado.

<details>
  <summary><b>👉 Añadir a casa 1 pinza - muestra ambas pinzas sin interruptor<b></summary>

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"j":300,"h":[2,2,1]}]},{"h":0,"s":1,"d":300,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"j":300,"h":[2,2,1]}]},{"h":0,"s":1,"d":300,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}]}
`

</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 1 pinza - muestra ambas pinzas sin interruptor<b></summary>

[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1352248704098369546)

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"j":300,"h":[2,2,10]}]},{"h":0,"s":1,"d":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"j":300,"h":[2,2,10]}]},{"h":0,"s":1,"d":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}]}
`

</details>


***
### 🔴 Monitorizar 1 pinza - muestra sólo 1 pinza con interruptor
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas).
* Mide W cada 300 segundos (`"j":300`) a los minutos múltiplos de 5 (hay un error que puede causar dobles lecturas que se corregirá próximamente [ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1347299516847493130)) y guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.
* El de "Añadir a casa" limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado.

<details>
  <summary><b>👉 Añadir a casa 1 pinza - muestra 1 pinza con interruptor<b></summary>

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[
{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[2,3,1]},
{"t":95,"x":0,"h":[2,2,1]}
]},
{"t":5},
{"h":0,"s":1,"i":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}
]}
```
</details>



<details>
  <summary><b>👉 Operativo - Monitorizar 1 pinza - muestra 1 pinza con interruptor<b></summary>

[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1346874287101054977)

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[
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
{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[
{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":4200}]},
{"t":95,"x":0,"h":[2,3,2]},
{"t":95,"x":0,"h":[2,2,10]}
]},
{"t":5},
{"h":0,"s":1,"i":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}
]}
```
</details>


</details>



***
***

## ➡️ Guardar W y kWh en 2 pinzas

### 🟢 Monitorizar 2 pinzas sin interruptor (múltiplos de 5)
* Únicamente el medidor. Sin interruptor.
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`) (4 días y 4 horas, o hasta que se reinicie el relé).
* Mide W cada 300 segundos (`"j":300`) a los minutos múltiplos de 5 (hay un error que puede causar dobles lecturas que se corregirá próximamente [ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1347299516847493130)) y guarda en memoria las últimas 600 lecturas (`"h":[ , ,6]`) (2 días y 2 horas, o hasta que se reinicie el relé).
* Mide W cada 300 segundos (`"j":300`) a los minutos múltiplos de 5 (hay un error que puede causar dobles lecturas que se corregirá próximamente [ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1347299516847493130)) y guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`) (1 día, 9 horas y 20 minutos, o hasta que se reinicie el relé).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.
* El de "Añadir a casa" limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado.

<details>
  <summary><b>👉 Añadir a casa 2 pinzas sin interruptor<b></summary>

```json

```

`

`

</details>



<details>
  <summary><b>👉 Monitorizar 2 pinzas sin interruptor<b></summary>

[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1352248432915517514)

```json

```

`

`

</details>


***
***

<details>
  <summary><b>NO USADOS<b></summary>

### 🔴 Original para 2 pinzas
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1342823205932371978)
* Mide kWh cada hora gracias a la acción `"50"` (2 primeros `"t":95`) y guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas).
* Mide W cada 300 segundos (`"j":300`) (2 segundos `"t":95`) y guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`).
* Aviso de sobrepotencia a 6.900 W (`"v":6900`) durante 300 segundos (`"i":300`) en la pinza 1.

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":6900}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"h":[3,3,2]},{"t":95,"j":300,"h":[2,2,4]},{"t":95,"j":300,"h":[3,2,4]}]},{"t":5},{"h":0,"s":1,"i":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```


***
### 🔴 El que tiene RavenSystem en su casa
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1342250606877868145)
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 600 lecturas (`"h":[ , ,6]`) (25 días).
* Aviso de sobrepotencia a 6.900 W (`"v":6900`) durante 300 segundos (`"d":300`) en la pinza 1.

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":6900}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,6]}]},{"t":5},{"h":0,"s":1,"d":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0],[49,0,0,-1,1]],"50":{"m":[[4],[2]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[6,1],[6,-1]]}},{"v":6900}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,6]}]},{"t":5},{"h":0,"s":1,"d":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
`


***
### 🔴 Monitorizar 2 pinzas con interruptor
* Mide kWh cada hora gracias a la acción `"50"` (2 primeros `"t":95`) y guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas) o hasta que se reinicie el relé.
* Mide W cada 300 segundos (`"j":300`) (2 segundos `"t":95`) y guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.
* El de "Añadir a casa" limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado.

<details>
  <summary><b>👉 Añadir a casa 2 pinzas con interruptor<b></summary>

[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1343161879303819325)

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"h":[3,3,1]},{"t":95,"j":300,"h":[2,2,1]},{"t":95,"j":300,"h":[3,2,1]}]},{"t":5},{"h":0,"s":1,"i":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```

</details>



<details>
  <summary><b>👉 Monitorizar 2 pinzas con interruptor<b></summary>

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"h":[3,3,2]},{"t":95,"j":300,"h":[2,2,4]},{"t":95,"j":300,"h":[3,2,4]}]},{"t":5},{"h":0,"s":1,"i":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"0":{"r":[[15]]},"1":{"r":[[15,1]]},"b":[[4]],"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,2]},{"t":95,"h":[3,3,2]},{"t":95,"j":300,"h":[2,2,4]},{"t":95,"j":300,"h":[3,2,4]}]},{"t":5},{"h":0,"s":1,"i":10,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
`

</details>



***
### 🔴 Monitorizar 2 pinzas sin interruptor
* Únicamente el medidor. Sin interruptor.
* Mide kWh cada hora gracias a la acción `"50"` y guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`) (4 días y 4 horas, o hasta que se reinicie el relé).
* Mide W cada 300 segundos (`"j":300`) y guarda en memoria las últimas 600 lecturas (`"h":[ , ,6]`) (2 días y 2 horas, o hasta que se reinicie el relé).
* Mide W cada 300 segundos (`"j":300`) y guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`) (1 día, 9 horas y 20 minutos, o hasta que se reinicie el relé).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.
* El de "Añadir a casa" limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado.

<details>
  <summary><b>👉 Añadir a casa 2 pinzas sin interruptor<b></summary>

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"h":[3,3,1]},{"t":95,"j":300,"h":[2,2,1]},{"t":95,"j":300,"h":[3,2,1]}]},{"h":0,"s":1,"i":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,100]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[9,1],[9,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"h":[3,3,1]},{"t":95,"j":300,"h":[2,2,1]},{"t":95,"j":300,"h":[3,2,1]}]},{"h":0,"s":1,"i":300,"0":{"m":[[-1,1]]},"1":{"m":[[-1]]}}]}
`

</details>



<details>
  <summary><b>👉 Monitorizar 2 pinzas sin interruptor<b></summary>

[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1352248432915517514)

```json
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[8,1],[8,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"h":[3,3,1]},{"t":95,"j":300,"h":[2,2,6]},{"t":95,"j":300,"h":[3,2,4]}]},{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}]}
```

`
{"c":{"io":[[[15,2],2],[[4],6]],"tz":"CET-1CEST-2,M3.5.0/2,M10.5.0/3","l":2,"i":0,"b":[[4,5]],"ic":[[14,12,400]],"tt":[[50,-1,0]],"50":{"m":[[4],[5],[2],[3]]},"49":{"m":[[3]]}},"a":[{"t":5,"es":[{"t":75,"cd":2,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009,"y2":[{"v":-10000,"r":1,"0":{"m":[[8,1],[8,-1]]}},{"v":4200}]},{"t":75,"n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.0000119088392,"co":-0.017,"pf":0.00768009},{"t":95,"h":[2,3,1]},{"t":95,"h":[3,3,1]},{"t":95,"j":300,"h":[2,2,6]},{"t":95,"j":300,"h":[3,2,4]}]},{"h":0,"s":1,"i":10,"0":{"m":[[1,1]]},"1":{"m":[[1]]}}]}
`

</details>

</details>



***
***
</details>