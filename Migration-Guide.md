## `0.2.0+` do no longer use container: as mount syntax
Do no longer use `container:app-sync:rw` as volume mount for the sync container, but rather `app-sync:/var/www:rw`
See this [issue](https://github.com/EugenMayer/docker-sync/issues/116)

## `0.2.0+` unison exclude syntax is `Name` by default now - migrate your entries
Prior 0.2.0 the exclude default syntax of the unison strategy was "Path" - since we decided that this is counter-intuitive in most cases, we change the default to `Name` - please see the [unison documentation for more](http://www.cis.upenn.edu/~bcpierce/unison/download/releases/stable/unison-manual.html#ignore) - mostly you would have expected the `Name` behavior anyway, so you want to stick with it.
TLTR: `Path` math matches the exact path ( not sub-directories ) while name just matches string on the path - no matter which "nesting level".
You can though go back to `Path` by setting [sync_exclude_type](https://github.com/EugenMayer/docker-sync/blob/master/example/docker-sync.yml#L56) to 'Path'.

See this [issue](https://github.com/EugenMayer/docker-sync/issues/133)

## `0.2.0+` default sync is now unison (from rsync to unison)
If you did not provide the sync_strategy setting prior 0.2.0 - rsync was used. Starting with 0.2.0 unison(dual sided) is the new default, so a 2 way sync. Beside its just being better, faster after the initial sync and also offers 2-way sync, it has a new Exclude-syntax. With 0.2.0 the `Name` exclude syntax is used, ensure you adjust your rsync ones to fit those
See this [issue](https://github.com/EugenMayer/docker-sync/issues/115)

--------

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
