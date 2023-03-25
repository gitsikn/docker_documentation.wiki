Membersikan Log Docker 


melihat seluruh kontainer 
```
docker ps -aq = $(docker ps -aq)
truncate -s 0 $(docker inspect --format='{{.LogPath}}' $(docker ps -aq))
```

### Menghapus log docker secara otomatis 

#!/bin/sh

# Atur umur log yang ingin dihapus (dalam hari)
log_age=30

# Dapatkan daftar ID kontainer
container_ids=$(docker ps -a -q)
```
# Hapus log kontainer yang lebih tua dari log_age
for id in $container_ids; do
    log_file="/var/lib/docker/containers/${id}/${id}-json.log"
    if [ -f "$log_file" ]; then
        find "$log_file" -type f -mtime +$log_age -exec rm -f {} \;
        echo "Log kontainer $id yang lebih tua dari $log_age hari telah dihapus."
    fi
done
```
```
chmod +x delete_docker_logs
crontab -e
0 0 * * * /bin/sh <path_to_script>/delete_docker_logs.sh


```

