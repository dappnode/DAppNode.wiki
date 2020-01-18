By default DAppNode is connected via ethernet and uses first available wireless interface as a hotspot, so it can't be used to connect it. If you want to use such interface to connect your DAppNode follow this steps.

1 Requirements
Assuming you have connected DAppNode via ethernet, install the required packages:
2 Identify
```
docker logs DAppNodeCore-wifi.dnp.dappnode.eth 2>/dev/null | grep "Attaching"
```
    Attaching interface wlp2s0 to container

3 Add interface

allow-hotplug wlp2s0
iface wlp2s0 inet dhcp
 wpa-ssid MyWifiNetwork
 wpa-psk s:MyPassw0rd

Also, comment any section 

3 Save and reboot