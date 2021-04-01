Pre-built Docker images can be found on [Dockerhub](https://hub.docker.com/r/zekro/shinpuru).
- **`zekro/shinpuru:latest`**  
  *Mainline image containing the latest stable release.*
- **`zekro/shinpuru:canary`**  
  *Latest beta build from the dev branch.*
- **`zekro/shinpuru:<version>`**  
  *Containing the build of the specified release tag, i.e. '1.9.1'.*

It is recommended to use [docker-compose](https://docs.docker.com/compose/) to set up the runtime environment of shinpuru including `mysql`, `minio`, `redis` and - of course - `shinpuru`. `traefik` is used as reverse proxy to access the shinpuru web interface through. If you have a reverse proxy set up already, you can of course use this instead of traefik. Additionally, it contains `prometheus` and `grafana` for monitoring, which is also optional.

Here you can find the latest recommended `docker-compose.yml`:  
**https://github.com/zekroTJA/shinpuru/blob/master/docker-compose.yml**