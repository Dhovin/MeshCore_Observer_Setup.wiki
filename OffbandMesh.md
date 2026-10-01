[Home](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/OffbandMesh/)

```
set wifi.ssid YourSSID
set wifi.pwd YourPSK
```
Reboot device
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