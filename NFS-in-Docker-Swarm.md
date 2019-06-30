NFS in centos  
https://www.howtoforge.com/nfs-server-and-client-on-centos-7


https://gist.github.com/ruanbekker/4a9c0d250bce9f84482f2a788ce92131#file-docker-nfs-volumes-md  
https://blog.dahanne.net/2017/11/20/docker-swarm-and-nfs-volumes/


server side
---------------
yum install nfs-utils
mkdir /var/nfsshare
chmod -R 755 /var/nfsshare
chown nfsnobody:nfsnobody /var/nfsshare
systemctl enable rpcbind
systemctl enable nfs-server
systemctl enable nfs-lock
systemctl enable nfs-idmap
systemctl start rpcbind
systemctl start nfs-server
systemctl start nfs-lock
systemctl start nfs-idmap

nano /etc/exports
firewall-cmd --permanent --zone=public --add-service=nfs
firewall-cmd --permanent --zone=public --add-service=mountd
firewall-cmd --permanent --zone=public --add-service=rpc-bind
firewall-cmd --reload
sudo firewall-cmd --list-all

client side
--------------
yum install nfs-utils
mkdir -p /mnt/nfs/var/nfsshare

mount -t nfs ip_nfs_server:/path/to/source-server /path/to/target-client
mount -t nfs 192.168.101.100:/var/nfsshare /mnt/nfs/var/nfsshare/

df -kh

--

https://www.suse.com/documentation/sle-ha-12/singlehtml/book_sleha_techguides/book_sleha_techguides.html