### USB take over:

Launch ```regedit Search Windows -> regedit``` \
Go to ```Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{36fc9e60-c465-11cf-8056-444553540000}``` \
Remove ```UpperFilters``` \
Reboot the host machine.

![](https://github.com/alex-aleyan/VirtualBox/blob/master/usb-01.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/usb-02.png)

Once the VM Guest OS boots, make sure USB device is connected:

![](https://github.com/alex-aleyan/VirtualBox/blob/master/usb-03.png)