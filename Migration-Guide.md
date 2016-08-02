## 0.1.0+ unison to unison-unox

Starting with the 0.1.0 release, the old unison strategy has been replaced with unison-unox, while the old one is now called unison-singlesided. This was decided since there are only benifits in the full transparent sync from and to the app containers, compared to singlesided syncing only to the app container.

To ensure, you either run smooth with the new unison, or change so you can still use unison-singlesided ( old unison) , do the following.

### (recommended) switch to the new unison

1. Keep the strategy name as 'unison;
1. remove the follwing options: sync_host_port, unison-dualside_host_ip, unison-dualside_host_server_port
1. (optional) add max_inotify_watches, see the [documentation](https://github.com/EugenMayer/docker-sync/blob/master/example/docker-sync.yml#L78)

### Staying with the old unison ( now unison-singlesided )
Just rename the strategy from unison to unison-singlesided . Thats it