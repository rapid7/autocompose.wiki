Simply put, a `scenario` is just a use-case. Every scenario is stored as a sub-directory under the `scenarios` folder.

Eacho scenraio has:
* `scenario.yml` - autocompose configuration for the scenario
* `docker-compose.yml` - an optional docker-compose file for the scenario.

Each `scenario.yml` file has three keys:

* `services` - A list of service names

### Example

An example `scenario.yml` might be:
```
services:
 - app-1
 - app-2
```
