Autocompose requires the user to supply one or more configuration directories.
This is done via the environment variable `AUTOCOMPOSE_PATH`.

Just like `PATH`, directories are separated by colons.
Some examples are:
 - `export AUTOCOMPOSE_PATH=/my/autocompose/config/directory`
 - `export AUTOCOMPOSE_PATH=/path/one:/path/two`

It's recommended that you set the environment variable `AUTOCOMPOSE_PATH` in your `~/.bashrc`.

See the [Path](https://github.com/rapid7/docker-autocompose/wiki/Path) command for how to check if your `AUTOCOMPOSE_PATH` is set correctly.

In each autocompose path directory, the following sub folders must exist:
 - [`services`](https://github.com/rapid7/docker-autocompose/wiki/Services) - Every service exists here
 - [`scenarios`](https://github.com/rapid7/docker-autocompose/wiki/Scenarios) - These are use-cases for launching services
 - [`templates`](https://github.com/rapid7/docker-autocompose/wiki/Templates) - Configuration to be applied to services when building docker-compose files
 - [`environments`](https://github.com/rapid7/docker-autocompose/wiki/Environments) - Docker environment files
 - [`scripts`](https://github.com/rapid7/docker-autocompose/wiki/Scripts) - Bash scripts for executing before and after launching services

In addition, [`autocompose variables`](https://github.com/rapid7/docker-autocompose/wiki/Variables) allow for coolness.