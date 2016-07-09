## start
## sync
## list

## clean
After you are done and probably either want to free up space or switch to a different project you might want to release the sync containers and volumes by

```
docker-sync clean
```

This will of course not delete anything on your host source code folders or similar, it just removes the container for rsync and its volumes. It does not touch you application stack.
