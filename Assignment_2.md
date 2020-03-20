Welcome to the Noodle wiki!

## System Architecture 
![ADS_architecture](https://github.com/airavata-courses/Noodle/blob/master/ADS_architecture.PNG)


## Tasks accomplished in this milestone
-	Containerization of each service using Docker
-	Setup Kubernetes Master-Slave integration
-	CI/CD using Apache Jenkins to build, test and deploy containers on Kubernetes Master
-	Perform load balancing testing on each microservice using JMeter


## Docker
The following micro-services have been dockerized::
* Dockerized-Gateway-API
* Dockerized-Front-End
* Dockerized-Data-Retrieval
* Dockerized-Session-Management
* Dockerized-User-Management
* Dockerized-Data-Processing
* Dockerized-Data-Modeling

[DockerHub](https://hub.docker.com/)

Docker hub credentials:: 
* Username: nayeemullahbaig
* Password: noodlemaster12
$ Repository name: noodle

Whenever there is a push in the development branch, Jenkins builds the docker images of the corresponding microservice branch and uploads it to Docker Hub.