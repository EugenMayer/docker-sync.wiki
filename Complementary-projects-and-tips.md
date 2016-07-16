## HTTP Proxy and DNS

The HTTP Proxy and DNS used in [`dinghy`](https://github.com/codekitchen/dinghy) is available as a standalone project [`dinghy-http-proxy`](https://github.com/codekitchen/dinghy-http-proxy).  The proxy is based on jwilder's excellent
[nginx-proxy](https://github.com/jwilder/nginx-proxy) project, with modifications to make it more suitable for local development work. A DNS resolver is also added. By default it will resolve all `*.docker` domains to the Docker VM, but this can be changed.

## SSH-Agent Forwarding

If you need to access some private git repos or ssh servers, it could be useful to use have a ssh-agent accessible from your containers. [whilp/ssh-agent](https://github.com/whilp/ssh-agent) helps you to do so easily.

## Running composer or other tools like if they were on the host

If you run composer and other tools directly in containers, you could use a combination of the [`autoenv`](https://github.com/Tarrasch/zsh-autoenv) zsh plugin and a simple wrapper script to run it easily directly from the host. In your project folder, create a `.autoenv.zsh` file with the name of your container:

    autostash COMPOSER_CONTAINER='project_fpm_1'

then create a simple function in your `.zshrc`:

    composer () {
	if [ ! -z $COMPOSER_CONTAINER ]; then
		docker exec -it ${COMPOSER_CONTAINER} /usr/local/bin/composer --working-dir=/src -vv "$@"
	else
		/usr/local/bin/composer "$@"
	fi
    }
