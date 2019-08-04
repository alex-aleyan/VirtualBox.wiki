### General:

![](https://github.com/alex-aleyan/VirtualBox/blob/master/general.png)

### System:

![](https://github.com/alex-aleyan/VirtualBox/blob/master/system-motherboard.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/system-processor.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/system-acceleration.png)

### Display:

![](https://github.com/alex-aleyan/VirtualBox/blob/master/display-screen.png)

### Storage:

![](https://github.com/alex-aleyan/VirtualBox/blob/master/storage-01.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/storage-02.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/storage-03.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/storage-04.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/storage-05.png)

### Network (Take over eth for guest-only configuration):

![](https://github.com/alex-aleyan/VirtualBox/blob/master/network-01.png)

Disable all except the ones mentioning VirtualBox ([[source|https://forums.virtualbox.org/viewtopic.php?f=6&t=81187]]): \
![](https://github.com/alex-aleyan/VirtualBox/blob/master/network-02.png)

### USB take over:

Launch ```regedit Search Windows -> regedit``` \
Go to ```Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{36fc9e60-c465-11cf-8056-444553540000}``` \
Remove ```UpperFilters``` \
Reboot the host machine.

![](https://github.com/alex-aleyan/VirtualBox/blob/master/usb-01.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/usb-02.png)

Once the VM Guest OS boots, make sure USB device is connected:

![](https://github.com/alex-aleyan/VirtualBox/blob/master/usb-03.png)

### Shared Folders: 

![](https://github.com/alex-aleyan/VirtualBox/blob/master/shared-dir-01.png)
![](https://github.com/alex-aleyan/VirtualBox/blob/master/shared-02.png)

*  Add following line to fstab:
    
    ```
    [root@localhost ~]# vim /ets/fstab
    #
    # /etc/fstab
    # Created by anaconda on Wed Feb 27 11:24:11 2019
    #
    # Accessible filesystems, by reference, are maintained under '/dev/disk'
    # See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
    #
    /dev/mapper/VolGroup-lv_root /                       ext4    defaults        1 1
    UUID=7766ace1-34eb-4d85-b6f6-b8298ee891eb /boot                   ext4    defaults        1 2
    /dev/mapper/VolGroup-lv_home /home                   ext4    defaults        1 2
    /dev/mapper/VolGroup-lv_swap swap                    swap    defaults        0 0
    tmpfs                   /dev/shm                tmpfs   defaults        0 0
    devpts                  /dev/pts                devpts  gid=5,mode=620  0 0
    sysfs                   /sys                    sysfs   defaults        0 0
    proc                    /proc                   proc    defaults        0 0
    /dev/sr1 /media/dvd1 iso9600
    /dev/sr2 /media/dvd2 iso9600
    ```

* Install this packages: ```yum install gcc kernel-devel```
* Install Guest Additions: ```/media/Vbox_Gas_5.2.8/VBoxLinuxAdditions.run```
* Run ```mount -a``` command.
* Run ```mount``` to confirm the shared directory was mounted:

    ```
    [root@z_book_vm ~]# mount
    /dev/mapper/VolGroup-lv_root on / type ext4 (rw)
    proc on /proc type proc (rw)
    sysfs on /sys type sysfs (rw)
    devpts on /dev/pts type devpts (rw,gid=5,mode=620)
    tmpfs on /dev/shm type tmpfs (rw)
    /dev/sda1 on /boot type ext4 (rw)
    /dev/sr1 on /media/dvd1 type iso9660 (ro)
    /dev/sr2 on /media/dvd2 type iso9660 (ro)
    /dev/mapper/opt_tools_vg-opt_tools_lv on /opt/tools type ext4 (rw)
    /dev/mapper/opt_tools_vg-opt_user on /opt/user type ext4 (rw)
    none on /proc/sys/fs/binfmt_misc type binfmt_misc (rw)
    vm_shared_dir on /media/sf_vm_shared_dir type vboxsf (gid=493,rw) # <-- LOOK FOR THIS LINE!!!
    /dev/sr3 on /media/VBox_GAs_5.2.8 type iso9660 
    (ro,nosuid,nodev,uhelper=udisks,uid=500,gid=500,iocharset=utf8,mode=0400,dmode=0500
    ```