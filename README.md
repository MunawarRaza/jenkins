# Table of Contents
1. [What is Jenkins](#What-is-Jenkins)
2. [Syntax for declarative pipeline](#syntax-for-declarative-pipeline)

## What is Jenkins ##
Jenkins is a self-contained, open source automation server which can be used to automate all sorts of tasks related to building, testing, and delivering or deploying software

## Syntax for declarative pipeline

```
pipeline {
    agent any
    stages{
        stage("build stage")
            steps{
                echo "Welcome to Build stage"
                sh 'mkdir test'
            }
        stage("Test")
            steps{
                echo "Welcome to Testing stage"
            }
    }
}
```

## How do I setup my Entire CI/CD Pipelines ##
### Infrastructure ###
I have 1 server for jenkins, 1 server for private registory and multiple servers where different microservices of application are running

### Tools I used ###
- Docker
- Docker private registory 
- Nginx Webservers
- Ansible
- Java
- Jenkins

## Docker ##

### What is Docker ###
Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly.

### Why I used Docker ? ###
There are two reasons I used docker
1. I have to deploy my microservices in containers.
2. We have multiple services which are using different java versions. So I have to create images for all the different java version's application.

### Install docker ###

[Install the Docker](https://github.com/MunawarRaza/Docker/README.md)

## What is docker registory ##

Well, you can store your container images on your computer system, but what if you want to share them with your friends or use them on another machine? That's where the image registry comes in.

An image registry is a centralized location for storing and sharing your container images. It can be either public or private


### What is docker private registory ###
Docker provide a self hosted private registoy. We can deploy the private registory in our own infrastructure and can push/pull the images in this registory. It is mostly used if you don't want to push your images in any other hub e.g docker hub, aws ecr.


### Why I used docker private registory ###
There was a restriction to stor the images on public registory or any other private registory which is on cloud. So we needed a solution for our on prem environment. That is why we hosted docker private registory in our own server.

### Setup Docker Private Registory ###

#### Tools I used in this server ####
1. Docker
2. Nginx
3. Domain
4. SSL

#### Setup Registory ####

```
cd /opt/
sudo mkdir docker-private-registry
cd docker-private-registry
sudo mkdir auth  data

# go to auth directory and create encrypted username and password
cd auth
htpasswd -Bc registry.passwd myusername
    Enter the password

# back to the previous directory
cd ../

# create a docker-compose.yml file and past data init
vim docker-compose.yml
version: '3'
services:
  registry:
    image: registry:2
    ports:
    - "5000:5000"
    environment:
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/registry.password
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
    volumes:
      - ./auth:/auth
      - ./data:/data

save the above file

sudo docker compose up -d
```
#### Install and configure Nginx for Docker Private Registory ####

Install Nginx
``` 
sudo apt install nginx -y
```
Configure Nginx for Docker Private registory

```
# Copy the SSL certificates for your domain
cd /etc/ssl
mkdir mycerts
Copy .crt and .key file into /etc/ssl/mycerts/

cd /etc/nginx/conf.d

# Create docker-registry.conf file and past the following content

server {
        listen       80;
         server_name  docker.mydomain.com www.docker.mydomain.com;
        proxy_http_version 1.1;
        return 301 https://docker.mydomain.com$request_uri;

        }

server {
        listen       443 ssl ;
        #listen       [::]:443 http ssl ;
        server_name docker.mydomain.com www.docker.mydomain.com;
        ssl_certificate "/etc/ssl/mycerts/mydomain.com.crt";
        ssl_certificate_key "/etc/ssl/mycerts/mydomain.com.key";
        client_max_body_size 500M;
        proxy_read_timeout 600s;

        location / {
        proxy_pass                          http://your_IP:5000;
        proxy_set_header  Host              $http_host;
        proxy_set_header  X-Real-IP         $remote_addr;
        proxy_set_header  X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header  X-Forwarded-Proto $scheme;
        proxy_read_timeout                  900;
        }
}

save the above file
sudo systemctl restart nginx
```
Access your docker registory on browser https://docker.mydomain.com/v2/

## Setup Jenkins Server ##

Requirements

1. Docker
2. Ansible
3. OPENJDK
4. Jenkins
6. Nginx

### Install Docker ###

### What is Ansible ###

### Install Ansible ###

```
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

### Setup Passwordless authentication with remote servers ###
```
ssh-keygen
cd ~/.ssh/

sshpass -p 'remote_Server_password' ssh-copy-id -i /home/local_user/.ssh/id_rsa.pub -o StrictHostKeyChecking=accept-new remote_server_user@ip
```
### What is used Openjdk ###

Since jenkins itself is written in java, and to start the java application, openjdk is required. At the time of writing, openjdk-version: 17.0.12 is required for Jenkins 2.440.2 is supported. 

```
sudo apt install openjdk-17-jdk -y
java -version
```

### Install and configure Nginx ###
Install Nginx
``` 
sudo apt install nginx -y
```
Configure Nginx for Docker Private registory

```
# Copy the SSL certificates for your domain
cd /etc/ssl
mkdir mycerts
Copy .crt and .key file into /etc/ssl/mycerts/

cd /etc/nginx/conf.d

# Create jenkins.conf file and past the following content

server {
        listen       80;
         server_name  jenkins.mydomain.com www.jenkins.mydomain.com;
        proxy_http_version 1.1;
        return 301 https://jenkins.mydomain.com$request_uri;

        }

server {
        listen       443 ssl ;
        #listen       [::]:443 http ssl ;
        server_name jenkins.mydomain.com www.jenkins.mydomain.com;
        ssl_certificate "/etc/ssl/mycerts/mydomain.com.crt";
        ssl_certificate_key "/etc/ssl/mycerts/mydomain.com.key";
        client_max_body_size 500M;
        proxy_read_timeout 600s;

        location / {
        proxy_pass                          http://your_IP:8080;
        proxy_set_header  Host              $http_host;
        proxy_set_header  X-Real-IP         $remote_addr;
        proxy_set_header  X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header  X-Forwarded-Proto $scheme;
        proxy_read_timeout                  900;
        }
}

# save the above file
sudo systemctl restart nginx
```

## What is Jenkins ##
Jenkins is a self-contained, open source automation server which can be used to automate all sorts of tasks related to building, testing, and delivering or deploying software.

### Install Jenkins ###
```
cd /opt/
mkdir  jenkins

cd jenkins

# Download Jenkins war file
wget https://updates.jenkins.io/download/war/2.452.2/jenkins.war 

# Create start.sh file and past the following content
#!/bin/bash
export JENKINS_HOME=/var/lib/jenkins/
java -jar jenkins.war >> nohup.out

save the file and give make it executeable
chmod +x start.sh

# start the jenkins 
nohup start.sh &
```
Access the jenkins in browser with https://jenkins.mydomain.com

Once the jenkins page is visible follow the instructions and install all the packages.

When jenkins is ready, install some plugins which will be required for this pipeline
Go to manage-jenkins >> plugins

- Office 365 Connector



