## docker-sync.yml
The file docker-sync.yml should be placed in the top-level folder of your project, so docker-sync can find it. The configuration will be searched from the point your run docker-sync from, traversing up the path tree

In there, you usually configure one ( or more ) sync points.

Below are all the available options, simple examples can be found in the [docker-sync-boilerplate](https://github.com/EugenMayer/docker-sync-boilerplate)

** IMPORTANT: Be sure to use a sync-name which is unique, since it will be a container name. Do not use your app name, but rather app-sync**

```
options:
  # optional, activate this if you need to debug something, default is false
  verbose: true
syncs:
  # IMPORTANT: this name must be unique and should NOT match your real applciation container name! 
  fullexample-sync:
    # which folder to watch / sync from - you can use tiled, it will get expanded. Be aware the then trailing slash makes a difference
    # if you add them, only the inner parts of the folder gets synced, otherwise the parent folder will be synced as top-level folder
    src: './data1'
    # which destination on the sync-container. Since you will use volumes_from to mount this, this should match your code-deployment location in the real container
    dest: '/var/www'
    # when a port of a container is exposed, on which IP does it get exposed. Localhost for docker for mac, something else for docker-machine
    sync_host_ip: 'localhost'
    # should be a unique port this sync instance uses on the host to offer the rsync service on
    sync_host_port: 10871
    # optionl, a list of excludes for rsync - see rsync docs for details
    sync_excludes: ['Gemfile.lock', 'Gemfile', 'config.rb', '.sass-cache/', 'sass/', 'sass-cache/', 'composer.json' , 'bower.json', 'package.json', 'Gruntfile*', 'bower_components/', 'node_modules/', '.gitignore', '.git/', '*.coffee', '*.scss', '*.sass']
    # optional: use this to switch to rsync verbose mode
    sync_args: '-v'
    # optional, a list of regular expressions to exclude from the fswatch - see fswatch docs for details

    # optional, default can be either rsync or unison
    sync_strategy: 'rsync'

    # optional, use this to map the files to a specific user on sync. Helps fixing permissions. You can use names and uids
    sync_user: 'test'
    # this does not user groupmap but rather configures the server to map
    # optional: usually if you map users you want to set the user id of your application container here
    sync_userid: '5000'
    # optional, use this to map the files to a specific group on sync. Helps fixing permissions, You can use names and guids
    sync_group: 'testgroup'
    # optional: usually if you map groups you want to set the group id of your application container here
    # this does not user groupmap but rather configures the server to map
    sync_groupid: '6000'

    watch_excludes: ['.*/.git', '.*/node_modules', '.*/bower_components', '.*/sass-cache', '.*/.sass-cache', '.*/.sass-cache', '.coffee', '.scss', '.sass', '.gitignore']
    # optional: use this to switch to fswatch verbose mode
    watch_args: '-v'
```

## docker-compose.yml
The sync-name, like fullexample in the example, is the container-name you should mount.
So in your docker-compose.yml you would add

```
version: "2"
services:
  someapp:
    image: alpine
    container_name: 'fullexample_app'
    # that the important thing
    volumes_from:
      - container:fullexample-sync:rw # will be mounted on /var/www
    command: ['watch', '-n1', 'cat /var/www/somefile.txt']
  otherapp:
    image: alpine
    container_name: 'simpleexample_app'
    command: ['watch', '-n1', 'cat /app/code/somefile.txt']
    # thats the important thing
    volumes_from:
      - container:simpleexample-sync:rw # will be mounted on /app/code

# thats the important thing
volumes:
  fullexample-sync:
    external: true
  simpleexample-sync:
    external: true
```

That's it, so just define that the volumes are created externally and then reference the volumes in your containers. Done.