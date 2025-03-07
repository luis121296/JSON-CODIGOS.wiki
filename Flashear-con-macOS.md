## General
[Installation - RavenSystem](https://github.com/RavenSystem/esp-homekit-devices/wiki/installation)

1. Instalar ESPTool en el ordenador: [Install ESPTool on macOS](https://github.com/RavenSystem/esp-homekit-devices/wiki/install-esptool-on-macos)
   * Abrir el terminal para instalar Python3
     ```bash
     xcode-select --install
     ```
   * Actualiza pip (Python package manager) e instala ESPTool
     ```bash
     python3 -m pip install --upgrade pip
     python3 -m pip install esptool
     ```
   * Ejecutar `esptool.py`
     ```bash
     python3 -m esptool
     ```
   * Actualiza ESPTool
     ```bash
     python3 -m pip install --upgrade esptool
     ```
2. Conectar el relé al ordenador. **Si no se ha conectado el GPIO0 -> GND, conectar mientras se pulsa el botón.**
   * [Shelly](https://github.com/luis121296/JSON-CODIGOS/wiki/Shelly-EM-%E2%80%90-Conectar-e-instalar#conectar)
   * [Sonoff Dual R3](https://github.com/luis121296/JSON-CODIGOS/wiki/Sonoff-Dual-R3-%E2%80%90-Conectar-e-instalar#conectar)

## Instalar HAA
1. Realizar pasos [General](https://github.com/luis121296/JSON-CODIGOS/wiki/Flashear-con-macOS#general)
2. Identificar el chip
   ```bash
   python3 -m esptool flash_id
   ```

   <table>
     <thead>
       <tr align="left" valign="middle" height="40">
         <th width="120">Chip</th>
         <th width="100">Archivo</th>
         <th width="200">Relé</th>
       </tr>
     </thead>
     <tbody>
       <tr align="left" valign="middle" height="40">
         <td><a href="https://www.espressif.com/en/products/socs/esp8266">ESP8266</a></td>
         <td><a href="https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot.bin">fullhaaboot.bin</a></td>
         <td>Shelly EM Gen1</td>
       </tr>
       <tr align="left" valign="middle" height="40">
         <td><a href="https://www.espressif.com/en/products/socs/esp32">ESP32</a></td>
         <td><a href="https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32.bin">fullhaaboot_esp32.bin</a></td>
         <td>Shelly Plus 1PM</td>
       </tr>
       <tr align="left" valign="middle" height="40" bgcolor="#f2f2f2">
         <td><a href="https://www.espressif.com/en/products/socs/esp32-c3">ESP32 C3</a></td>
         <td><a href="https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c3.bin">fullhaaboot_esp32c3.bin</a></td>
         <td>Shelly EM Gen3</td>
       </tr>
     </tbody>
   </table>

3. Hacer un backup del firmware actual **(Suponemos que tiene `N`MB de memoria flash)**
   ```bash
   python3 -m esptool read_flash 0x0 0xN00000 **backup_NOMBRE**.bin
4. Flashear
   ```bash
   python3 -m esptool erase_flash
   ```
   * Si es chip ESP32, ESP32-C y ESP32-S
      ```bash
      python3 -m esptool -b 460800 --before=default_reset --after=hard_reset write_flash -fs 2MB -fm dio 0x0 fullhaaboot_esp32....bin
      ```
   * Si es chip ESP8266
      ```bash
      python3 -m esptool -b 115200 --before=default_reset --after=hard_reset write_flash -fs 1MB -fm dout 0x0 fullhaaboot.bin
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
1. Realizar pasos [General](https://github.com/luis121296/JSON-CODIGOS/wiki/Flashear-con-macOS#general)
2. Flashear
   ```bash
   python3 -m esptool write_flash 0x0 **backup_NOMBRE**.bin
   ```