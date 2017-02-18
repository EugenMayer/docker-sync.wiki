If you want to help us testing the new 0.2.0 release, you can install it manually ( and uninstall it and go back )

## easy pre-published version

    gem install -v0.2.0.beta5 docker-sync

## installation of 0.2.0 (latest, from source)

    git clone -b release/0.2.0 https://github.com/EugenMayer/docker-sync
    cd ./docker-sync/
    ./deploy_locally.sh

## go back to the stable 0.1.5

    gem uninstall docker-sync -v 0.2.0-beta5
    gem install docker-sync