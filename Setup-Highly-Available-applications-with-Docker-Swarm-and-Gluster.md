https://medium.com/running-a-software-factory/setup-3-node-high-availability-cluster-with-glusterfs-and-docker-swarm-b4ff80c6b5c3

http://embaby.com/blog/using-glusterfs-docker-swarm-cluster/


buat disk (shareable)
attach to vm 

format disk (lsblk)  

### Gluster 1
```
(gluster1)# mkdir -p /gluster/bricks/1
(gluster1)# mkfs.xfs /dev/sdb
(gluster1)# echo '/dev/sdb /gluster/bricks/1 xfs defaults 0 0' >> /etc/fstab
(gluster1)# mount -a
(gluster1)# lsblk
```
### Gluster 2
```
(gluster2)# mkdir -p /gluster/bricks/2
(gluster2)# mkfs.xfs /dev/sdb
(gluster2)# echo '/dev/sdb /gluster/bricks/2 xfs defaults 0 0' >> /etc/fstab
(gluster2)# mount -a
(gluster2)# lsblk
```` 
### Install GlusterFS
### CentOS
```
yum install wget -y /
&& yum install centos-release-gluster -y /
&& yum install epel-release -y /
&& yum install glusterfs-server -y /
&& systemctl start glusterd /
&& systemctl enable glusterd /
&& systemctl status glusterd
```

