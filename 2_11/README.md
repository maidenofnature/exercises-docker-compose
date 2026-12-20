# Developing the lab HTTP API with Compose
I used the [Python API](https://github.com/maidenofnature/exercises-docker-basics/tree/main/1_15) from exercise 1.15. Its image supplies Python 3.12 and runs the service as UID 10001. I added a read-only bind mount for app.py so I can edit the source on the host without rebuilding the image. Only the loopback interface publishes the development port.
## Reproduce the setup
Clone the project and enter the directory containing its Dockerfile.
```sh
git clone https://github.com/maidenofnature/exercises-docker-basics.git
cd exercises-docker-basics/1_15
```
Save the following as `compose.yaml` in that directory.
```yaml
services:
  api:
    build: .
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ./app.py:/app/app.py:ro
```
Start the container and wait for its health check.
```sh
docker compose up --build -d --wait
curl -fsS http://127.0.0.1:8080/health
```
Change the service name in `app.py` from `docker-course` to `edited-demo`. The process reads the code at startup, so restart it and wait until it is healthy before testing the response.
```sh
docker compose restart api
docker compose up -d --wait
curl -fsS http://127.0.0.1:8080/
docker compose down
```
The [automated check](https://github.com/maidenofnature/exercises-docker-compose/actions/runs/50605036841) verified both the initial health response and the new service name after a restart. The edited host file stayed in place and the image did not need rebuilding.
