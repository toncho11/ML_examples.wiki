Show all images:
`docker images`

Show all containers:
`docker ps -a `

Show only running containers:
`docker ps`

Start a container from iamge:
`docker run -it -d ID`

Get IP address of the container:
`docker inspect <container id> | findstr "IPAddress"`

Access the container entering bash:
`docker exec -it ID bash`

Stop a container: 
`docker stop ID`

Delete a docker container:
`docker rm ID`

Start a container and remove it upon exiting:
`docker run --rm -it ID /bin/bash`

Docker error 137 means that the container was forcibly closed.

Delete an image:
`docker image rm ID`




