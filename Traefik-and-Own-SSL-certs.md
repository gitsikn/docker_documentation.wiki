Created directories:
```
sudo mkdir -p /opt/traefik/certs
```
copy file *.crt dan *.key ke directory /opt/traefik/certs

```
sudo chmod 755 /opt/traefik
sudo chmod 750 /opt/traefik/certs
```

```
chmod 644 /opt/traefik/certs/publik.crt
chmod 600 /opt/traefik/certs/private.key 
```
membuat file *.toml


persistant env variable in centos 

add env variable on file /etc/environment

EMAIL=jatnikonm@anri.go.id

source /etc/environment


### Memeriksa Kecocokan .crt dan .key

Untuk memeriksa kecocokan (match) antara file .crt dan file .key yang berkaitan, dapat dilakukan dengan melakukan proses verifikasi sertifikat pada server atau dengan menggunakan perintah pada command line interface (CLI).

```
openssl x509 -noout -modulus -in server.crt | openssl md5
openssl rsa -noout -modulus -in server.key | openssl md5
```
Perintah tersebut akan menampilkan hash MD5 dari modulus sertifikat dan kunci privat yang dihitung secara terpisah. Jika kedua hash tersebut cocok, maka dapat disimpulkan bahwa file .crt dan .key tersebut cocok (match) satu sama lain. Namun, jika kedua hash tersebut tidak cocok, maka perlu dilakukan investigasi lebih lanjut untuk menemukan penyebabnya.
