https://docs.docker.com/engine/userguide/networking/#default-networks

# List networks
$ docker network ls

NETWORK ID          NAME                DRIVER
7fca4eb8c647        bridge              bridge
9f904ee27bf5        none                null
cf03ee007fb4        host                host

These three networks are built into Docker. 

The  `bridge network` represents the docker0 network present in all Docker installations. 

on the hos machine
1. ip addr show command (or short form, ip a) on the host. 
2. The ifconfig

# inspect networks

$ docker network inspect bridge

# If you want containers to be able to resolve IP

Containers connected to the default bridge network can communicate with each other by IP address. Docker does not support automatic service discovery on the default bridge network. If you want containers to be able to resolve IP addresses by container name, you should use user-defined networks instead.

# about 'link'
You can link two containers together using the legacy docker run --link option, _but this is not recommended in most cases._



