## Conectar flasheo
* U0TXD -> RX
* U0RXD -> TX
* +3.3_ESP -> VCC (3,3V)
* GPIO0 -> GND
* GND -> GND (un mismo cable para los 2)

***Shelly EM Gen3***  
<img src="https://github.com/user-attachments/assets/2c74b36e-4a03-4de2-a75c-f1c36f5b78cf" 
     alt="Descripción de la imagen" 
     width="300">

**Respuesta a `esptool -p COM3 -b 460800 flash_id`**

```bash
esptool.py v4.8.1
Serial port COM3
Connecting....
Detecting chip type... ESP32-C3
Chip is ESP32-C3 (QFN32) (revision v0.4)
Features: WiFi, BLE, Embedded Flash 8MB (GD)
Crystal is 40MHz
MAC: e4:b3:23:35:df:74
Uploading stub...
Running stub...
Stub running...
Changing baud rate to 460800
Changed.
Manufacturer: c8
Device: 4017
Detected flash size: 8MB
Hard resetting via RTS pin...
```



***

## Instalar
<img src="https://github.com/user-attachments/assets/245cbd67-0f69-4cd2-98a2-5e2c59f1ee6b" 
     alt="Descripción de la imagen" 
     width="350">