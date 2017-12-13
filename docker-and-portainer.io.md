# https://portainer.io/

Portainer is an open-source lightweight management UI which allows you to easily manage your Docker hosts or Swarm clusters

## portainer, a one-liner

docker pull portainer/portainer
docker run --name iceman -d -p 9000:9000 -v "/var/run/docker.sock:/var/run/docker.sock" portainer/portainer

## attach from within xxx, xxx blocks traffic
ssh -fNL 9000:127.0.0.1:9000 nrm-new-test &


