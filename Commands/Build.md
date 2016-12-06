The `autocompose build` command attempts to build a Docker image from your current directory.

Many times there are many services which share similar Dockerfiles.
Additionally, there might be some work that needs to be done before a Docker image can be built for a service.
The `autocompose build` can make building Docker images easy. Similar work can be stored in your autocompose config as an `image` directory.

### Steps
The `autocompose build` command has a few steps:

1. Look up the service configuration file `autocompose.yml`
2. Read the `autocompose-image` and `autocompose-build-version` keys from `autocompose.yml`
3. Recursively copies all files from the `autocompose-image` directory to your current working directory.
4. Looks for and execute `./Dockerfile.sh`.
5. Calls `docker build .`
6. Tags the resulting image using ECR repository and `autocompose-build-version`.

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

Here is an example execution of the `autocompose build` command:

```
user@computer:~/apps/example$ autocompose build
Looking for the location of the service "example" in the AUTOCOMPOSE_PATH...
The service "example" wants to use the image "basic-app" and the tag "latest".
Looking for the location of "basic-app" in the AUTOCOMPOSE_PATH...
Using the path "/home/user/apps/example-autocompose-config/images/basic-app"
Copying files from "/home/user/apps/example-autocompose-config/images/basic-app" to your current directory...
 - Did not copy "README.md" because a file of the same name already exists
 - "Dockerfile"
 - "some-other-file.txt"
 - "Dockerfile.sh"
Dockerfile.sh exists. Executing...
Hi! I'm Dockerfile.sh. I'm going to print 'some-other-file.txt' and see what it says:
"I am just a lonely text file. Waiting to be read."
Wow. How depressing.
Dockerfile.sh executed successfully.
Calling "docker build ." (and tagging image with "example:latest")
Step 1 : FROM ubuntu
 ---> f753707788c5
Step 2 : CMD bash -c echo hello!
 ---> Running in 25b7efeeb7ab
 ---> b96b3d7853f8
Successfully built b96b3d7853f8
Image built successfully.
Cleaning up copied files...
 - "Dockerfile"
 - "some-other-file.txt"
 - "Dockerfile.sh"
Tagging image with ECR repository...
Image tagged.
user@computer:~/apps/example$ 
```

In this example:

1. The file `/home/user/apps/example-autocompose-config/services/autocompose.yml` is read
2. In `autocompose.yml`: `autocompose-image: basic-app` and `autocompose-build-version: latest`
3. All files in the directory `/home/user/apps/example-autocompose-config/images/` are copied to `/home/user/apps/example`. Except for `README.md`, because it already existed.
4. `Dockerfile.sh` is executed. It reads `some-other-file.txt`.
5. The Docker image is built
6. The copied files are removed
7. The image is tagged to the repository

Afterwards, a `docker images` command will show that the image exists and has been tagged appropriately:

```
user@computer:~/apps/example$ docker images
REPOSITORY                                                 TAG                 IMAGE ID            CREATED             SIZE
<aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/example   latest              b96b3d7853f8        9 minutes ago       127.2 MB
example                                                    latest              b96b3d7853f8        9 minutes ago       127.2 MB
<none>                                                     <none>              6b9166126bee        10 minutes ago      127.2 MB
<none>                                                     <none>              a43a28af4706        12 minutes ago      127.2 MB
ubuntu                                                     latest              f753707788c5        3 weeks ago         127.2 MB
user@computer:~/apps/example$
```
