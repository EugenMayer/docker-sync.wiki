This is a list of alternatives I know about, grouped by technology. Feel free to add ones I've missed.

#### NFS
Performance: In general, at least 3 times slower than **RSYNC**, often even more
 - [Dinghy](https://github.com/codekitchen/dinghy) (docker-machine only, no docker for mac)
 - [dlite](https://github.com/nlf/dlite) (docker-machine only, no docker for mac)
 - [dusty](http://dusty.gc.com/) (docker-machine only, no docker for mac)

#### Rsync
Performance: Exactly the performance you would have without shares. Perfect!
 - [docker-sync](https://docker-sync.io) - rsync can be used with docker-sync as well as a strategy, just set `sync_strategy: rsync`
 - [docker-dev-osx](https://github.com/brikis98/docker-osx-dev) (rsync, vbox only) - Hint: If you are happy with docker-machine and virtual box, this is a pretty solid alternative. It has been there for ages and is most probably pretty advanced. For me, it was no choice, since neither i want to stick to VBox nor it has support for docker-for-mac

#### Unison
Performance: Same as rsync, same normal container speed, no performance impact. Two way sync
 - [docker-sync](https://docker-sync.io) - unison can be used with docker-sync as well as a strategy, just set `sync_strategy: unison`
 - [Hodor](https://github.com/gansbrest/hodor) (should be as fast as rsync?)

Hint: You can choose to use Unison with docker-sync by adding sync_strategy: 'unison' to a sync-point too

### osxfs
Usually tries to implement complete transparent, dual-sided ( host container, container host ) sync. 
 - [docker-sync](https://docker-sync.io) yes we actually now implement osxfs based sync with native_osx as strategy, being the default synce 0.4.x - we use a special technique to ensure, we sync with osxfs but the container still runs at native speed, lets call it decoupled sync 
 - [docker-magic-sync](https://github.com/mickaelperrin/docker-magic-sync)
Hint: For now is not reliable due to bugs in osxfs


#### Native
Performance: I had everything, from 2-100 times slower then NFS and even more compared to rsync. **Useless**
 - dockertoolbox: virtualBox / fusion (native, horribly slow)
 - docker for mac (osxfs, 2/3 slower then NFS)
