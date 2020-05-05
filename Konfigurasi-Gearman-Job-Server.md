Referensi:
https://www.accesstomemory.org/en/docs/2.5/admin-manual/installation/asynchronous-jobs/#installation-asynchronous-jobs

> Server AtoM dan Server gearman dibuat terpisah  

1. Install gearman-job-server di ubuntu  
```
sudo apt-get install gearman-job-server
```
2. Cek stastus gearman  
`systemctl status gearman-job-server`

3. Ubah nilai pada file
> /lib/systemd/system/gearman-job-server.service  

tambahkan --listen=0.0.0.0 --port=4730 pada ExectStart
menjadi  
`ExecStart=/usr/sbin/gearmand --listen=0.0.0.0 --port=4730 --pid-file=/run/gearman/server.pid --log-file=/var/log/gearman-job-server/gearman.log`

4. ubah file pada
`/usr/share/nginx/jikn2020/config/gearman.yml `

menjadi   

`servers:`
    `default: 192.168.101.73:4730`

untuk melihat pilihan perintah gunakaan  

`gearmand -h`


