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
rsync -r -v --progress -e ssh anri@demo.sikn.go.id:/usr/share/nginx/karangasem/uploads /karangasem
input password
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
```