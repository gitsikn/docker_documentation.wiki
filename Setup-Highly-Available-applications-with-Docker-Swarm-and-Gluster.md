https://medium.com/running-a-software-factory/setup-3-node-high-availability-cluster-with-glusterfs-and-docker-swarm-b4ff80c6b5c3

http://embaby.com/blog/using-glusterfs-docker-swarm-cluster/


buat disk (shareable)
attach to vm 

format
lsblk (menentukan disk)
```
mkfs.xfs /dev/sdb
````
Create directories for GlusterFS storage  
```
mkdir -p /gluster/bricks/1
```
mounting disk ke directory
```
echo '/dev/sdb /gluster/bricks/1 xfs defaults 0 0' >> /etc/fstab
```

### Install GlusterFS
