[Home](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki)

[Official Observer Flasher Site](https://observer.gessaman.com/)

Observer Firmware settings
```
#Get current mqtt setup
get mqtt.status

#Set the region scope
set mqtt.iata DFW

#Set NTXMesh Corescope connection (change number to the number to a free slot.)
set mqtt3.preset ntxmesh
```
MeshCore Packet Capture manual config
```
[[broker]]
name = "ntxmesh"
enabled = true
server = "ntxmesh.dhovin.me"
port = 8883
transport = "websockets"
keepalive = 55
neighbors = true

[broker.tls]
enabled = true
verify = true

[broker.auth]
method = "token"
audience = "ntxmesh.dhovin.me"

[capture]
neighbors_interval_hours = 24   # clamped to 12-336
```
Other maps our data contributes to 
Meshtexas - https://analyzer.meshtexas.org/
Comchan - https://analyzer.comchan.net/