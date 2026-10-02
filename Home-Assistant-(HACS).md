[Home](https://github.com/Dhovin/MeshCore_Observer_Setup/wiki/Home/)

Main Page: https://meshcore-dev.github.io/meshcore-ha/docs/ha/installation/

[MQTT Specific Documentation](https://meshcore-dev.github.io/meshcore-ha/docs/ha/mqtt)

The Meshcore Home Assistant Integration allows for up to 4 MQTT Brokers to be added to it once set up with a node. 

1. Go to Settings -> Devices & Services
2. Open your Meshcore integration
3. Click Configure
4. Open Manage MQTT Brokers
5. Use Add Broker
6. Click Enabled
7. For Server Use
     ```
     ntxmesh.dhovin.me
     ```
8. For Port Use
     ```
     8883
     ```
9. For Transport click websockets
10. Click Use TLS
11. Click Verify TLC Certificate
12. Click Use MeshCore Auth Token
     - For the Token Audience use
          ```
          ntxmesh.dhovin.me
          ```
13. Change the Broker IATA Code to
     ```
     DFW
     ```
14. Click Submit

Once Submitted exit out of the Config screen and Click on your configured device
If Configured Correctly you should see `MQTT Broker # Connection     Connected`
