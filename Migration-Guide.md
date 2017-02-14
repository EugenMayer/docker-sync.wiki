## `0.2.0+` 

#### unison exclude syntax is `Name` by default now - migrate your entries
Prior 0.2.0 the exclude default syntax of the unison strategy was "Path" - since we decided that this is counter-intuitive in most cases, we change the default to `Name` - please see the [unison documentation for more](http://www.cis.upenn.edu/~bcpierce/unison/download/releases/stable/unison-manual.html#ignore) - mostly you would have expected the `Name` behavior anyway, so you want to stick with it.
TLTR: `Path` math matches the exact path ( not sub-directories ) while name just matches string on the path - no matter which "nesting level".
You can though go back to `Path` by setting [sync_exclude_type](https://github.com/EugenMayer/docker-sync/blob/master/example/docker-sync.yml#L56) to 'Path'.

See this [issue](https://github.com/EugenMayer/docker-sync/issues/133)

#### rsync trailing slash changes
Prior 0.2.0 the trailing slash was automatically added - but now you have to do this explicitly
If you define a rsync sync, you most probably want to sync the inner folder into you destination, without creating the parent folder / syncing it. This trailing slash `./your-code/` ensures exactly that, so `your-code` will not be created on your destination, you anything inside it will be synced

#### default sync is now unison (from rsync to unison)
If you did not provide the sync_strategy setting prior 0.2.0 - rsync was used. Starting with 0.2.0 unison(dual sided) is the new default, so a 2 way sync. Beside its just being better, faster after the initial sync and also offers 2-way sync, it has a new Exclude-syntax. With 0.2.0 the `Name` exclude syntax is used, ensure you adjust your rsync ones to fit those
See this [issue](https://github.com/EugenMayer/docker-sync/issues/115)

#### do no longer use container: as mount syntax
Do no longer use `container:app-sync:rw` as volume mount for the sync container, but rather `app-sync:/var/www:rw`
See this [issue](https://github.com/EugenMayer/docker-sync/issues/116)

