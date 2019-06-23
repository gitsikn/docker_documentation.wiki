## Melihat Spesifikasi server

melihat cpu 
```
lscpu
```

informasi memory

```
free -m
```
informasi disk 
```
df -h
```
informasi OS
```
lsb_release -a
```
### set domain name
```
export USE_HOSTNAME=dispustaka.karangasemkab.go.id
echo $USE_HOSTNAME > /etc/hostname
hostname -F /etc/hostname
```
### Install the latest updates
```
Ubuntu
apt-get update && apt-get upgrade -y
```
CentOS
```
yum update -y \
yum upgrade
```
### 1. download dan install docker  
```
curl -fsSL get.docker.com -o get-docker.sh
CHANNEL=stable sh get-docker.sh
```
### Configure Docker to start on boot
```
sudo systemctl enable docker
```

### 2. install docker-compose

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

### test docker installation
```
docker --version
docker run hello-world
```

### 3. test instalasi docker-compose
```
docker-compose --version
```
### Set Docker Experimental

```
echo $'{\n    "experimental": true\n}' | sudo tee /etc/docker/daemon.json;
systemctl restart docker
```
cek status experimental 
```
docker version -f '{{.Server.Experimental}}'
```
Tuning virtual machines
Edit /etc/sysctl.conf dengan menambahkan vm.max_map_count=262144 atau eksekusi perintah
```
sudo sysctl -w vm.max_map_count=262144
```
```
mkdir -p /etc/systemd/system/docker.service.d/ \
touch /etc/systemd/system/docker.service.d/10-machine.conf \
sudo sed -i '/ExecStart=\/usr\/bin\/dockerd/ s/$/--default-ulimit memlock=-1/' /etc/systemd/system/docker.service.d/10-machine.conf
```

###Set up swarm mode
set up swarm mode
```
docker swarm init
```
add manager nodes (optional)
```
docker swarm join-token manager
```
Add worker nodes (optional)
```
docker swarm join-token worker
```
check 
```
docker node ls
```

### Konfigurasi virtual memory untuk elasticsearch
tambahkan baris vm.max_map_count=262144 di baris terakhir file  /etc/sysctl.conf
kemudian reboot

verifikasi perubahan dengan menjalankan
```
sysctl vm.max_map_count
```



max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
solusi:

tambahkan variable pada file /etc/sysctl.conf
vm.max_map_count=262144

nginx: [emerg] host not found in upstream "atom:9000" in /etc/nginx/nginx.conf:22
