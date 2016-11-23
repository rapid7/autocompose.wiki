Every docker-compose `service` needs to be defined in its own configuration directory in the `compose-services` directory.

For example, if a service is called `cool-app`, it needs its own directory `./services/cool-app` in an autocompose config directory.
 
Every service has two configuration files:
 * `service.yml` - Autocompose configuration file
 * `docker-compose.yml`- A docker-compose file for the service. (Optional)

### service.yml

The service.yml file is required for every autocompose service. It helps autocompose know how to add the service to docker-compose files.
There are three config fields:
 * autocompose-image - deprecated.
 * autocompose-templates - `autocompose templates` to add to the service.
 * template-variables - key value pairs for replaces keys and values in generated docker-compose files.

An example service.yml file might look like:

```
autocompose-templates:
 - template-1
 - template-2
template-variables:
  change-me: to-this
```

Here, two `autocompose templates` are applied to the service.

See [autocompose templates](https://github.com/rapid7/docker-autocompose/wiki/Templates) for how this works. 

Additionally, any key named ${change-me} or any value containing ${change-me} will be changed to `to-this`.

See [autocompose variables](https://github.com/rapid7/docker-autocompose/wiki/Variables) for how this works.

### docker-compose.yml

The docker-compose.yml is just a docker-compose config file. It allows services to define custom launch configuration.

It is recommended that this file contains at least a docker-compose service definition which matches the name of the autocompose service.
For example, the docker-compose.yml for `cool-app` should have:

```
services:
  cool-app:
```