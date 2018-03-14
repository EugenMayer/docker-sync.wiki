## Dependencies ( should get installed automatically on first start )
With native_osx we no longer have any host dependencies.

## Advanced / optional

Optionally, if you do not want to use unison or want a better rsync or use unison (than the built-in OS X one)


#### unison
```
# TODO: this is not possible right now until this PR gets merged for unison 2.51.2 https://github.com/Homebrew/homebrew-core/pull/25292
# brew install unison
```
unison [2.51.2](https://github.com/bcpierce00/unison/releases) can also be installed as an app now, including the binary. [Download](https://github.com/bcpierce00/unison/releases/download/v2.51.2/Unison-2.51.2.OS.X.zip) and install it .. ensure you uninstall the brew version also `brew uninstall --force unison`

we need unox as a filewatcher in addition
```
brew tap eugenmayer/dockersync
brew install eugenmayer/dockersync/unox
```
#### if you use rsync
```
brew install rsync
```

[Homebrew aka brew](http://brew.sh/) is a tool you need under OSX to install / easy compile other tools. You can use other tools/ways to install or compile fswatch, but those are out of scope for this docs. All we need is the binary in PATH.
