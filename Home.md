Welcome to the bahmni_docker_base wiki!

This document attempts to standardize how we prepare our servers to be ready for deployment at health facilities.

Before we follow the steps on how to prepare the server, we first have to install Ubuntu Server 18.04 LTS from [Ubuntu Site](https://ubuntu.com/#download)

# Installing Docker

* To install Docker, please follow the instructions detailed in https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04. _these instructions were written for Ubuntu 16 but work perfectly for Ubuntu 18_

## Pulling the docker image and running it as a container
* To pull the docker, it's not necessary to login from the terminal, just run the following:
`docker pull omrsregrepo/bahmni_base:22102019`
* After the image has been pulled you should be able to see it when you do `docker images`
* A container is a running instance of an image. The last step is to run our image to make container with `docker run -e container_name=openmrseregister -it -d --restart always -p 443:443 -p 80:80 -p 8069:8069 -p 8000:8000 --privileged --name openmrseregister -v openmrseregister:/openmrseregister omrsregrepo/bahmni_base:18112018 /bin/bash`
* To check that indeed we have a container running, you can do `docker ps`. 

## Starting Services
Often times, we're going to encounter situations where a container is running but the services inside the container are not, to start your services running the following commands in this order:
1. `services start mysqld`
2. `services start httpd`
3. `services start openmrs`
4. `services start bahmni-reports`

Now you should be able to see eRegister when you browse to http://192.168.8.10/bahmni/home. *you'll use the IP address of your server*  

## Enabling/Disabling Locations

Depending on the health facility where the server will be deployed, we'll have to either enable or disable locations in the database.
To do all of these, it is highly recommended that we run all of our sql queries through phpMyAdmin and shy away from using CLI. Browse to http://192.168.8.10/mydb and use the following credentials. *remember to use your IP address*

* username: 
* password: 

Browse to the SQL tab and run the following `sql loading...`

## Configuring Backup
CONTENT LOADING....
 






