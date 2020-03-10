
### menampilkan objek digital berdasarkan jenis
```
SELECT
now() as time_sec,
COUNT(CASE WHEN mime_type = 'image/jpeg' THEN 1 ELSE NULL END) AS jpeg,
COUNT(CASE WHEN mime_type = 'application/pdf' THEN 1 ELSE NULL END) AS pdf
FROM digital_object
where object_id is not null
```

```
select count(level_of_description_id) as jml_level_deskripsi,term_i18n.name
from information_object
inner join term
on information_object.level_of_description_id = term.id
inner join term_i18n
on term.id = term_i18n.id
where term_i18n.culture = 'id'
group by (level_of_description_id)
order by jml_level_deskripsi ASC ;
```