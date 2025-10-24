## Conectar flasheo
* U0TXD -> RX
* U0RXD -> TX
* +3.3_ESP -> VCC (3,3V)
* GPIO0 -> GND
* GND -> GND (un mismo cable para los 2)

***Shelly Plus RGBW PM***  
<img src="https://github.com/user-attachments/assets/2c74b36e-4a03-4de2-a75c-f1c36f5b78cf" 
     alt="Descripción de la imagen" 
     width="300">

<img src="https://github.com/user-attachments/assets/69ed390b-0292-4b60-a4a4-6664caed210e" 
     alt="Descripción de la imagen" 
     width="300">
<img src="https://github.com/user-attachments/assets/66c9d4ed-46bd-4b6c-a443-7db065c9369e" 
     alt="Descripción de la imagen" 
     width="300">
<img src="https://github.com/user-attachments/assets/65bac2c2-6762-446a-99a9-02f0b1b7e4f9" 
     alt="Descripción de la imagen" 
     width="300">

**Flasheo**

```bash
--> esptool -p COM3 -b 460800 flash_id

esptool.py v4.8.1
Serial port COM3
Connecting.......
Detecting chip type... Unsupported detection protocol, switching and trying again...
Connecting...
Detecting chip type... ESP32
Chip is ESP32-U4WDH (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, Embedded Flash, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: 30:c9:22:57:57:e8
Uploading stub...
Running stub...
Stub running...
Changing baud rate to 460800
Changed.
Manufacturer: 20
Device: 4016
Detected flash size: 4MB
Flash voltage set by a strapping pin to 3.3V
Hard resetting via RTS pin...



--> esptool -p COM3 read_flash 0x0 0x400000 ShellyRGBW1.bin

esptool.py v4.8.1
Serial port COM3
Connecting......
Detecting chip type... Unsupported detection protocol, switching and trying again...
Connecting...
Detecting chip type... ESP32
Chip is ESP32-U4WDH (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, Embedded Flash, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: 30:c9:22:57:57:e8
Uploading stub...
Running stub...
Stub running...
Configuring flash size...
4194304 (100 %)
4194304 (100 %)
Read 4194304 bytes at 0x00000000 in 395.6 seconds (84.8 kbit/s)...



--> esptool -p COM3 erase_flash

esptool.py v4.8.1
Serial port COM3
Connecting...
Detecting chip type... Unsupported detection protocol, switching and trying again...
Connecting...
Detecting chip type... ESP32
Chip is ESP32-U4WDH (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, Embedded Flash, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: 30:c9:22:57:57:e8
Stub is already running. No upload is necessary.
Erasing flash (this may take a while)...
Chip erase completed successfully in 15.8s
Hard resetting via RTS pin...



--> esptool -p COM3 -b 460800 --before=default_reset --after=hard_reset write_flash -fs 2MB -fm dio 0x0 fullhaaboot_esp32.bin

esptool.py v4.8.1
Serial port COM3
Connecting...
Detecting chip type... Unsupported detection protocol, switching and trying again...
Connecting...
Detecting chip type... ESP32
Chip is ESP32-U4WDH (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, Embedded Flash, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: 30:c9:22:57:57:e8
Stub is already running. No upload is necessary.
Changing baud rate to 460800
Changed.
Configuring flash size...
Flash will be erased from 0x00000000 to 0x000cefff...
Compressed 846544 bytes to 479506...
Wrote 846544 bytes (479506 compressed) at 0x00000000 in 13.0 seconds (effective 520.1 kbit/s)...
Hash of data verified.

Leaving...
Hard resetting via RTS pin...

--> ¡¡Y YA FLASHEADO!!
```


***

## Instalar
<img src="https://github.com/user-attachments/assets/a4d3830d-e01d-4af1-8788-96e862a1a5ab" 
     alt="Descripción de la imagen" 
     width="550">