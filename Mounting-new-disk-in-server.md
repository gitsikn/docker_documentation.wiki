### Melihat pyshical disk di server
```
lsblk -S
```

### Disk Management
### membuat LVM di linux  
https://access.redhat.com/solutions/39770

fdisk /dev/sdb

    Enter n to create a new partition.  
    Enter p to create primary partition.  
    Press ENTER to accept default for first sector.  
    Press ENTER to accept default for Last sector. This will create a partition with all the remaining available space on  the disk. Alternatively you could specify the size, for example +2G will add a partition of size 2GB.  
    Enter t to set the type of the new partition to Linux LVM.  
    Select partition number 3.  
    Enter 8e as the Hex code.  
    Finally enter the command w to save the changes to disk and exit fdisk.  

melihat partisi/disk yang tersedia pada server, misalnya sda, sdb

```
fdisk /dev/sdb 
pvcreate /dev/sdb1
vgcreate dockervol /dev/sdb1
lvcreate -n data -l +100%FREE dockervol
mkfs.xfs /dev/mapper/dockervol-data
mkdir /sikn
nano /etc/fstab
/dev/mapper/dockervol-data    /sikn    xfs    defaults    0    2
```

```
fdisk -l
atau 
lsblk -l
```
### membuat partisi
```
fdisk /dev/sdb
```
Formating Disk
```
sudo mkfs.ext4 /dev/sdb
sudo mkfs.xfs /dev/sdb
```
### Mounting 
```
sudo mount /dev/sdb /mnt/sdb
```
Permanent (To mount it automatically after each reboot)
```
nano /etc/fstab
```
``
/dev/sdb     /mnt/sdb      ext4        defaults      0       0
``

### memeriksa hasil mounting
``
mount | grep sdb
``