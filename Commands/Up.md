The `autocompose up` command is like the `autocompose compose` command, except it launches the docker-compose file instead of printing it out to stdout.

### Usage
```
autocompose up <scenario|service>... [docker-compose parameter]...
```

### Steps
1. Generate a docker-compose file
3. Bring the services up with docker-compose

#### 1. Generate a docker-compose file
This step is equivalent to the [autocompose compose](https://github.com/rapid7/docker-autocompose/wiki/Compose), except the generated docker-compose file is outputted to a temporary directory.

#### 3. Bring the services up with docker-compose
This step is equivalent to running `docker-compose -f output-file.yml up`, where `output-file.yml` is the output of `autocompose compose`.
Any arguments given to `autocompose up` which are not scenarios/services are considered parameters to docker-compose, and are simply passed through.

### Example
