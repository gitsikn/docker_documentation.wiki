### Ubuntu

pada ubuntu lolkasi CA pada /usr/local/share/ca-certificates 
copy ke .crt ke  /usr/local/share/ca-certificates 
sudo update-ca-certificates

centos
copy public key to /etc/pki/ca-trust/source/anchors 
update-ca-trust

### Centos

copy cetificate ke direktori berikut: 
> /etc/pki/ca-trust/source/anchors/  

`update-ca-trust`

certificate dapat dalam format .pem/.crt yang bisa didownload melalui browser

### Ubuntu

### Alphine (docker)
Referensi: 

`update-ca-certificates`