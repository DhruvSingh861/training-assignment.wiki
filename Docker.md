# Docker
* Docker is a software framework for building, running, and managing containers on servers and the cloud.  
* Docker is a powerful tool used for developing, packaging, and deploying applications efficiently.  
* It reduces your delay between writing code and running it in production. You can create self-contained environments known as containers. That can run consistently on different platforms.  
* You need to install the Docker engine on your computer or device. The Docker engine allows you to create and manage docker containers, docker images, docker hub, docker desktop, etc.  

## Docker Installation on Ubuntu
* `sudo apt-get update`
* `sudo apt install docker.io`
* `sudo systemctl enable docker`start docker.
* `sudo docker run hello-world` to test if installation is done correctly, "Hello from Docker" should be printed.
* `docker --help` get commands used

## Common Commands:
  `run`         Create and run a new container from an image  
  `exec`        Execute a command in a running container  
  `ps`          List containers  
  `build`       Build an image from a Dockerfile  
  `pull`        Download an image from a registry  
  `push`        Upload an image to a registry  
  `images`      List images  
  `login`       Log in to a registry  
  `logout`      Log out from a registry  
  `search`      Search Docker Hub for images  
  `version`     Show the Docker version information  
  `info`        Display system-wide information  

## Running Postgres on Docker container
* `sudo docker login` Login with your Docker ID to push and pull images from Docker Hub.
* `docker pull postgres:alpine` download image for postgres (alpine version).
* `sudo docker images` list all images present.
* `sudo docker run --name postgres-0 -e POSTGRES_PASSWORD=password -d -p 5432:5432 postgres:alpine` running postgres container on default 
port (with password 'password').
* `docker run --name postgres11 -e POSTGRES_PASSWORD=password -d -p 5432:5432 postgres`
* `sudo docker ps` list containers (you can see postgres-0 running).  
  
  
* `sudo docker exec -it postgres-0 bash` this command will let you get inside the actual container. exec means interact inside postgres-0 using bash command.
* `pwd` get inside root folder
* `ls` get file structure
* `psql -U  postgres` -U for user name ('postgress' has root access).
* `\du` to see user
* `create database test;` create database
* `\l` show all databases
* `\c test` connect to 'test' database
* `\d` get relations
* `sudo docker stop CONTAINER_ID` stop the container by viewing container id from `docker ps`.
* `sudo docker rm CONTAINER_ID` remove that container (do it before creating a container with same name.)
* `sudo docker start 3e27` start an exited (stopped) container.  
 

## Connect the container running postgres image to Local Machine
* `psql -h localhost -p 5432 -U` postgrers get you inside of that instance running postgres.
* `\q` to quit out of this.

## Running Redis on Docker container
* `sudo docker pull redis` pull redis image form docker hub. no version specified means default latest version
* `sudo docker run --name redis01 -d redis` -d means run it in demon mode (in background)
* `sudo docker exec -it 3e27 sh` execute redis container. sh means shell, -it means run it in interactive mode, 3e27 is container ids 1st 4 letters.
* **`sudo docker run --name redis02 -v redis.conf:/usr/local/etc/redis/redis.conf -d redis`** in order to use a specific config file, we have to map a value. the file in left hand side is our config file and the file in the right hand side is redis config file inside the container.










  
  
  
Connection options:
  -h, --host=HOSTNAME      database server host or socket directory (default: "local socket")
  -p, --port=PORT          database server port (default: "5432")
  -U, --username=USERNAME  database user name (default: "root")
  -w, --no-password        never prompt for password
  -W, --password           force password prompt (should happen automatically)






