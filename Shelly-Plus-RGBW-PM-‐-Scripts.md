## ➡️ Controlar leds
### 🟢 4 tiras led independientes con interruptores
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1413522314288431235)
* 4 tiras led independientes
* El porcentaje de intensidad cambia de 5 en 5 (`"e":5`)

```json
{"c":{"n":"Led XX","ct":5,"io":[[[25,26,27,4,0],7],[[36,37,38,39],6,0,1],[[33,34,35]]],"l":0},"a":[{"t":30,"ty":1,"g":[25],"n":1,"e":5,"b":[[36]],"s":5},{"t":30,"ty":1,"g":[26],"n":1,"e":5,"b":[[37]],"s":5},{"t":30,"ty":1,"g":[27],"n":1,"e":5,"b":[[38]],"s":5},{"t":30,"ty":1,"g":[4],"n":1,"e":5,"b":[[39]],"s":5}]}
```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

```json
{
  "c": {
    "n":"Led XX",
    "ct": 5,
    "io": [[[25,26,27,4,0],7], [[36,37,38,39],6,0,1], [[33,34,35]]],
    "l": 0
  },
  "a": [
    {"t":30,"ty":1,"g":[25],"n":1,"e":5,"b":[[36]],"s":5},
    {"t":30,"ty":1,"g":[26],"n":1,"e":5,"b":[[37]],"s":5},
    {"t":30,"ty":1,"g":[27],"n":1,"e":5,"b":[[38]],"s":5},
    {"t":30,"ty":1,"g":[4],"n":1,"e":5,"b":[[39]],"s":5}
  ]
}

```
</details>



***

### 🟢 2 tiras led independientes con interruptores
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1433094706170036377)
* 2 tiras led independientes en 2 y 4 con interruptores
* El porcentaje de intensidad cambia de 5 en 5 (`"e":5`)

```json
{
  "c": {
    "n":"Led XX",
    "ct": 5,
    "io": [[[26],9],[[4],9,0,0,2],[[37,39],6,0,1],[[0,25,27],2],[[33,34,35,36,38]]],
    "l": 0
  },
  "a": [
    {"t":30,"ty":1,"g":[26],"n":1,"e":5,"b":[[37]],"s":5},
    {"t":30,"ty":1,"g":[4],"n":1,"e":5,"b":[[39]],"s":5}
  ]
}
```



***

### 🟢 1 tira led sin interruptor
[ENLACE DISCORD](https://discord.com/channels/594630635696553994/916674816852000838/1450156845015498813)
* 1 tira led en 1 sin interruptor
* El porcentaje de intensidad cambia de 5 en 5 (`"e":5`)

```json
{"c":{"n":"Led XX","ct":5,"io":[[[25],9],[[0,26,27,4],2],[[33,34,35,36,37,38,39]]],"l": 0},"a":[{"t":30,"ty":1,"g":[25],"n":1,"e":5,"s":5}]}
```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

```json
{
  "c": {
    "n":"Led XX",
    "ct": 5,
    "io": [[[25],9],[[0,26,27,4],2],[[33,34,35,36,37,38,39]]],
    "l": 0
  },
  "a": [
    {"t":30,"ty":1,"g":[25],"n":1,"e":5,"s":5}
  ]
}
```
</details>


***