You can use the provided pre-built Docker images provided by [**Docker Hub**](https://cloud.docker.com/u/zekro/repository/docker/zekro/shinpuru).

<a href="https://cloud.docker.com/u/zekro/repository/docker/zekro/shinpuru"><img alt="Docker Cloud Automated build" src="https://img.shields.io/docker/cloud/automated/zekro/shinpuru.svg?color=cyan&logo=docker&logoColor=cyan&style=for-the-badge"></a>

# Setup

Download the image you want using the following command:
```
# docker pull zekro/shinpuru:latest
```

When starting the image, you need to mount the configuration directory (`/etc/config`) and the database directory if using sqlite as database driver (`/etc/db`) of the container to your host system:
```
# docker run \
    -v "$PWD/data/config:/etc/config" \
    -v "$PWD/data/db:/etc/db" \
    zekro/shinpuru:latest
```

Or using docker-compose:
```yml
version: '3'

services:
  # ...
  
  shinpuru:
    volumes:
      - './data/config:/etc/config'
      - './data/db:/etc/db'
    restart: always
```