## Guardar W y kWh en 1 pinza

### 🟢 Añadir a Casa 1 pinza - muestra sólo 1
[ENLACE DISCORD]()
* Limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado

```json

```



### 🟢 Monitorizar 1 pinza - muestra sólo 1
[ENLACE DISCORD]()
* Mide kWh cada hora gracias a la acción `"50"`. Guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas).
* Mide W cada 300 segundos (`"j":300`) a los minutos múltiplos de 5 (hay un error que puede causar dobles lecturas que se corregirá próximamente [ENLACE DISCORD]()). Guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.

```json

```



***

<details>
  <summary><b>NO USADOS<b></summary>

### 🔴 Añadir a Casa 1 pinza - muestra ambas
[ENLACE DISCORD]()
* Limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`

`

</details>



### 🔴 Monitorizar 1 pinza - muestra ambas
* Mide kWh cada hora gracias a la acción `"50"`. Guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas) o hasta que se reinicie el relé.
* Mide W cada 300 segundos (`"j":300`). Guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"d":10`).

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`

`

</details>



### 🔴 Original para 1 pinza - muestra ambas
[ENLACE DISCORD]()
* Mide kWh cada hora gracias a la acción `"50"`. Guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas).
* Mide W cada 120 segundos (`"j":120`). Guarda en memoria las últimas 1.000 lecturas (`"h":[ , ,10]`).
* Aviso de sobrepotencia a 6.900 W (`"v":6900`) durante 300 segundos (`"d":300`).

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`

`

</details>
</details>



***
***

## Guardar W y kWh en 2 pinzas
### 🟢 Añadir a Casa 2 pinzas
[ENLACE DISCORD]()
* Limita lo que guarda en memoria porque si no da error porque no tiene DRAM suficiente para emparejarlo. Es un proceso que necesita mucha memoria. Cambiar luego por el deseado

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`

`

</details>



### 🟢 Monitorizar 2 pinzas
* Mide kWh cada hora gracias a la acción `"50"` (2 primeros `"t":95`). Guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas) o hasta que se reinicie el relé.
* Mide W cada 300 segundos (`"j":300`) (2 segundos `"t":95`). Guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`).
* Aviso de sobrepotencia a 4.200 W (`"v":4200`) durante 10 segundos (`"i":10`) en la pinza 1.

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`

`

</details>



***

<details>
  <summary><b>NO USADOS<b></summary>

### 🔴 Original para 2 pinzas
[ENLACE DISCORD]()
* Mide kWh cada hora gracias a la acción `"50"` (2 primeros `"t":95`). Guarda en memoria las últimas 200 lecturas (`"h":[ , ,2]`) (8 días y 4 horas).
* Mide W cada 300 segundos (`"j":300`) (2 segundos `"t":95`). Guarda en memoria las últimas 400 lecturas (`"h":[ , ,4]`).
* Aviso de sobrepotencia a 6.900 W (`"v":6900`) durante 300 segundos (`"i":300`) en la pinza 1.

```json

```



### 🔴 El que tiene RavenSystem
[ENLACE DISCORD]()
* Mide kWh cada hora gracias a la acción `"50"`. Guarda en memoria las últimas 600 lecturas (`"h":[ , ,6]`) (25 días).
* Aviso de sobrepotencia a 6.900 W (`"v":6900`) durante 300 segundos (`"d":300`) en la pinza 1.

```json

```

<details>
  <summary>En varias líneas para entender <b>(NO CARGAR ASÍ)<b></summary>

`

`

</details>
</details>



***
***