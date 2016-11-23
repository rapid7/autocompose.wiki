The `autocompose clean-containers` command removes all running and stopped Docker containers on your machine.

### Usage
```
autocompose clean-containers
```

### Example

The following output shows the output of running `autocompose clean-containers` when there are running containers.

```
user@computer:~$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS                          PORTS               NAMES
eba84affb5ef        mysql               "docker-entrypoint.sh"   48 seconds ago       Up 46 seconds                   3306/tcp            zen_keller
9c82c2a0005b        mysql               "docker-entrypoint.sh"   About a minute ago   Exited (1) About a minute ago                       reverent_visvesvaraya
d52f5c42dd44        hello-world         "/hello"                 About a minute ago   Exited (0) About a minute ago                       ecstatic_visvesvaraya
user@computer:~$ autocompose clean-containers 
Killing and removing all Docker containers...
Done.
user@computer:~$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
user@computer:~$ 
```

Remember to be careful, as once the `autocompose clean-containers` command is executed, all containers are gone.
