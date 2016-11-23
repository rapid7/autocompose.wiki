The `autocompose clean-images` command removes all Docker images on your machine.
It does not remove the images for any currently running containers.

### Usage
```
autocompose clean-images
```

### Example

If your machine had these containers:

```
user@computer:~$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                     PORTS               NAMES
fd864dca8c40        hello-world         "/hello"                 8 seconds ago       Exited (0) 6 seconds ago                       furious_einstein
bc51fdafe2a0        hello-world         "/hello"                 3 minutes ago       Exited (0) 3 minutes ago                       thirsty_carson
16e5059a3f0d        690ed74de00f        "/hello"                 5 minutes ago       Exited (0) 5 minutes ago                       drunk_carson
8571b9f07769        mysql               "docker-entrypoint.sh"   5 minutes ago       Up 5 minutes               3306/tcp            backstabbing_jennings
user@computer:~$ 
```

And these images:

```
user@computer:~$ docker images -a
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
mysql               latest              d3d2ac54c707        4 days ago          383.4 MB
hello-world         latest              c54a2cc56cbb        4 months ago        1.848 kB
user@computer:~$ 
```

The output of `autocompose clean-images` would be:

```
user@computer:~$ autocompose clean-images 
Removing all Docker images...
Can not remove image "sha256:d3d2ac54c707a80be94ae93c15734c0700f36ea6f5f3e354ab8c791d108f6e81"
Done.
user@computer:~$ 
```

Afterwards:

```
user@computer:~$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS               NAMES
fd864dca8c40        c54a2cc56cbb        "/hello"                 34 seconds ago      Exited (0) 32 seconds ago                       furious_einstein
bc51fdafe2a0        c54a2cc56cbb        "/hello"                 3 minutes ago       Exited (0) 3 minutes ago                        thirsty_carson
16e5059a3f0d        690ed74de00f        "/hello"                 5 minutes ago       Exited (0) 5 minutes ago                        drunk_carson
8571b9f07769        mysql               "docker-entrypoint.sh"   6 minutes ago       Up 5 minutes                3306/tcp            backstabbing_jennings
user@computer:~$ docker images -a
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
mysql               latest              d3d2ac54c707        4 days ago          383.4 MB
user@computer:~$
```

Notice that the image for mysql still exists. This is because there is a mysql container which is running.
To remove all images, make sure no containers are running. The `autocompose clean-containers` command will remove all containers.
