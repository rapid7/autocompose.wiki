Simply put, a `scenario` is just a use-case. Every scenario is stored as a sub-directory under the `scenario` folder.

For example, the scenario `foo` would be stored in:
`./scenarios/foo/scenario.yml`

Each `scenario.yml` file has three keys:

* `services` - A list of service names
* `before-scripts` - A list of scripts to execute before starting the services
* `after-scripts` - A list of scripts to execute after starting the services

### Example

An example scenario.yml might be:
```
services:
 - app-1
 - app-2
before-scripts:
 - foo.sh
after-scripts:
 - boo.sh
```

If the command `autocompose up foo` is executed:

1. autocompose searches for `foo.sh` in `./scripts`. If it exists, it is executed.
2. autocompose builds a docker-compose file which contains `app-1` and `app-2`.
3. autocompose searches for `boo.sh` in `./scripts`. If it exists, it is executed.

