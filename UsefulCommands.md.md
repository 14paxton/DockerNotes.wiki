# Useful docker commands

- stop all containers:
```bash 
docker kill $(docker ps -q)
```

- remove all containers
```bash
docker rm $(docker ps -a -q)
```

- remove all docker images
```bash
docker rmi $(docker images -q)
```