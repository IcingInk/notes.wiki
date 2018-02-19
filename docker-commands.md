
# Show all images
docker images

# List networks
docker network ls

# inspect a specific network
docker network inspect <network>
**as in:** docker network inspect proxydocker_default

# startup with daemon
docker-compose up -d [service]

# startup verbose
docker-compose --verbose up [service]
