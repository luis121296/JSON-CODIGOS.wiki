## General
[Installation - RavenSystem](https://github.com/RavenSystem/esp-homekit-devices/wiki/installation)

1. Instalar ESPTool en el ordenador: [Releases · espressif/esptool](https://github.com/espressif/esptool/releases)
   * esp_rfc2217_server.exe
   * espefuse.exe
   * espsecure.exe
   * esptool.exe
2. Conectar el relé al ordenador. **Si no se ha conectado el GPIO0 -> GND, conectar mientras se pulsa el botón.**
   * [Shelly](https://github.com/luis121296/JSON-CODIGOS/wiki/Shelly-EM-%E2%80%90-Conectar-e-instalar#conectar)
   * [Sonoff Dual R3](https://github.com/luis121296/JSON-CODIGOS/wiki/Sonoff-Dual-R3-%E2%80%90-Conectar-e-instalar#conectar)
3. Abrir el `cmd` y el directorio donde vamos a trabajar  
   ```bash
   cd C:\Users\lgonz\Desktop\HAA
   ```

## Instalar HAA
1. Realizar pasos [General](https://github.com/luis121296/JSON-CODIGOS/wiki/Flashear-con-Windows#general)
2. Identificar el chip **(Suponemos que está en COM3, que se identifica en** `Administrador de dispositivos - Puertos (COM y LPT)`)
   ```bash
   esptool -p COM3 -b 460800 flash_id
   ```
**METER TABLA**

3. Hacer un backup del firmware actual **(Suponemos que tiene `N`MB de memoria flash)**
   ```bash
   esptool -p COM3 read_flash 0x0 0xN00000 **backup_NOMBRE**.bin
4. Flashear
   ```bash
   esptool -p COM3 erase_flash
   ```
   * Si es chip ESP32, ESP32-C y ESP32-S
      ```bash
      esptool -p COM3 -b 460800 --before=default_reset --after=hard_reset write_flash -fs 2MB -fm dio 0x0 fullhaaboot_esp32....bin
      ```
   * Si es chip ESP8266
      ```bash
      esptool -p COM3 -b 115200 --before=default_reset --after=hard_reset write_flash -fs 1MB -fm dio 0x0 fullhaaboot.bin
      ```
5. Conectar el relé a tensión. Conectarse a la wifi `HAA-XXXXXX` creada.
6. Entrar en http://192.168.4.1:4567.
7. Configurar wifi y script y darle a `Save`. Se ve como va instalándose en `Registros HAA` en la app HAA Manager.
8. Conectar a HomeKit.
    ```bash
    02182017
    ```
    <img src="https://github.com/user-attachments/assets/3c995b07-c685-4687-aee9-f33332159f97" 
         alt="Descripción de la imagen" 
         width="200">

## Instalar firmware original
1. Realizar pasos [General](https://github.com/luis121296/JSON-CODIGOS/wiki/Flashear-con-Windows#general)
2. Flashear
   ```bash
   esptool -p COM3 python3 -m esptool write_flash 0x0 **backup_NOMBRE**.bin
   ```