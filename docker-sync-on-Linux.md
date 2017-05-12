> *Linux support is still to be considered BETA - do not get to crazy if we have bugs!*

## Dependencies
Default sync strategy for linux (native) do not need any host dependencies.

## Advanced / optional

Optionally, if you want to use unison or rsync, then you would need to install some more stuff.

The following instruction are written for Ubuntu, if you're using other linux flavor, you might need to adjust some stuff like using a different package manager.

### Installing Unison

The Ubuntu package for [unison](http://packages.ubuntu.com/xenial/unison) doesn't come with `unison-fsmonitor`, as such, we would need to build from source.

```bash
sudo apt-get install build-essential ocaml
wget https://github.com/bcpierce00/unison/archive/2.48.4.tar.gz
tar xvf 2.48.4.tar.gz
cd unison-2.48.4
make UISTYLE=text
sudo cp src/unison /usr/local/bin/unison
sudo cp src/unison-fsmonitor /usr/local/bin/unison-fsmonitor
```

### Installing rsync

`rsync` should already come by default, but you might need to activate it. Check if `rsync.service` is activated by doing

```bash
$ systemctl list-unit-files | grep rsync
rsync.service                          disabled
```

and enable it by creating a new file at `/etc/rsyncd.conf` (if it doesn't exist already) with the following content:

```
pid file = /var/run/rsyncd.pid
lock file = /var/run/rsync.lock
log file = /var/log/rsync.log
port = 10872
```

and then run the following 2 command:

```bash
$ sudo systemctl enable rsync.service
Synchronizing state of rsync.service with SysV init with /lib/systemd/systemd-sysv-install...
Executing /lib/systemd/systemd-sysv-install enable rsync

$ sudo systemctl start rsync.service
```

You should need to do this one, since the service will automatically start from the next reboot.