Welcome to the HomeAssistent wiki!

Zigbee 3.0 USB Dongle USB into Hyper-V HA-VM

![image](https://github.com/pjottr/HomeAssistent/assets/31070403/a724dffc-587f-42db-9cb6-f76f57783a62)

Powershell (Admin rights):

$pnpdevs = Get-PnpDevice | Where-Object {$_.Present -eq $true} | Where-Object{$_.Class -eq "Ports"}

Disable-PnpDevice -InstanceId $pnpdevs[1].InstanceId -Confirm:$false

$locationpath = ($pnpdevs[1] | Get-PnpDeviceProperty DEVPKEY_Device_LocationPaths).data[0]

Dismount-VmHostAssignableDevice -locationpath $locationpath -force -verbode

Add-VMAssignableDevice -LocationPath $locationpath -VMname HomeAssistant


