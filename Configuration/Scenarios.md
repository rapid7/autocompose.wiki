Simply put, a `scenario` is just a use-case. Every scenario is stored as a sub-directory under the `scenarios` folder.

Eacho scenraio has:
* `scenario.yml` - autocompose configuration for the scenario
* `docker-compose.yml` - an optional docker-compose file for the scenario.

Each `scenario.yml` file has three keys:

* `services` - A list of service names
* `before-scripts` - A list of scripts to execute before starting the services
* `after-scripts` - A list of scripts to execute after starting the services

### Example

An example `scenario.yml` might be:
```
services:
 - app-1
 - app-2
before-scripts:
 - zoo
after-scripts:
 - boo
```

If the command `autocompose up foo` is executed:

1. autocompose searches for `script.sh` in your `AUTOCOMPOSE_PATH` with a sub-path of `./scripts/zoo`. If it exists, it is executed.
2. autocompose builds a docker-compose file which contains `app-1` and `app-2`.
3. autocompose searches for `script.sh` in your `AUTOCOMPOSE_PATH` with a sub-path of `./scripts/boo`. If it exists, it is executed.

