## Docker Sync

Introduction under <http://docker-sync.io>

## TOC

* [[1. Installation|1. Installation]]
  * [OSX](https://github.com/EugenMayer/docker-sync/wiki/docker-sync-on-OSX)
  * [Linux](https://github.com/EugenMayer/docker-sync/wiki/docker-sync-on-Linux)
  * [Windows](https://github.com/EugenMayer/docker-sync/wiki/docker-sync-on-Windows)
  * [FreeBSD](https://github.com/EugenMayer/docker-sync/wiki/docker-sync-on-freebsd)
* [[1.2 Upgrade Guide|1.2-Upgrade-Guide]]
* [[2. Configuration|2. Configuration]]
* [[2.1. docker-sync commands|2.1 sync commands]]
* [[2.2. docker-sync-stack commands|2.2 sync stack commands]]
* [[2.3. daemon mode|2.3-daemon-mode]]
* [[3. Tests|3. Tests]]
* [[4. Performance|4. Performance]]
* [[5. Changelog|5. Changelog]]
* [[6. Development|6. Development]]
* [[7. Script your own logic|7. Scripting with docker sync]]
* [[8. Sync Strategies Guide|8.-Strategies]]

Also advanced topics
* [[Alternatives to docker sync]]
* [[Behind the scenes]]
* [[Scripting|7. Scripting with docker sync]]
* [[Contributing|6. Development]]
* [[Complementary Projects and Tools|Complementary-projects-and-tips]]
* [[Keep your docker-compose.yml portable|Keep-your-docker-compose.yml-portable]]
* [[Variable Replacement / Dynamic configuration|Variable-Replace---Dynamic-Configuration]]
* [[Improve stability by enabling monitoring|native_OSX-advanced---monitoring]]

---

## Installation
[![Gem Version](https://badge.fury.io/rb/docker-sync.svg)](https://badge.fury.io/rb/docker-sync)

```
gem install docker-sync
```

For more see [[installation|1. Installation]]

## Boilerplate / Quickstart

[See the boilerplate](https://github.com/EugenMayer/docker-sync-boilerplate) for a simple, working example : 

## Usage

1. Check the [strategies guide](https://github.com/EugenMayer/docker-sync/wiki/8.-Strategies) to pick the optimal strategy for your project.
1. Create a `docker-sync.yml` (`.yaml` is [not supported](https://github.com/EugenMayer/docker-sync/issues/617)) configuration in your project root, see: [[configuration|2. Configuration]]
1. Adjust your `docker-compose.yml` (`.yaml` is [not supported](https://github.com/EugenMayer/docker-sync/issues/617)) [[as explained here.|2. Configuration]]
1. Start the synchronisation with `docker-sync start` and let docker-sync run in the background.
1. In a new shell run `docker-compose up`, after you start docker-sync.

Alternatively to `docker-sync start` you can do it all in one step:

1. Run `docker-sync-stack start` to start sync services and docker-compose at the same time.


**You can now boldly change your code and it will all end up in the app-containers**

For cleanup see [[cleanup|2.1 sync commands]]

## Scripting with docker-sync / scaffolding

If you want to run custom logic right after docker-sync started, use it as a library. Its pretty simple, just se here [[Scripting with docker sync|7. Scripting with docker sync]]

## Development
**You need to customize?** In short, check [[development|6. Development]] its fairly simple.

**You miss something?**
- You do not like rsync/unison, you do like NFS more? Or you like to try using ```docker cp``` instead of the other? 
- You like to use a different watcher as fswatch (cli) or implement your own fsevents?

Please do **not start** a other, new project like the mentioned [[alternatives|Alternatives to docker sync]] - which do differ basically in exactly that. Rather pick up [[development|6. Development]] and
 - add NFS as a sync strategy and add a "fsevents propagator" as a watch-strategy
 - implement ```docker cp``` as a sync strategy
 - implement your own watcher or use a dummy watcher ( disabled ) and use an external one and just run ```docker-sync sync``` in your project root

**Lets join efforts, finally. Seriously :)**

## Tests (sync and performance)
See [[test|3. Tests]] in the Wiki
or checkout the [docker-sync-boilerplate](https://github.com/EugenMayer/docker-sync-boilerplate)

## Performance
See [[performance|4. Performance]] in the Wiki

**So the result**: No difference between shared and not shared. That's what we want. And thats faster then anything else.

## Other usages with docker-sync
- [[Scripting with docker-sync / docker-sync as a library|7. Scripting with docker sync]]

## Thanks to
Without the following projects, this project would be empty space and worth nothing. All the credits to them

 - [fswatch](https://emcrisostomo.github.io/fswatch)
 - [rsync](https://de.wikipedia.org/wiki/Rsync)
 - [unison](https://www.cis.upenn.edu/~bcpierce/unison/)
 - [thor](https://github.com/erikhuda/thor)
 - [Homebrew](http://brew.sh/)
 - [docker-compose](https://github.com/xeger/docker-compose)

## Contributions
**Hell yes**. Pull-requests, Feedback, Bug-Issues are very welcome.

## Alternatives

See [[alternatives|Alternatives to docker sync]]

## License
GPL3ish :)

