### Disk Management

melihat partisi/disk yang tersedia pada server, misalnya sda, sdb

```
fdisk -l
```
### membuat partisi
```
fdisk /dev/sdb
```
Formating Disk
```
sudo mkfs.ext4 /dev/sdb
```
### Mounting 
```
sudo mount /dev/sdb /mnt/sdb
```