docker ps
docker ps -a #stoped state 
docker run -it centos /bin/bash # i-interactive t-terminal

docker run -d -t imagename shell #d-detachement
docker exec -it container_id /bin/bash #enetring into container

ctrl+p+q --> to come out of container
docker start id 
docker stop id --> docker rm container_id #remove

docker images

#name and hostname
docker run -d -t --name ngnixserver --hostname ngnixprod ngnix 
#port forwarding
docker run -d t --name ngnixserver -p 8083:80 ngnix

/usr/share/ngnix/html

docker commit
docker login
docker push

