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