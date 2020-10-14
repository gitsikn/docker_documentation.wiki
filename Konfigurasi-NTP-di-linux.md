Konfigurasi NTP dilinux

yum install ntp 

nano /etc/ntp.conf 

update  

server 0.id.pool.ntp.org iburst  
server 1.id.pool.ntp.org iburst  
server 2.id.pool.ntp.org iburst  
server 3.id.pool.ntp.org iburst  
