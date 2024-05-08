This is assuming Windows 10.

## Pre-requisites
[Docker](https://docs.docker.com/docker-for-windows/install/)

The scripts here assume docker-compose standalone. For Windows, this seemingly can be installed with the installer, but for Linux, see [here](https://docs.docker.com/compose/install/other/#install-compose-standalone).
Simply running `sudo apt-get install docker-compose` apparently installs a version that is old and lacks the necessary functionality for these compose files.

### Edit Docker Compose
Go to the `server` folder, make a copy of `docker-compose-template.yml` and re-name it to `docker-compose.yml`. Configure it as you wish.

### Developer Functionality and DM whitelisting
If you want to whitelist public DM cd keys, add your own Discord webhook, and/or access developer functionality, edit [these 2das](https://github.com/b5635/the-frozen-north/tree/master/templates) and copy them to `override` for dev server functionality or `server/override` for production server functionality.

The entirety of the server folder and the override have gitignore rules to make sure these secrets are never committed. **Obviously, if you plan on committing this to an online repo, make double sure that these secrets aren't exposed.**
### Running the Development Server
Run `win_run_server_dev.bat` to start the server. 

### Running the Production Server

Also, create a text file in `server/config` and call it `nwserver.env`. Add these three lines below:

```
NWN_PORT=<PORT OF CHOICE>
NWN_PUBLICSERVER=1
NWN_SERVERNAME=<NAME OF SERVER>
```

Next, create a text file in the `server` folder and call it `docker-compose.yml`. You can use [this file](https://github.com/b5635/the-frozen-north/blob/master/server/docker-compose-template.yml) as a template.

### InfluxDB/Grafana

These are not needed to run the server, but offer some profiling functionality which can be interesting and useful.

Make a copy of `/config/grafana-template.env`, and save it as just `grafana.env`. Edit the contents of this with a password to log into Grafana.

Make a copy of `/config/influxdb-template.env`, and save it as just `influxdb.env`. 

Make a copy of `/grafana-provisioning/datasources/nwn.yml.template`, and remove the `.template` on the end of the file name. Edit the contents of this with InfluxDB passwords. Edit this file to contain the INFLUXDB_USER and INFLUXDB_USER_PASSWORD set in `influxdb.env`.

If all goes well, connecting to Grafana can be done by connecting to `https://<your server's IP address>:3000`, and entering the password set in `grafana.env`.


### Conclusion

Finally, execute `win_run_server.bat` to start the docker instance for the server. It will automatically build the module, copy the appropriate files and run the server.

If you run into any issues, please hop into [Discord](https://discord.gg/qKqRUDZ) and I will help.