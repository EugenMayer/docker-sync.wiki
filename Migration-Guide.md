## `0.1.0+` (old) unison to (new) unison

Starting with the 0.1.0 release, the old unison strategy has been replaced with `unison-unox`, while the old one is renamed to `unison-singlesided`. This was decided since there are only benefits in the full transparent sync from and to the app containers, compared to `singlesided` syncing only to the app container.

To ensure, you either run smooth with the new unison, or change so you can still use unison-singlesided ( old unison) , do the following.

### (recommended) switch to the new unison
You do not need to change anything, it will work out of the box, offering you a 2-way sync.

### Staying with the old unison ( now unison-singlesided )
Just rename the strategy from unison to unison-singlesided . Thats it

## `0.1.0+` unison-dualside has been removed - replaced by unison-unox

If you have used unison-dualside beforehand, you know have to switch to the strategy 'unison', which stands for unison-unox, a transparent 2 way sync. To do so:

1. Rename your strategy to 'unison'
1. remove the follwing options: sync_host_port, unison-dualside_host_ip, unison-dualside_host_server_port

## `0.1.0+` Docker_rsync:SyncManager became Docker_sync:SyncManager

Due to this refactor, if you used docker-sync as a script for scaffolding, you will need to fix this referece
