Use the sample-setup [described here](https://github.com/EugenMayer/docker_sync/wiki/Tests)  and try it yourself

This writes on a folder which is share/synced
```
docker exec -i -t fullexample_app time dd if=/dev/zero of=/var/www/test.dat bs=1024 count=100000
100000+0 records in
100000+0 records out
real	0m 0.11s
user	0m 0.00s
sys	0m 0.11s
```

This writes on a folder which is NOT shared
```
docker exec -i -t fullexample_app time dd if=/dev/zero of=/test.dat bs=1024 count=100000      1 ↵
100000+0 records in
100000+0 records out
real	0m 0.15s
user	0m 0.02s
sys	0m 0.13s
```

**So the result**: No difference between shared and not shared. That's what we want. And thats faster then anything else.