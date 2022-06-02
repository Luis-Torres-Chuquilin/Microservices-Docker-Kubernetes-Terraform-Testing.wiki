<!-- @format -->

# Docker build Image

docker build -t video-streaming --file Dockerfile .

docker build -t <your-name-for-the-image> --file <path-to-your-Dockerfile> <path-to-project>

# Docker run

docker run -d -p <host-port>:<container-port> <image-name>

# Removing Docker image

docker system prune

# Docker Logs

docker logs <container-id>

# Removing unused images

docker system prune -a

# Removing images

docker container rm <containerId>

# Docker Commands

docker image list
docker container list

docker kill <your-container-id>
docker rm <your-container-id>
docker rmi <your-image-id> --force
