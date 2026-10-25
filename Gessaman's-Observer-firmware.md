[Home](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki)

[Official Observer Flasher Site](https://observer.gessaman.com/)

Connect your board via USB and go to [https://observer.gessaman.com/](https://observer.gessaman.com/) and flash your device with the necessary firmware. Follow the instructions on the page. Example config is for a heltec v3 setup as an observer/repeater with repeat off. Meaning it is only an observer.

While still connected via USB, setup observer via CLI.

```
set radio 910.525,62.5,7,5
set tx 22
set name MyObserverName
set wifi.ssid YourWiFiNetwork
set wifi.pwd YourWiFiPassword
reboot
```

After the reboot connect to the CLI again.

```
#Get current mqtt setup
get mqtt.status

#Set the region scope
set mqtt.iata DFW

#Set NTXMesh Corescope connection (change number to the number to a free slot.)
set mqtt3.preset ntxmesh
```

#### Commands to check the status.
```
get link.status
get mqtt.status
```

Full setup guide (not ntxmesh specific) is listed [HERE](https://observer.gessaman.com/docs).

by Thund3rDuck