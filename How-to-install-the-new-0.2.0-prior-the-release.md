If you want to help us testing the new 0.2.0 release, you can install it manually ( and uninstall it and go back )

## installation of 0.2.0-beta1

    git clone -b release/0.2.0 https://github.com/EugenMayer/docker-sync
    cd ./docker-sync/
    ./deploy_locally.sh

## go back to the stable 0.1.5

    gem uninstall docker-sync -v 0.2.0-beta1
    gem install docker-sync