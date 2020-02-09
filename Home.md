```ssh
docker exec -it b103961449cb /bin/bash
docker stop $(docker ps -q) && docker rm $(docker ps -a -q) && docker rmi $(docker images -q)
docker-compose --file=docker-compose.prod.yml up -d --build --force-recreate
```