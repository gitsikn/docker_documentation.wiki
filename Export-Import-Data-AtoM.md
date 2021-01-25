FORMAT CSV

**export deskripsi berdasrkan pada repository**

php symfony csv:export --criteria="i.repository_id = (SELECT object_id FROM slug WHERE slug='dinas-perpustakaan-dan-kearsipan-daerah-kabupaten-sambas')" /harvest_data/csv

###import csv melalui portainer

php symfony csv:import --update="delete-and-replace" /atom/src/csv/sambaskab.csv --source-name="sambaskab.csv"

/atom/src/csv