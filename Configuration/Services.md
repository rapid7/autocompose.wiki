Every docker-compose `service` needs to be defined in its own configuration directory in the `compose-services` directory.

For example, if a service is called `cool-app`, it needs its own directory `./services/cool-app` in an autocompose config directory.
 
Every service has two configuration files:
 * `autocompose.yml` - Autocompose configuration
 * `docker-compose.yml`- A docker-compose file for the service. (Optional)

### autocompose.yml
