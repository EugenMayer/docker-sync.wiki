Hint: Test machine is a:
 - i76600u
 - 16GB
 - SSD 
 - Sierra

# Native implementations
Those tests run without docker-sync or anything, just plain what you get out of the bax

## vmware-fusion - native

```
docker-machine create --driver vmwarefusion --vmwarefusion-cpu-count 2 --vmwarefusion-disk-size 50000 --vmwarefusion-memory-size 8000 default
```

```
docker run -it -v /Users/em/test:/var/www alpine time dd if=/dev/zero of=/var/www/test.dat bs=1024 count=100000                                       
100000+0 records in
100000+0 records out
real	0m 12.32s
user	0m 0.14s
sys	0m 2.22s
```
**12.31s**

## Docker for mac
- 8GB Ram
- 2 CPUs

```
docker run -it -v /Users/em/test:/var/www alpine time dd if=/dev/zero of=/var/www/test.dat bs=1024 count=100000
100000+0 records in
100000+0 records out
real	0m 20.55s
user	0m 0.04s
sys	0m 0.91s
```

# Docker-sync - Strategy: Native_osx
Get this repo and this boilerplate project
````
git clone https://github.com/EugenMayer/docker-sync-boilerplate
cd docker-sync-boilerplate/native_osx
docker-sync-stack start
```


## Vmware Fusion
Same hw/vm setup as above

```
docker exec -it nativeosx_app-unison_1 dd if=/dev/zero of=/var/www/test.dat bs=1024 count=100000
100000+0 records in
100000+0 records out
real	0m 0.32s
user	0m 0.02s
sys	0m 0.24s
```

## docker for mac
- 8GB Ram
- 2 CPUs

```
docker exec -it nativeosx_app-unison_1 time dd if=/dev/zero of=/var/www/test.dat bs=1024 count=100000
100000+0 records in
100000+0 records out
real	0m 0.28s
user	0m 0.02s
sys	0m 0.25s
```

# Docker-Sync - Strategy: Unison
Get this repo and this boilerplate project
````
git clone https://github.com/EugenMayer/docker-sync-boilerplate
cd docker-sync-boilerplate/unison
docker-sync-stack start
```

## docker for mac
- 8GB Ram
- 2 CPUs

```
docker exec -it unison_app-unison_1 time dd if=/dev/zero of=/var/www/test.dat bs=1024 count=100000
100000+0 records in
100000+0 records out
real	0m 0.36s
user	0m 0.01s
sys	0m 0.26s
```
