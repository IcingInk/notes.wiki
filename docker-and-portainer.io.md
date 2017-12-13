# https://portainer.io/

Portainer is an open-source lightweight management UI which allows you to easily manage your Docker hosts or Swarm clusters

## portainer, a one-liner

`docker pull portainer/portainer`
`docker run --name iceman -d -p 9000:9000 -v "/var/run/docker.sock:/var/run/docker.sock" portainer/portainer`

## stop the container
`docker ps`

`284fc41e67f1        portainer/portainer             "/portainer"             4 hours ago         Up 4 hours          0.0.0.0:9000->9000/tcp                     iceman`

`docker stop iceman`



## attach from within xxx, xxx blocks traffic
ssh -fNL 9000:127.0.0.1:9000 nrm-new-test &


