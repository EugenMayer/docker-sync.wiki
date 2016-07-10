## Docker Sync

Introduction under <http://docker-sync.io>

##TOC

* [[1. Installation|1. Installation]]
* [[2. Configuration|2. Configuration]]
* [[2.1. Docker-sync commands|2.1 Docker sync Commands]]
* [[3. Tests|3. Tests]]
* [[4. Performance|4. Performance]]
* [[5. Changelog|5. Changelog]]

Also advanced topics
* [[Alternatives to docker sync]]
* [[Behind the scenes]]
* [[Docker sync as library]]

---

## Installation
[![Gem Version](https://badge.fury.io/rb/docker-sync.svg)](https://badge.fury.io/rb/docker-sync)

```
gem install docker-sync
brew install fswatch
```

For more see [[installation|1. Installation]]

## Boilerplate / Quickstart

[See the boilerplate](https://github.com/EugenMayer/docker-sync-boilerplate) for a simple, working example : 

## Usage

1. Create a ```docker-sync.yml``` configuration in your project root, see [[configuration|2. Configuration]]
1. Adjust your ```docker-compose.yml``` [[as explained here|2. Configuration]]
1. Cool new stuff: run ```docker-sync-stack start``` to start sync services and docker-compose at the same time

Alternatively to ```docker-sync-stack start``` you can do it manually 

1. start the syncronisation with ```docker-sync start``` and let docker-sync run in the background
1. In a new shell run after you started docker-sync ```docker-compose up```



**You can now boldly change your code and it will all end up int the app-containers**

For cleanup see [[cleanup|2.1 Docker sync Commands]]

## Tests (sync and performance)
See [[test|3. Tests]] in the Wiki
or checkout the [docker-sync-boilerplate](https://github.com/EugenMayer/docker-sync-boilerplate)

## Performance
See [[performance|4. Performance]] in the Wiki

**So the result**: No difference between shared and not shared. That's what we want. And thats faster then anything else.

## Other usages with docker-sync
- [[Docker sync as library]]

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

