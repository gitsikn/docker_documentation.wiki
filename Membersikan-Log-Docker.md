Membersikan Log Docker 


melihat seluruh kontainer 
```
docker ps -aq = $(docker ps -aq)
truncate -s 0 $(docker inspect --format='{{.LogPath}}' $(docker ps -aq))
```