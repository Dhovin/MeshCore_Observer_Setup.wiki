Welcome to the MeshCore Observer Setup wiki!

### There are several ways to setup an observer:

* [Official firmware](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/Official-Firmware) - Companion node connected to a PC running software
* [Gessaman's Observer Firmware](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/Gessaman's-Observer-firmware) - For devices that have Wi-Fi or ethernet.
* [OffbandMesh custom firmware](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/OffbandMesh) - a companion node with observer capabilities baked in.
* [openHop Observer settings](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/openHop)
* [Home Assistant (HACS)](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/Home-Assistant-(HACS))

### Other maps that NTXmesh MQTT data contributes to:
 * [Meshtexas - https://analyzer.meshtexas.org/](https://analyzer.meshtexas.org/)
 * [Comchan - https://analyzer.comchan.net/](https://analyzer.comchan.net/)

### Additional Information
 * [CLI commands](https://github.com/Dhovin/MeshCore_Observer_Setup/blob/main/CLI_COMMANDS.md)
 * [Hardware support list](https://github.com/Dhovin/MeshCore_Observer_Setup/blob/main/HARDWARE.md)

### NTXmesh corescope retention policy:
 * Nodes not seen in 7 days are marked inactive
 * Observers not sending data for 7 days will be removed
 * packet data is kept for 14 days