# Starting from a clean slate

Force-disconnect container from the Docker network:

```bash
docker network disconnect -f docker_default $(docker ps -a -q)
```

Stop the containers:

```bash
docker-compose down
```

Delete all containers:

```bash
docker rm -f $(docker ps -a -q)
```

Delete all volumes:

```bash
docker volume rm $(docker volume ls -q)
```

Restart the containers:

```bash
docker-compose up -d
```

All at once:

```bash
docker-compose down && docker rm -f $(docker ps -a -q) && docker volume rm $(docker volume ls -q)
```

# Exposing ports

⚠️ `docker-compose run` does NOT expose ports by design. Use `docker-compose up app` to run Puma.

`docker-compose.yml`:

```
ports:
 - "EXTERNAL_PORT:INTERNAL_PORT"
```

`INTERNAL_PORT` - same as Dockerfile exposes.

`Dockerfile`:

```
EXPOSE 3000
```