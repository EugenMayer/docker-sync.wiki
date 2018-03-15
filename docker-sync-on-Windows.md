> *Windows support is still to be considered BETA - do not get to crazy if there are some bugs!*

This guide provides detailed instructions on getting docker-sync running on Windows Subsystem for Linux. 
As the time goes by this instructions may not always be updated, still it is pretty straightforward and it should set you up and running with minimal tweaks.

### My Setup
* Windows 10 Pro 1709 _Pro SKU required for using Docker for Windows (Hyper-V), also update your system to the latest available version from MS_
* Docker for Windows CE 18.03.0-ce-rc3-win56 (16433) edge (stable version should also work fine)
* Debian GNU/Linux (downloaded from the Windows Store)

### Directions

#### 1. Enable WSL
	Windows Control Panel - Turn Windows features On or Off
	Check Windows Subsystem for Linux near the bottom
#### 2. Install a distro
        Open the Microsoft Store and search for 'linux'.
        You will be then able to choose and install Debian, SUSE, openSUSE, Ubuntu, etc..
        Direct link for Debian GNU/Linux => https://www.microsoft.com/en-us/store/p/debian-gnu-linux/9msvkqc78pk6
#### 4. Launch and update
	The distro you choose is now an 'app' on your system. Launch it
	Update the OS - sudo apt-get update
                    sudo apt-get upgrade	
#### 5. Install Docker
	Follow these instructions to install Docker in WSL:
	https://docs.docker.com/engine/installation/linux/ubuntu/
	*Note the Docker Server doesn't work on WSL - we will expose Docker for Windows to WSL later
#### 6. Install Docker Compose
	sudo apt install docker-compose
	Or if that does not work, follow these instructions in WSL bash:
	https://docs.docker.com/compose/install/
#### 7. Install Ruby and Ruby-dev
	sudo apt-get install ruby ruby-dev
#### 8. Install docker-sync
	sudo gem install docker-sync
#### 9. Set your docker host as an ENV variable	
	Add 'export DOCKER_HOST=tcp://127.0.0.1:2375' or whatever your Docker host is to your .bashrc
	*Note in Docker for Windows settings check 'Expose daemon on tcp://localhost:2375 without TLS' to expose docker to WSL
#### 10. Compile and install OCaml
         Before doing this please check out first the Unison release changelog and ensure that the OCaml version that 
         you're installing is compatible. (https://github.com/bcpierce00/unison/releases)
         As for now it's as follows:
         sudo apt-get install make
         wget http://caml.inria.fr/pub/distrib/ocaml-4.06/ocaml-4.06.0.tar.gz
         tar xvf ocaml-4.06.0.tar.gz
         cd ocaml-4.06.0.tar.gz
         ./configure
         make world
         make opt
         sudo umask 022
         sudo make install
         sudo make clean
#### 11. Compile and install Unison
        Look up to the latest Unison release (https://github.com/bcpierce00/unison/releases) and download the source code.
	As for now it's as follows:
        wget https://github.com/bcpierce00/unison/archive/v2.51.2.tar.gz
	tar xvf v2.51.2.tar.gz
	cd v2.51.2.tar.gz
	make UISTYLE=text
	sudo cp src/unison /usr/local/bin/unison
	sudo cp src/unison-fsmonitor /usr/local/bin/unison-fsmonitor
#### 12. Profit?

You now have a working version of docker-sync via the Unison strategy. 
In your home directory in WSL you can link your projects from Windows (/mnt/c/blah/blah/) and run docker-sync or docker-sync-stack. 
The rest of your workflow should be the same as before in either Command Prompt, PowerShell, or some other Windows terminal.

#### Sample docker-sync.yml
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



