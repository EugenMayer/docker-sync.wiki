We use docker-sync as a library in our own docker-stack startup script. It starts the docker-compose stack using
a ruby gem [docker-compose](https://github.com/EugenMayer/docker-compose) all this wrapped into a thor task. So
 - start docker-sync
 - start a docker-compose stack based on some arguments like --dev and load the specific docker-compose files for that using [docker-compose](https://github.com/xeger/docker-compose)