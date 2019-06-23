Backup database sql
```
mysqldump -u root -p old_database > /tmp/nama_simpul.sql
(input password)
```
download data sql
```
rsync -r -v --progress -e ssh anri@demo.sikn.go.id:/tmp/nama_simpul.sql /tmp/
input password

```

download objek digital
```
rsync -r -v --progress -e ssh anri@demo.sikn.go.id:/usr/share/nginx/karangasem/uploads /tmp/karangasem
input password

cp -rf /tmp/karangasem/uploads /karangasem/uploads 
```

download logo
```
rsync -r -v --progress -e ssh anri@demo.sikn.go.id:/usr/share/nginx/karangasem/images/logo.png /tmp/
input password

cp -rf /tmp/logo.png /nama_simpul/images/
```

download favicon
```
rsync -r -v --progress -e ssh anri@demo.sikn.go.id:/usr/share/nginx/karangasem/favicon.ico /tmp/
input password

cp -rf /tmp/favicon.ico /nama_simpul/

chmod 644 images/logo.png
chmod 644 favicon.ico

```


1. hapus database (seluruh tabel dan data)
dieksekusi pada container database
docker exec -it container_id mysql -u root -p mysql -u root -p -e 'drop database atom;'
input password
contoh:
docker exec -it 600be7eefdcb mysql -u root -p -e 'drop database atom;'


2. membuat database (isi dengan tabel+data) bersumber dari backup sql
create database new_database character set utf8 collate utf8_unicode_ci;'
contoh:
docker exec -it 600be7eefdcb mysql -u root -p -e 'create database atom character set utf8 collate utf8_unicode_ci;'

3. copy file dari host ke container
docker cp /tmp/database.sql container_id:/tmp/database.sql
contoh:
mysql -u username -p new_database < /tmp/database.sql

4. restore database
masuk ke container
docker exec -it  600be7eefdcb /bin/bash

mysql -u root -p 'new_database < /tmp/database.sql;'
contoh:
mysql -u root -p atom < /tmp/karangasem.sql


### jalankan pada container atom
5. upgrade-sql
```
docker exec -it  a4b8718b39fa php symfony tools:upgrade-sql
```
6. index
```
docker exec -it  a4b8718b39fa php symfony search:populate
docker exec -it  a4b8718b39fa php symfony cc
```
untuk kebutuhan test create admin akun
```
docker exec -it  a4b8718b39fa php symfony tools:add-superuser --email="admin@sikn.go.id" --password="password" admin
```
ukuran header plugins/arDominionPlugin/css/main.css
empat bahasa default
default culture
default time

cek bahasa
cek worker



```