First, take a look at this diagram:

![DockerSync native_osx strategy overview](https://raw.githubusercontent.com/EugenMayer/docker-sync/master/doc/native_osx.png)

There are some important keypoints not notice here:

1.  we use OSXFS to mount your local host folder into the sync-container
1.  even though we do 1., we do not pass this on to the app-container directly, since this would lead to the horrible performance. 
1. instead of directly passing on `/host_sync` to the app-container we setup a **2-way-sync** in the sync-container using unison. This ensure that the actual READ/WRITE performance on the `/app_sync` folder is native-speed fast. 
1. what is mentioned in 3. is the actual keypoint. This makes all operations on `/app_sync` be asynchronious to `/host_sync`, since writing and reading on /app_sync does not include any OSXFS operations directly, **but shortly delayed and asynchronious**. 
1. Now we mount `/app_sync` to your app_container - since this happens in hyperkit, its a **docker LINUX** based native  mount, so native-speed
1. Your application thus runs as there would be no sync at all

## FAQ

### Why using OSXFS in the first place, not using `unison` as in the unison strategy to sync from the host to the sync-container

There are several reasons, one of the important ones is the performance. Since OSX has very bad filesystem events on HFS/APFS - watching the file-system for changes using `unox` or `fswatch` was creating a heavy CPU load - a CPU load which is very significant, even on a i7 4770k / 3.5GHz desktop CPU.

The second issue was dependencies - with native_osx you do not need to install anything on your macOS except the docker-sync gem. So no need to compile unox or instal unison manually, deploy with brew and fail along the way - just keeping you system clean.

### Is this strategy absolutely bullet proof?

No it is not, but it has been pretty battle proven already - the main issue is https://github.com/EugenMayer/docker-sync/issues/410 - so sometimes OSXFS just stops creating FS events on in they hyperkit container. This leads to an issue with our sync, since the `unison` daemon inside the app-sync  container relies on those events to sync the changes - it does not poll