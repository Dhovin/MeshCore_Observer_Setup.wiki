[Home](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/)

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