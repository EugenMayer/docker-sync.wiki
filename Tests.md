## Tests (sync and performance)

Hint: You can also use the [docker-sync-boilerplate](https://github.com/EugenMayer/docker-sync-boilerplate)

Pull this repo and then
```
cd docker_sync/test
thor sync:start
```
Let this process running

Open a new shell

```
cd docker_sync/test
dc up
```

This starts to containers which cat the file we sync ( data1/somefile.txt and data2/somefile.txt )

Open a third shell and run

```
cd docker_sync/test
echo "NEWVALUE" >> data1/somefile.txt
echo "NOTTHEOTHER" >> data2/somefile.txt
```

Check the docker-compose logs and you see that the files are updated.

Performance

```
docker exec -i -t fullexample_app time dd if=/dev/zero of=/var/www/test.dat bs=1024 count=100000
```
