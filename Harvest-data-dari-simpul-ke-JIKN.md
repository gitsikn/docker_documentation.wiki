### Harvest data dari simpul ke JIKN

1. login ke server sumber data (ssh)
2. masuk ke direktori simpul (/usr/share/nginx/nama_simpul)
3. jalankan perintah export (arsip terpublikasi)
```
php symfony export:bulk --public --items-until-update=5 --single-slug="nama_slug" /home/anri/XML_FOR_JIKN/nama_deskripsi.xml
```
4. download file xml dari server sumber data ke server tujuan
```
rsync -r -v --progress -e ssh anri@103.28.21.27:/home/anri/XML_FOR_JIKN/arsip-statis-direktorat-pembangunan-desa-ditbangdes.xml /backup_data/
```

input password

copy file xml dari host ke atom container
docker cp /backup_data/arsip-statis-direktorat-pembangunan-desa-ditbangdes.xml 7db0f944fd2b :/tmp/arsip-statis-direktorat-pembangunan-desa-ditbangdes.xml

import file xml ke atom
php symfony import:bulk --output="/tmp/output-results.csv" /tmp 

