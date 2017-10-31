First, take a look at this diagram:

![DockerSync native_osx strategy overview](https://raw.githubusercontent.com/EugenMayer/docker-sync/master/doc/native_osx.png)

There are some important keypoints not notice here:

1.  we use OSXFS to mount your local host folder into the sync-container
1.  even though we do 1., we do not pass this on to the app-container directly, since this would lead to the horrible performance. 
1. instead of directly passing on `/host_sync` to the app-container we setup a **2-way-sync** in the sync-container using unison. This ensure that the actual READ/WRITE performance on the `/app_sync` folder is native-speed fast. 
1. what is mentioned in 3. is the actual keypoint. This makes all operations on `/app_sync` be asynchronious to `/host_sync`, since writing and reading on /app_sync does not include any OSXFS operations directly, **but shortly delayed and asynchronious**. 
