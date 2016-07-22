This is a list of alternatives i know of, grouped by technology. feel free to add things.

#### NFS
Performance: In general, at least 3 times slower then **RSYNC**, ofter even more

 - [Dinghy](https://github.com/codekitchen/dinghy) (docker-machine only)
 - [dlite](https://github.com/nlf/dlite) (docker-machine only)

#### Rsync
Performance: Exactly the performance you would have without shares. Perfect!
 - [docker-dev-osx](https://github.com/brikis98/docker-osx-dev) (rsync, vbox only) - Hint: If you are happy with docker-machine and virtual box, this is a pretty solid alternative. It has been there for ages and is most probably pretty advanced. For me, it was no choice, since neither i want to stick to VBox nor it has support for docker-for-mac

#### Unison
Performance: The same as rsync, so normal container speed, no performance impact. Two way sync
 - [Hodor](https://github.com/gansbrest/hodor) (should be as fast as rsync?)

Hint: You can chose to use unison with docker-sync by adding sync_strategy: 'unison' to an sync-point also

### OSXFS
Usually tries to implement complete transperent, dual-sidede ( host container, container host ) sync. 
 - [docker-magic-sync](https://github.com/mickaelperrin/docker-magic-sync)
Hint: For now not reliable due to bugs in osxfs

####Native

Performance: I had everything, from 2-100 times slower then NFS and even more compared to rsync. **Useless**
 - dockertoolbox: virtualBox / fusion (native, horribly slow)
 - docker for mac (osxfs, 2/3 slower then NFS)
