This is assuming Windows 10.

## Pre-requisites
[Docker](https://docs.docker.com/docker-for-windows/install/)

## Before Running the Server
Make sure you that you have executed 'nasher_install.bat' to build the module before continuing.

### Seeding the Treasures and Spawns
You **must** execute `run_server_dev_seed.bat` to create the needed database tables. The server will shut down if it does not detect if the databases are complete. Note: it takes about 5-10 minutes to finish it, so wait until the docker says the server has "exited" before closing it.

### Developer Functionality and DM whitelisting
If you want to whitelist public DM cd keys, add your own Discord webhook, and/or access developer functionality, edit [these 2das](https://github.com/b5635/the-frozen-north/tree/master/templates) and copy them to `override` for dev server functionality or `server/override` for production server functionality.

The entirety of the server folder and the override have gitignore rules to make sure these secrets are never committed. **Obviously, if you plan on committing this to an online repo, make double sure that these secrets aren't exposed.**
### Running the Development Server
Run `run_server_dev.bat` to start the server. 

**Make sure you have executed** `run_server_dev_seed.bat` **at least once it or it will shut down.**

### Running the Production Server
**Make sure you have executed** `run_server_dev_seed.bat` **at least once before running the following .bat file.**

Before running the production server, you will need to execute `update_server.bat` at least once to copy over the files needed. Do this after any time you have updated the module and wish to see it's changes. 

Also, create a text file in `server/config` and call it `nwserver.env`. Add these three lines below:

```
NWN_PORT=<PORT OF CHOICE>
NWN_PUBLICSERVER=1
NWN_SERVERNAME=<NAME OF SERVER>
```

Next, create a text file in `server` and call it `docker-compose.yml`. Add the following lines (pulled from the dev yml files):
```
version: "3.7"

services:
    tfn-server:
        hostname: tfn_server
        container_name: tfn_server
        image:  nwnxee/unified:519ec3c
        env_file:            
            - ${PWD-.}/config/common.env
            - ${PWD-.}/config/nwserver.env
        restart: unless-stopped
        stdin_open: true
        tty: true
        volumes:
            - ${PWD-.}/logs:/nwn/run/logs.0
            - ${PWD-.}/:/nwn/home
            - ${PWD-.}/logs:/nwn/data/bin/linux-x86/logs.0
        ports:
            - "<PORT OF CHOICE>:<PORT OF CHOICE>/udp"
```

Finally, execute `run_server.bat` to start the docker instance for the server.

If you run into any issues, please hop into [Discord](https://discord.gg/qKqRUDZ) and I will help.