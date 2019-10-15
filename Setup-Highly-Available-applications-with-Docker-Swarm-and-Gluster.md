https://medium.com/running-a-software-factory/setup-3-node-high-availability-cluster-with-glusterfs-and-docker-swarm-b4ff80c6b5c3

http://embaby.com/blog/using-glusterfs-docker-swarm-cluster/


buat disk (shareable)
attach to vm 

format disk (lsblk)  

### Gluster 2
```
(gluster1)# mkfs.xfs /dev/sdb
(gluster1)# echo '/dev/sdb /gluster/bricks/1 xfs defaults 0 0' >> /etc/fstab
(gluster1)# mount -a
```
### Gluster 1
```
(gluster2)# echo '/dev/sdb /gluster/bricks/1 xfs defaults 0 0' >> /etc/fstab
(gluster2)# mkfs.xfs /dev/sdb
(gluster2)# mount -a
```` 
Create directories for GlusterFS storage  
```
(gluster1)# mkdir -p /gluster/bricks/1
(gluster2)# mkdir -p /gluster/bricks/2
```


### Install GlusterFS
