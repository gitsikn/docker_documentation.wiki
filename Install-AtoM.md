### 4. Install AtoM

versi 2.5

sesuaikan **nama_simpul**, konfigurasi pada file **docker-stack.yml**
```
cd /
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

### sesuaikan bagian upstream "atom:9000" in /etc/nginx/nginx.conf:22 dengan nama_simpul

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

```
docker-compose exec atom php symfony tools:purge --demo
```


10. restart container worker
```
docker restart $(docker ps -a -q)
```

melihat seluruh container dengan status up/exited

docker ps -a

mendapatkan container id 
docker ps -aq
 