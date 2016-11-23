The `autocompose clean-networks` command removes all Docker networks on your machine, except the standard Docker networks which cannot be removed.

### Usage
```
autocompose clean-networks
```

The three default Docker networks `bridge`, `host`, and `none` are not removed.
The `autocompose clean-networks` command does not remove any Docker networks which have any running containers in them.

### Example

Here, the network `acoolnetwork` is removed:

```
user@computer:~$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
e4d4fcc35632        acoolnetwork        bridge              local               
851d5d46886c        bridge              bridge              local               
e40c324e6ca7        host                host                local               
3a1b49c94a2f        none                null                local               
user@computer:~$ 
user@computer:~$ autocompose clean-networks 
Removing all non-default Docker networks...
Done.
user@computer:~$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
851d5d46886c        bridge              bridge              local               
e40c324e6ca7        host                host                local               
3a1b49c94a2f        none                null                local               
user@computer:~$ 
```

However, if the network `acoolnetwork` has any currently running containers, it cannot be removed.
```
user@computer:~$ docker network inspect acoolnetwork | jq .[0].Containers
{
  "3297b4b4e9ca3b2178db661d07aa851ba8ac34d1df8de30ac106473824db9625": {
    "Name": "pedantic_wescoff",
    "EndpointID": "c8656d7fb4742cd4e5e22bb80f62c93615e58c1b77864d6a7f82b635eb388e36",
    "MacAddress": "02:42:ac:12:00:02",
    "IPv4Address": "172.18.0.2/16",
    "IPv6Address": ""
  }
}
user@computer:~$ autocompose clean-networks 
Removing all non-default Docker networks...
Could not remove network "acoolnetwork"
Done.
user@computer:~$ 
```
