# Starting from a clean slate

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
