Most of you do not want to inject docker-sync specific things into the production `docker-compose.yml` to keep it portable. There is a good way to achieve this very cleanly - on you should have done already for development, called docker-compose overrides

1. Create a `docker-compose.yml` ( you most proably have that one ) - that is your production file. Do not change anything here, just keep it like you would run for produciton
1. Create a `docker-compose-dev.yml` - this is were you put your overrides into. You will add the external volume and the mount here, also adding other development ENV variables you might need anyway

start your compose using

```
docker-compose -f docker-compose.yml -f docker-compose-dev.yml up
```

To simplify this, there is an [feature undergo](https://github.com/EugenMayer/docker-sync/issues/41) to let `docker-sync-stack` support this out of the box, by simply do

```
docker-sync-stack start
```

A good example for this is part of the boilerplate [here](https://github.com/EugenMayer/docker-sync-boilerplate/tree/master/splitted-compose)
