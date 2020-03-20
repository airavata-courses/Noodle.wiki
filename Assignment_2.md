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
* Repository name: noodle

Whenever there is a push in the development branch, Jenkins builds the docker images of the corresponding microservice branch and uploads it to Docker Hub.

## Jenkins
Jenkins - http://149.165.171.55:8080/
* Username: noodlemaster
* Password: noodlemaster

Flow ::
1. Utilizes github webhook to build docker image and upload it on DockerHub corresponding to the branch on which the change is pushed.
2. After this job is executed, triggers Kubernetes master to deploy the new docker image.

## Getting Started

The application is already deployed on Jetstream instances which can be accessed by going to ::
* http://149.165.171.65:31505/

## Steps to test Fault Tolerance
* For accessing the deployed microservice, you will require the private ssh key.
* SSH into the master instance using the following command :
```
 ssh ubuntu@149.165.171.65

```
#### KubeCTL commands :
* We can try the following commands ::
1.) See deployed pods :
```
kubectl get po
```
This should list down all the deployed microservices and their pods with their status, no. of restarts and age.

2.) To check the running services : 
```
kubectl get svc
```
3.) See logs of pods :

```
kubectl logs $POD_NAME

```

4.) Delete a pod for testing :

```
kubectl delete pod $POD_NAME

```
This should delete the pod and then list the pods to see that the pod would have restarted with an age of < 1 minute. 


2.	From the menu on the left side, select **pods**. Here you can see all the pods that have been deployed by the Kubernetes. 
3.	Click on any pod of your choice and on the top right corner of the screen click on **Delete** to delete it.
4.	You will see a new container automatically being created and a new pod will soon be running on this container.