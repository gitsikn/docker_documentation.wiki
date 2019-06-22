Persiapan
referensi:

https://docs.traefik.io/user-guide/docker-and-lets-encrypt/


membuat network yang digunakan oleh traefik dan container
```
docker network create --driver=overlay traefik-public
docker network ls 
```
membuat env variable, sesuaikan parameter
```
export EMAIL=nama_email &&
export DOMAIN=nama_root_domain &&
export USERNAME=admin &&
export PASSWORD=changethis &&
export HASHED_PASSWORD=$(openssl passwd -apr1 $PASSWORD) &&
echo $HASHED_PASSWORD &&
export CONSUL_REPLICAS=0 &&
export TRAEFIK_REPLICAS=1
```

Download file konfigurasi traefik 
```
curl -L https://raw.githubusercontent.com/gitsikn/atom/stable/2.5.x/docker/traefik.yml -o traefik.yml
```
deploy traefik-consul
``` 
docker stack deploy -c traefik.yml traefik-consul 
docker stack ps traefik-consul
``` 
melihat log 
``` 
docker service logs traefik-consul_traefik
``` 
test web ui traefik
https://traefik.nama_domain

test web-ui consul
https://consul.nama_domain