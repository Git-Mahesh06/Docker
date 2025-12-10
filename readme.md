### 📘 Assignment 1 — Basic Docker Installation & Running Ubuntu Container

## 🔹 Objective

- Install Docker, pull an Ubuntu image, run a container, and install Apache inside the container.

- Commands Used

```sudo apt update
   sudo apt install docker.io
   docker --version
   sudo docker pull ubuntu
   sudo docker images
 sudo docker ps
 sudo docker ps -a
 sudo docker run -it -p 80:80 ubuntu
 sudo docker ps
 sudo docker run -itd -p 80:80 ubuntu
 sudo docker ps
 sudo docker ps -a
 sudo docker exec -it <container_id> bash
 apt-get update
 apt install apache2 -y
 service apache2 status
 service apache2 start
 service apache2 status
```

## What I Learned

- Installing Docker on Linux
- pulling images from DockerHub
- Running containers interactively & in detached mode
- Port mapping (-p 80:80)
- Installing software (Apache) inside a container

### Assignment 2 — Creating Custom Images Using docker commit

## 🔹 Objective

- Take an existing container, modify it (Apache installed), and create a custom image.

- Commands Used

```sudo docker ps
sudo docker commit <container_id> new-img
sudo docker images
sudo docker run -itd -p 81:80 new-img
sudo docker exec -it <container_id> bash
service apache2 status
service apache2 start
service apache2 status
```

## What I Learned

- Creating a new image from a running container
- Running a custom image on a new port
- Understanding docker commit and its use cases

### Assignment 3 — Pushing Images to DockerHub

## 🔹 Objective

- Learnt how to tag and push an image to DockerHub.

- Commands Used

```
sudo docker login
sudo docker images
sudo docker push new-img
sudo docker tag new-img mahesh0609/myapp
sudo docker images
sudo docker push mahesh0609/myapp

sudo docker pull mahesh0609/myapp
sudo docker run -itd -p 80:80 mahesh0609/myapp
sudo docker ps
sudo docker exec -it <container_id> bash
apt-get update
apt install apache2 -y
service apache2 status
service apache2 start
service apache2 status
```

## What I Learned

- Logging in to DockerHub
- Tagging images properly before pushing
- Pulling images from remote registry
- Running remote images locally

### Assignment 4 — Building Images Using a Dockerfile

## Objective

- Create a Dockerfile that installs Apache automatically.

- Commands Used

```
sudo nano Dockerfile

```

- Dockerfile

```FROM ubuntu
RUN apt-get update
RUN apt install apache2 -y
ENTRYPOINT apachectl -D FOREGROUND
```

- Build & Run

```sudo docker build . -t doc
sudo docker images
sudo docker run -itd -p 99:80 doc
```

## What I Learned

- Writing a basic Dockerfile
- Understanding ENTRYPOINT to keep Apache running
- Building automated reproducible images

### Assignment 5 — Adding Custom Website Content Using Dockerfile

## Objective

- Create a Dockerfile that deploys a custom index.html.

- Commands Used

```cat Dockerfile
sudo nano index.html
sudo nano Dockerfile
```

- Dockerfile

```FROM ubuntu
RUN apt-get update
RUN apt install apache2 -y
ADD index.html /var/www/html/
ENTRYPOINT apachectl -D FOREGROUND
```

- Build & Run

```sudo docker build . -t work-5
sudo docker run -itd -p 101:80 work-5
sudo docker run -itd -p 120:80 work-5
```

## What I Learned

- Copying static files into images using ADD
- Hosting a custom webpage using Apache inside a container
- Running multiple containers on different ports
