---

# Generalities of the network in docker

## Docker network defaults:

* Each container connected to a private virtual network *bridge*. 
* Each virtual network routhes through NAT firewall on host IP
* All containers on a virtual network **can** talk to each other other wihout the option:  *--port* (*-p*)
* Best practice is to create a **new virtual network for each app**, some containers which need to talk to each other of course we have to put them in the same virtual network.

**BUT ALL OF US WE CAN CHANGE AS WE WANT :-)** 

We can create for example new virtual networks as we want and even have a container to belong to more than one virtual network. 

When creating a container we can for example skip virtual network as with the parameter ```--net=host```

We can use even new Docker network drivers to gain some new abilities.


## DNS

How to make containers talk since we cannot rely in Ip addreses, all the time creating/destroying new containers. So we will have to relay in **names**  for the containers.

* Docker is using by default the container name as the equivalent **HOST NAME** but also we can use aliases.

So in order to dont containers to talk, they need to be in the same virtual networks and we can use the docker container name to access it

### DNS Round Robin

So in docker actually we can have same *aliases* pointing to different containers. (as for example google.com has diffent IPs with the same alias).

So from docker engine 1.11 we can create different alias so multiple containers can respond to the same DNS name. Check the *--net-alias* option for *docker container run* so we can create a new DNS alias name to the created container.


## Docker network commands:

### docker network ls

This command is basically showing all the networks.

```
docker network ls 
NETWORK ID          NAME                DRIVER              SCOPE
0641283296b4        bridge              bridge              local
2e2117789dea        host                host                local
2262cc3fe68c        none                null                local
root@DebianVM:~# 

```
These are typpical networks created by default.

### docker network inspect

This command is giving the details of one of the networks.

```json 
docker network inspect bridge
[
    {
        "Name": "bridge",
        "Id": "0641283296b4a50a0de6cae1f351bd8f12e663d424b57124d7e7cdece19223f2",
        "Created": "2018-12-12T01:10:08.856087636+01:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.17.0.0/16",
                    "Gateway": "172.17.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {
            "71ca2cb5abc8f1addcad9282233a296f1b5fd9d714f13499e945294466737fde": {
                "Name": "proxy",
                "EndpointID": "ffac72fb88546a4dcd3792fead7af7dd1e24dbd0848cd3a2977eea55cc1f8899",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            }
        },
        "Options": {
            "com.docker.network.bridge.default_bridge": "true",
            "com.docker.network.bridge.enable_icc": "true",
            "com.docker.network.bridge.enable_ip_masquerade": "true",
            "com.docker.network.bridge.host_binding_ipv4": "0.0.0.0",
            "com.docker.network.bridge.name": "docker0",
            "com.docker.network.driver.mtu": "1500"
        },
        "Labels": {}
    }
]
```
We can see for example which containers has this *bridge* network attached. 
Also we can see the IPAM (automatically IP assigned) and the subnets used.

### docker network create

This command will create a viertual network than can be used for cotainers. We can use with the parameter:

#### --driver paramater 
So we can specify the built-in or third-party drivers for creating the virtual networks.

* If we **dont** use *--driver* parameter it will use by default the **bridge** driver.

* There are many other options execute *docker network create --help* for seeing all the options 


### docker network connect

This command will connect the specified virtual network to a container.

### docker network disonnect

This command will deatach the specified virtual network to a container.



