# Docker compose

# Universal commands

# Old commands

<image_name> a <container_name> are only for identification meaning that it is very much up to you to name them, it simply does't matter.

- build: docker build -t <image_name> .
- build with a decrypt key: docker build --build-arg DECRYPT_KEY=<DECRYPT_KEY> -t <image_name> . 
- run: docker run -d -p 8080:80 -p 3000:3000 --name <container_name> <image_name>
- ssh: docker exec -it <container_name> /bin/bash
- stop: docker stop <container_name>
- delete container: docker rm <container_name>
- delete image: docker rmi <image_name>
- automatically clear docker of anything not currently in use: docker system prune
- clear everthing: docker system prune --all --volumes --force