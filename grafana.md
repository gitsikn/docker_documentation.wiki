membuat domain 

grafana.domain_name
alertmanager.domain_name
unsee.domain_name
prometheus.domain_name


echo $'{\n    "experimental": true\n}' | sudo tee /etc/docker/daemon.json;

systemctl restart docker

cek status experimental 
docker version -f '{{.Server.Experimental}}'
```
export DOMAIN=karangasemkab.go.id &&
export ADMIN_USER=admin &&
export ADMIN_PASSWORD=password &&
export HASHED_PASSWORD=$(openssl passwd -apr1 $ADMIN_PASSWORD) &&
export TRAEFIK_PUBLIC_TAG=traefik-public
```
```
cd /opt/swarmprom
git clone https://github.com/gitsikn/swarmprom.git
cd swarmprom
```
```
docker stack deploy -c docker-compose.traefik.yml swarmprom
```
docker-compose -f docker-compose.traefik.yml up -d