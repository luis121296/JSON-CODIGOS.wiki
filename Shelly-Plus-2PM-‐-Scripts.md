## ➡️ Controlar 2 luces en distinta habitación
### 🟢 Cargado en relé
[ENLACE DISCORD]()
* Interruptores externos.
* Monitorización de potencia y temperatura.
* Apagado automático cuando alcanza 75°C.
* Registro de encendidos y apagados (`"t":95`). Guarda en memoria las últimas 100 lecturas (`"h":[ , ,1]`).

```json
{"c":{"zd":3.6,"n":"Plus2PM-1","io":[[[12,13,0],2],[[4],6,1],[[5,18],6,0,1],[[35],10,0,3],[[27],1]],"l":0,"b":[[4,5]],"ic":[[25,26,400]]},
"a":[
{"0":{"r":[[13,0,0,27,2]],"m":[[6,-1000000]]},"1":{"r":[[13,1,0,27,2]],"m":[[6,-1000000]]},"b":[[5],[5,0]],
"es":[{"t":75,"nm":"Luz terraza - Consumo","cd":1.5,"n":2,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.00000949523,"co":-0.017,"pf":-0.006097560976,
"y0":[{"v":240,"r":1,"0":{"m":[[1,3]]}}],
"y1":[{"v":0,"m":[[7,-1000000]]},{"v":10,"r":1,"0":{"m":[[1,3]]}}],
"y2":[{"v":0,"m":[[8,-1000000]]},{"v":2200,"r":1,"0":{"m":[[1,3]]}}]}]},
{"0":{"r":[[12,0,0,27,2]],"m":[[6,-1000000]]},"1":{"r":[[12,1,0,27,2]],"m":[[6,-1000000]]},"b":[[18],[18,0]],
"es":[{"t":75,"nm":"Luz comedor - Consumo","n":3,"dt":[0,56],"vf":0.0000382602,"vo":-0.068,"cf":0.00000949523,"co":-0.017,"pf":-0.006097560976,
"y0":[{"v":250,"r":1,"0":{"m":[[1,3]]}}],
"y1":[{"v":0,"m":[[7,-1000000]]},{"v":10,"r":1,"0":{"m":[[1,3]]}}],
"y2":[{"v":0,"m":[[8,-1000000]]},{"v":2200,"r":1,"0":{"m":[[1,3]]}}]},
{"t":22,"nm":"Temperatura","h":2,"cd":0.5,"n":5,"g":35,"j":10,"y0":[{"v":75,"r":1,"0":{"m":[[1],[2]]}}]}]},
{"t":80,"h":0,"j":0,"n":20,"dt":[3,0],"ic":[0,56,2,46],"in":[[2,1,2,32,4],[2,2,44,16,128,0]]},
{"t":80,"h":0,"j":0,"n":5,"dt":[0,2,1,1,4,1],"y0":[{"v":16,"r":1,"m":[[1],[3]]}]},
{"t":80,"h":0,"j":0,"n":5,"dt":[0,2,2,1,4,2],"y0":[{"v":3500,"r":1,"m":[[1],[3]]}]}
]}
```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

```json

```
</details>



***
***

<details>
  <summary><b>NO USADOS<b></summary>

### 🔴 Cargado en GitHub RavenSystem
[ENLACE GITHUB](https://github.com/RavenSystem/esp-homekit-devices/wiki/shelly-devices)
* Interruptor externo.
* Monitorización de potencia y temperatura.
* Apagado automático cuando alcanza 75°C.

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

```json

```
</details>
</details>



***
***