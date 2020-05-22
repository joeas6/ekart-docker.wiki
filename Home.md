## Welcome to ekart-docker wiki!

A simple MEAN Web application is built and dockerized. This repository has the docker-compose file. The steps are detailed below to spin the container up.

**Pre-requisite:**
* Ubuntu machine
* Minimum 2 GB RAM
* Docker, Docker compose and Git client installed on it.

**Steps:**
* Identify/Create a Ubuntu System (Standalone/AWS or from any other cloud providers. We have used a AWS EC2 Ubuntu system)
* Once created, connect the machine through any SSH Client
* Now install Docker and Docker compose in the machine. (For example: `sudo apt-get install docker.ce`). Like wise, you need to  install docker compose as well
* Now, install git client if it is not installed. By default, this will be available.
* Clone the project (https://github.com/joeas6/ekart-docker) into your docker host
* When you see see the folder you would see only one file docker-compose.yml
* But there is one more file called .env which is invisible. 
* Open .env file by firing cat or nano commands.
* There will be 2 entries. Update both with your docker host IP.
* Save the file and exit
* Now trigger. `docker-compose up` command from ekart-docker folder
* Wait till all the container are up and running
* Once done, fire `docker ps` command to see all the containers
* Now access the application by `http:<IPAddress>`
* You will see the application up and running in port 80

Should you have any queries, please feel free to contact me at joeas6@yahoo.com

Happy Dockerizing :-)

Regards,
Joe
