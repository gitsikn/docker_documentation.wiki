Referensi:
https://www.portainer.io/2018/07/use-nfs-docker-local%E2%80%8B-volume-driver-portainer-io/

mounting nfs volume ke linux  
```
Centos = yum install -y nfs-utils
Ubuntu = sudo apt-get install nfs-common
```
konfigurasi terdapat pada file **/etc/fstab**
### 1. membuat directory untuk mounting nfs
```
mkdir /harvest_data
```

### 2. Konfigurasi file fstab 
```
nano /etc/fstab
```
tambahkan baris berikut
```
192.168.101.30:/export/harvest_data /harvest_data  nfs      defaults    0       0
```

### 3. Mount Volume
```
mount -a
```



## menambahkan nfs volume  dengan menggunakan portainer 


volume > add volume   
name : harvest_data  
driver : local  
User NFS volume: active  
Address: 192.168.101.30  
NFS version: NFS4  
mount point :  :/export/harvest_data  

### Membuat share directory di Rockstor

masuk ke storage > Shares > create share
pada menu File Sharing > NSF