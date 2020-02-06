PC1 - AP - STA(WLAN,LAN) - PC2
* AP = DWB4054 - [DWB4054_B-class.pmc for GUI_Ping_Monitor-1.0.64-win32](files/DWB4054_B-class.pmc)
* STA = DWS4000 with parprouted is N - [DWS4000_B-Class.pmc for GUI_Ping_Monitor-1.0.64-win32](files/DWS4000_B-Class.pmc)

```
PC1
   IP : 10.1.1.1 2
   Mask : 255.255.0.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
AP
   IP : 10.1.11.101
   Mask : 255.255.0.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
STA(WLAN)
   IP : 10.1.1.101
   Mask : 255.255.0.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
STA(LAN)
   IP : 10.1.101.1
   Mask : 255.255.255.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
PC2
   IP : 10.1.101.2
   Mask : 255.255.255.0
   GW : 10.1.101.1
   DNS : 0.0.0.0
```
