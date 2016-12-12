Autocompose has the following commands:

* [`autocompose init`](https://github.com/rapid7/docker-autocompose/wiki/Init) - Sets up autocompose. Should be sourced.
* [`autocompose login`](https://github.com/rapid7/docker-autocompose/wiki/Login) - Log in to AWS ECR's Docker registry.
* [`autocompose path`](https://github.com/rapid7/docker-autocompose/wiki/Path) - Prints out the autocompose config directories.
* [`autocompose compose`](https://github.com/rapid7/docker-autocompose/wiki/Compose) - Prints out a docker-compose file for a given scenario.
* [`autocompose up`](https://github.com/rapid7/docker-autocompose/wiki/Up) - Same as [`autocompose compose`](https://github.com/rapid7/docker-autocompose/wiki/Compose), but launches the docker-compose file as well.
* [`autocompose build`](https://github.com/rapid7/docker-autocompose/wiki/Build) - Builds and tags a docker image, assuming the current directory is the name of an `autocompose service`.
* [`autocompose push`](https://github.com/rapid7/docker-autocompose/wiki/Push) - Uploads the docker image of an `autocompose-service` to ECR.
* [`autocompose clean-containers`](https://github.com/rapid7/docker-autocompose/wiki/Clean-Containers) - Removes all containers from your local machine.
* [`autocompose clean-images`](https://github.com/rapid7/docker-autocompose/wiki/Clean-Images) - Removes all images from your local machine.
* [`autocompose clean-networks`](https://github.com/rapid7/docker-autocompose/wiki/Clean-Networks) - Removes all non-standard Docker networks from your local machine.
