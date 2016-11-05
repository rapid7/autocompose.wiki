# Commands

Autocompose has the following commands:

* `autocompose init` - Sets up autocompose. Should be sourced.
* `autocompose login` - Log in to AWS ECR's Docker registry.
* `autocompose build` - Builds a Docker image from your current directory.
* `autocompose push` - Pushes a Docker image to AWS ECR's Docker registry.
* `autocompose compose` - Prints out a docker-compose file for a given scenario.
* `autocompose up` - Same as `autocompose compose`, but launches the docker-compose file as well.
* `autocompose clean-containers` - Removes all containers from your local machine.
* `autocompose clean-images` - Removes all images from your local machine.
* `autocompose clean-networks` - Removes all non-standard Docker networks from your local machine.
