[Home](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/Home/)

https://github.com/OffbandMesh/meshcore-firmware

1. Download the firmware. [https://github.com/OffbandMesh/meshcore-firmware/releases/latest](https://github.com/OffbandMesh/meshcore-firmware/releases/latest)
   - Each hardware version has two files. '-merged' versions will reset all memory. It can be used for new setups. otherwise, use the version with out it for upgrades.
2. Go to the [Official Meshcore Firmware](https://meshcore.io/flasher) flasher.
   - Select the 'Custom Firmware' option form the bottom of the list.
   - Select the downloaded firmware file from the  popup window.
   - Uncheck 'Erase device' if you are upgrading the firmware
   - Click 'Flash'
3. Browse back to the flasher main page and click 'Console' in the top right.
4. Enter the Wi-Fi settings into the console.
   ```
   set wifi.ssid YourSSID
   set wifi.pwd YourPSK
   ```
5. Reboot device
   ```
   wifi status
   set mqtt.iata DFW
   set mqtt.broker.<#>.url wss://ntxmesh.dhovin.me:8883
   set mqtt.broker.<#>.port 8883
   set mqtt.broker.<#>.transport wss
   set mqtt.broker.<#>.auth_type jwt
   set mqtt.broker.<#>.jwt_audience ntxmesh.dhovin.me
   set mqtt.broker.<#>.jwt_email [email address] *might be option*
   mqtt enable <#>
   ```