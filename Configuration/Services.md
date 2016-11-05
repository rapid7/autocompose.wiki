Every docker-compose `service` needs to be defined in its own configuration file in the `compose-services` directory.
Config files are yaml files, so, if I wanted to create a config for `my-service`, I would make `compose-services/my-service.yml`
These config files are actually special docker compose config files. They have a few special keys:
* version: docker image tag to use by default
* templates: a list of autocompose templates. see [Compose Templates](https://github.com/rapid7/docker-autocompose/wiki/ComposeTemplates)

But you can put any other docker-compose configuration. For example:

```
> cat my-service.yml

environment:
 - prop=true
```

