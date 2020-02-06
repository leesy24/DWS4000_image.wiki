PC1 - AP - STA(WLAN,LAN) - PC2
* AP = DWB4054 - [DWB4054_C-class.pmc for GUI_Ping_Monitor-1.0.64-win32](files/DWB4054_C-class.pmc)
* STA = DWS4000 with parprouted is N - [DWS4000_C-Class.pmc for GUI_Ping_Monitor-1.0.64-win32](files/DWS4000_C-Class.pmc)

```
PC1
   IP : 192.168.5.1
   Mask : 255.255.255.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
AP
   IP : 192.168.5.181
   Mask : 255.255.255.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
STA(WLAN)
   IP : 192.168.5.127
   Mask : 255.255.255.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
STA(LAN)
   IP : 192.168.5.254
   Mask : 255.255.255.240
   GW : 0.0.0.0
   DNS : 0.0.0.0
PC2
   IP : 192.168.5.250
   Mask : 255.255.255.240
   GW : 192.168.5.254
   DNS : 0.0.0.0
```
