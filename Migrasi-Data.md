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
