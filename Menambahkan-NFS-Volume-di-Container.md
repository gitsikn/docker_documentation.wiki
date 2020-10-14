 ...
 ```` 
#atom (stable/2.4.x)      
      - harvest_data:/atom/src/xml:rw
      
volumes:
  harvest_data:
    driver_opts:
      type: 'nfs'
      o: 'addr=192.168.101.30,nolock,soft,rw'
      device: ':/export/harvest_data'
....

```