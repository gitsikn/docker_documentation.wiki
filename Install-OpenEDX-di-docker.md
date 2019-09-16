# Referensi 
Prerequisite:
a. docker 
b. docker-compose
c. make

# Install Devstack
```
mkdir /openedx \
cd /openedx \
git clone https://github.com/edx/devstack \
cd devstack
```
```
git checkout open-release/ironwood.master
export OPENEDX_RELEASE=ironwood.master
make dev.checkout
make dev.clone
make dev.provision
```
### start openedx service
`
make dev.up
`


