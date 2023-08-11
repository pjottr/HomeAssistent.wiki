Welcome to the HomeAssistent wiki!

Zigbee 3.0 USB Dongle USB into Hyper-V HA-VM

![image](https://github.com/pjottr/HomeAssistent/assets/31070403/a724dffc-587f-42db-9cb6-f76f57783a62)

Powershell (Admin rights):

Dismount-VMHostAssignableDevice -force -LocationPath "PCIROOT(0)#PCI(0201)#PCI(0000)#USBROOT(0)#USB(11)"

Add-VMAssignableDevice -LocationPath "PCIROOT(0)#PCI(0201)#PCI(0000)#USBROOT(0)#USB(11)" -VMname HomeAssistant
