1. masuk ke DNS (Cloudflare), password terdapat pada aplikasi password management dengan keyword: cloudflare    
2. masuk ke domain sikn.go.id > DNS > Add record   
contoh:   
> name: semarangkab  
> content: 103.147.68.251  
> proxy status: DNS Only   
3. tambahkan domain dan IP internal di file rules.toml  
pada bagian frontend dan backend sesuai dengan urutan yang ada sebelumnya   
4. masuk melalui VPN  
5. restart docker pada IP Server 192.168.101.54  
```
> systemctl restart docker
```   
6. upload (replace) file rules.toml dengan menggunakan WinSCP ke lokasi /opt/traefik/   
7. login ke portainer > restart container traefik pada web ui: 192.168.101.54:9000   
8. test (akses domain dengan menggunakan ip public)   
