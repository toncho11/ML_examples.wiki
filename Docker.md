Show all images:
`docker images`

Show all containers:
`docker ps -a `

Show only running containers:
`docker ps`

Create a new container from the specified image
`docker create ImageID`

Create a container and start it:
`docker run -it -d ID`

Start an existing container:
`docker start ID`

Get IP address of the container:
`docker inspect <container id> | findstr "IPAddress"`

Access the container entering bash:
`docker exec -it ID bash`

Stop a container: 
`docker stop ID`

Stop all containers on Windows:
`FOR /f "tokens=*" %i IN ('docker ps -q') DO docker stop %i`

Stop all containers on Linux:
`docker kill $(docker ps -q)`

Delete a docker container:
`docker rm ID`

Start a container and remove it upon exiting:
`docker run --rm -it ID /bin/bash`

Docker error 137 means that the container was forcibly closed.

Delete an image:
`docker image rm ID`

Docker Compose is a container orchestration technology that’s intended to run a number of containers on a single host machine. Kubernetes on the other hand is intended to run containers as service over one or many machines, virtual or real. One of the attractive features of Docker Compose is that it allows developers to expose a container as a service and organize those service(s) under a “network”. This allows a number of containers to run on the host yet be organized and isolated according to the network under which the given container is run.




