## Instalar HAA
[RavenSystem - mgos32toHAA](https://github.com/RavenSystem/mgos32toHAA)  
[Vídeo](https://www.youtube.com/watch?v=06YHkRkwJE4)

1. Descargar el archivo ZIP correspondiente ([dispositivos](https://github.com/RavenSystem/mgos32toHAA?tab=readme-ov-file#pre-requisites)) de [Releases](https://github.com/RavenSystem/mgos32toHAA/releases/tag/0.8.2).

   <table>
     <thead>
       <tr align="left" valign="middle" height="40">
         <th width="200">Dispositivo</th>
         <th width="150">Archivo ZIP</th>
       </tr>
     </thead>
     <tbody>
       <tr align="left" valign="middle" height="40">
         <td>Shelly 1PM Mini Gen3</td>
         <td>Mini1PMG3.zip</td>
       </tr>
       <tr align="left" valign="middle" height="40" bgcolor="#f2f2f2">
         <td>Shelly 1 Mini Gen3</td>
         <td>Mini1G3.zip</td>
       </tr>
     </tbody>
   </table>

2. Conectar el relé a tensión.
3. Conectar el ordenador utilizado a la red wifi del relé.
4. Entrar en http://192.168.33.1.
5. Ir a `Settings -> Firmware` y arrastrar el archivo ZIP descargado con el Firmware.
6. Pulsar `Update from file`.
7. Espera a que se cargue el firmware sin cortar la corriente.
8. Si vuelve a aparecer el firmware de Shelly, vuelve a cargar el archivo `"_alt.zip"`.
9. Conectarse a la wifi `HAA-XXXXXX` creada.
10. Entrar en http://192.168.4.1:4567.
11. Configurar wifi y script y darle a `Save`. Se ve como va instalándose en `Registros HAA` en la app HAA Manager.
12. Conectar a HomeKit.
    ```bash
    02182017
    ```
    <img src="https://github.com/user-attachments/assets/3c995b07-c685-4687-aee9-f33332159f97" 
         alt="Descripción de la imagen" 
         width="200">