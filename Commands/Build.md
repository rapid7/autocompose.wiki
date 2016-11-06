The `autocompose build` command attempts to build a Docker image from your current directory.

Many times there are many services which share similar Dockerfiles.
Additionally, there might be some work that needs to be done before a Docker image can be built for a service.
The `autocompose build` can make building Docker images easy. Similar work can be stored in your autocompose config as an `image` directory.

### Steps
The `autocompose build` command has a few steps:

1. Look up the service configuration.
2. Read the `autocompose-image` and `autocompose-build-version` keys from `autocompose.yml`
3. Recursively copies all files from the image directory to your current working directory.
4. Looks for and execute `./Dockerfile.sh`.
5. Calls `docker build .`
6. Tags the resulting image.

#### 1. Look for the service configuration.

Autocompose assumes the name of the service you want to build is also the name of your current directory.
For example, if you execute `autocompose build` in the directory `/home/user/work/cool-app`, autocompose assumes the service name is `cool-app`.

#### 2. Read the `autocompose-image` and `autocompose-build-version` keys from `autocompose.yml`

Every service in autocompose should have a configuration file named `autocompose.yml`.
It should be located in your `AUTOCOMPOSE_PATH` with a sub-path of `./services/<service-name>/autocompose.yml`, where `<service-name>` is the name of your current directory.

From this config file, two properties are read:
* `autocompose-image` - The name of the autocompose image to apply.
* `autocompose-build-version` - The tag to give the built Docker image.

#### 3. Recursively copies all files from the image directory to your current working directory.

Autocompose then finds the `autocompose-image` directory. This is located in your `AUTOCOMPOSE_PATH` with a sub-path of `./images/<image-name>/`.
All files and directories from the image directory are then recursively copied to your current directory.
Files are not copied if a file of the same name exists.

Ideally, this is how the `Dockerfile` gets in your current directory.

#### 4. Looks for and execute `./Dockerfile.sh`.

Autocompose looks for a special file `./Dockerfile.sh`. Ideally, this file should have been in the image directory and was copied to your current directory.
If the file exists, it is executed. This allows you to do any necessary work before the Docker image is built.

`./Dockerfile.sh` does not need to exist for `autocompose build` to work.

#### 5. Calls `docker build .`

The command `docker build .`, to build a Docker image from your current directory.

#### 6. Tags the resulting image. with ``

Finally, the resulting image is tagged with two tags:
* `<service-name>:<version>`
* `<ecr-registry>/<service-name>:<version>`

where `service-name` is the name of your current directory, `version` is the value of `autocompose-build-version` key, and `ecr-registry` is the ECR registry for your AWS account.

### Example

