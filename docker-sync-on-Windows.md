
> *Windows support is still to be considered BETA - do not get to crazy if we have bugs!*


This guide provides detailed instructions on getting docker-sync running on Ubuntu Bash for Windows (WSL). This guide likely contains errors and assumptions that may not be correct for your configuration. That said, it should get you up and running with minimal tweaks.

### My Setup
* Windows 10 Pro 1703 (creators update) **REQUIRED**
* Docker for Windows 17.03.1-ce-win10 (11972) stable

### Directions

#### 1. Enable Windows subsytem for linux
	Windows Control Panel - Turn Windows Features on of Off
	Check Windows Subsystem for Linux (beta) near the bottom
#### 2. Make sure developer mode is enabled
	Settings -> For Developers -> Ensure developer mode is selected	
#### 3. Install Bash for Windows
	Open command prompt and type 'lxrun /install'
        
**If bash for windows was already installed before the creators update you may need to [re-install](https://blogs.msdn.microsoft.com/commandline/2016/10/19/wsl-adds-ubuntu-16-04-xenial-support/) it to get the latest distro**

#### 4. Launch and update Ubuntu
	Bash on Ubuntu Windows is now an 'app' on your system. Launch it
	Update the OS - sudo apt-get update
                    sudo apt-get upgrade	
#### 5. Install Docker
	Follow these instructions to install docker in WSL bash:
	https://docs.docker.com/engine/installation/linux/ubuntu/
	*Note the docker server doesn't work on WSL - we will expose Docker for Windows to WSL later
#### 6. Install Docker Compose
	sudo apt install docker-compose
	Or if that does not work, follow these instructions in WSL bash:
	https://docs.docker.com/compose/install/
#### 7. Install Ruby and Ruby-dev
	sudo apt-get install ruby ruby-dev
#### 8. Install docker-sync
	sudo gem install docker-sync
#### 9. Set your docker host as an ENV variable	
	Add 'export DOCKER_HOST=tcp://127.0.0.1:2375' or whatever your docker host is to your .bashrc
	*Note in Docker for Windows settings check 'Expose daemon on tcp://localhost:2375 without TLS' to expose docker to WSL
#### 10. Install Unison
	sudo apt-get install ocaml
	sudo apt-get install make
	wget https://github.com/bcpierce00/unison/archive/2.48.4.tar.gz
	tar xvf 2.48.4.tar.gz
	cd unison-2.48.4
	make UISTYLE=text
	sudo cp src/unison /usr/local/bin/unison
	sudo cp src/unison-fsmonitor /usr/local/bin/unison-fsmonitor
#### 11. Profit?

You now have a working version of docker-sync via the unison strategy. In your home directory in WSL you can link your projects from windows (/mnt/c/blah/blah/) and run docker-sync or docker-sync-stack. The rest of your workflow should be the same as before in either cmd or powershell, or some other windows terminal.

#### 12. Sample docker-syc.yml
```
	version: "2"
	options:
	  verbose: true
	syncs:
	  app-unison-sync: # tip: add -sync and you keep consistent names als a convention
	    sync_args: ['-perms=0'] #required for two way sync ie generators, etc
	    sync_strategy: 'unison' 
	    sync_host_ip: '127.0.0.1' #host ip isn't properly inferred
	    sync_excludes: ['.gitignore', '.idea/*','.git/*', '*.coffee', '*.scss', '*.sass','*.log']
	    src: './'
```



