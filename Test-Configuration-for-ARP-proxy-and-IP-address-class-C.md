PC1 - AP1 or AP2 - STA(WLAN,LAN) - PC2
* AP1 = DWB4054 - [DWB4054_C-class.pmc for GUI_Ping_Monitor-1.0.64-win32](files/DWB4054_C-class.pmc)
* AP2 = DWB4054 - [DWB4054_C-class.pmc for GUI_Ping_Monitor-1.0.64-win32](files/DWB4054_C-class.pmc)
* STA = DWS4000 with parprouted is N - [DWS4000_C-Class.pmc for GUI_Ping_Monitor-1.0.64-win32](files/DWS4000_C-Class.pmc)

(침고) PC2에 설치된 네트워크 인터페이스 카드(NIC)가 한장이 아닐결우 데스트에 이용하는 NIC의 매트릭을 최소값(예: 1)으로 설정한다.
(참고) PC1 or PC2가 ping 되지 않을 경우 PC의 방화벽의 인바운드 규칙의 "가상 컴퓨터 모니터링(에코 요청 - ICMPv4-In)" 규칙을 "사용"하도록 설정한다.
```
PC1
   IP : 192.168.5.1
   Mask : 255.255.255.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
AP1
   IP : 192.168.5.181
   Mask : 255.255.255.0
   GW : 0.0.0.0
   DNS : 0.0.0.0
AP2
   IP : 192.168.5.182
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
