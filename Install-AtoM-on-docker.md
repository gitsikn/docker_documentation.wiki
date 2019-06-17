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

# install atom in container Ubuntu server 16.04
### Install the latest updates
```
apt-get update && apt-get upgrade -y
```
### 1. download dan install docker  
```
curl -fsSL get.docker.com -o get-docker.sh
CHANNEL=stable sh get-docker.sh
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

### 4. Install AtoM

versi 2.5

sesuaikan **nama_simpul**, konfigurasi pada file **docker-stack.yml**
```
git clone -b stable/2.5.x https://github.com/gitsikn/atom.git nama_simpul && cd nama_simpul/docker/
```
sesuikan parameter database pada file docker-stack.yml

password dapat digenerate menggunakan tools keypass
```
...
#percona_database
  percona:
    image: percona:5.6
    environment:
      - MYSQL_ROOT_PASSWORD=my-secret-pw
      - MYSQL_DATABASE=nama_simpul
      - MYSQL_USER=nama_simpul
      - MYSQL_PASSWORD=atom_12345
...
```

###sesuaikan bagian upstream "atom:9000" in /etc/nginx/nginx.conf:22 dengan nama_simpul

### 5. membuat env variable dan menjalankan container
```
export COMPOSE_FILE="$PWD/docker/docker-compose.dev.yml"
```
atau dieksekusi dengan pilihan -f lokasi_file
```
cd nama_simpul 
docker-compose -f docker-compose.yml up -d
```
mode docker swarm 
```
docker stack deploy -c docker-stack.yml nama_stack
```

periksa seluruh container hingga seluruh container dengan status running 

```
docker ps -a 
```
### 6. build stylesheets
```
docker ps 
docker-compose -f docker-compose-file.yml exec service_name make -C plugins/arDominionPlugin
```
atau
```
docker exec container_id make -C plugins/arDominionPlugin
```

### 7. purge/hapus data dari database atom dengan mengunakan mode demo 

docker-compose exec atom php symfony tools:purge --demo



10. restart container worker
docker-compose restart atom_worker 

start/stop docker  seluruh container 
docker stop $(docker ps -a -q)

melihat log 
docker-compose logs -f nama_container

melihat seluruh container dengan status up/exited

docker ps -a

mendapatkan container id 
docker ps -aq
 

max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
solusi:

tambahkan variable pada file /etc/sysctl.conf
vm.max_map_count=262144

nginx: [emerg] host not found in upstream "atom:9000" in /etc/nginx/nginx.conf:22
