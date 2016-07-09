**0.0.8** Fix unison startup
- Fixed isseu during unison startup #4

**0.0.7** Convinience / Bugfixes
- Fixed container-re-usage issue
- **add the possibility to map user/group on sync**
- Add preconditions to properly detect if fswatch, unison, docker, and others are in proper state
- Better log output
- Do no longer enforce verbose flag
- remove colorize
- be less verbose in normal mode
- Fixed source code mapping when using test
- renamed test to example

**0.0.6** Critical issue in sync
- Fixing critical issue where sync has been called using the old sync:sync syntax - not syncing at all

**0.0.5** Unison support
- Added unison support