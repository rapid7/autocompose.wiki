The `autocompose up` command is like the `autocompose compose` command, except it launches the docker-compose file instead of printing it out to stdout.
In addition, any `before-scripts` and `after-scripts` are executed.

### Usage
```
autocompose up <scenario|service>... [docker-compose parameter]...
```

### Steps
1. Generate a docker-compose file
2. Sequentially launch every `before-scripts` script
3. Bring the services up with docker-compose
3. In parallel, launch every `after-scripts` script

#### 1. Generate a docker-compose file
This step is equivalent to the [autocompose compose](https://github.com/rapid7/docker-autocompose/wiki/Compose), except the generated docker-compose file is outputted to a temporary directory.

#### 2. Sequentially launch every `before-scripts` script
Every scenario can have a `before-scripts` list, where each element is an `autocompose script`.
For each scenario, each `before-scripts` script is executed. Each script is executed sequentially.
In addition, each script must return successful, or autocompose will not launch any services.

#### 3. Bring the services up with docker-compose
This step is equivalent to running `docker-compose -f output-file.yml up`, where `output-file.yml` is the output of `autocompose compose`.
Any arguments given to `autocompose up` which are not scenarios/services are considered parameters to docker-compose, and are simply passed through.

#### 3. In parallel, launch every `after-scripts` script
Every scenario can have a `after-scripts` list, where each element is an `autocompose script`.
For each scenario, each `after-scripts` script is executed. Each script is executed in parallel.
Scripts do not have to be successful, nor do they need to finish within a certain time window.
However, interrupting the main process also interrupts the scripts.

### Example
