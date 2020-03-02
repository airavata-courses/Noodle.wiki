Welcome to the Noodle wiki!

# Getting Started

This document is a step-by-step guide to have the system up and running on your machines.

### Clone the project from integration branch
```
git clone -b integration https://github.com/airavata-courses/Noodle.git
```

### Pre-requisites (You can easily find the installation instructions at the provided link)
[After all installations, please add the appropriate folder to the path variable of your system as per requirements. You can find the instructions for the same in the links provided below.]

1. [NodeJS](https://nodejs.org/en/download/)
2. [Python](https://www.python.org/downloads/) : <br>
    Please ensure your python version is greater than 3.7.0.
3. [Java](https://java.com/en/download/manual.jsp) : <br>
   Please ensure your java version is 13.
4. [Spring Boot](https://spring.io/tools3/sts/all)
5. [Maven](https://maven.apache.org/download.cgi)
6. [MongoDB](https://www.mongodb.com/download-center/community) :<br>
   [MongoDB Ubuntu guide](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04) will be helpful for smooth installation of MongoDB in Ubuntu 16+.
7. [PostgreSQL](https://www.postgresql.org/) :<br>
   [PostgreSQL Ubuntu Guide](https://computingforgeeks.com/install-postgresql-12-on-ubuntu/) will be helpful for smooth      installation of PostgreSQL in Ubuntu 16+ .<br>
    Please ensure your PostgreSQL version is 12, and  set the password as idontknow.3 while installing.
   

 
### Kindly install all libraries mentioned using  - pip install  [library-name]

1. flask
2. flask_sqlalchemy
3. flask_script
4. flask_migrate
5. json
6. kafka-python
7. boto3
8. metpy
9. psycopg2


### After installing PostgreSQL , open pgAdmin and create the following databases 

1. retrievedb
2. processdb
3. sessiondb
4. modeldb

 
# Setting up kafka and zookeeper

Please follow the instructions mentioned in the [link](https://medium.com/@shaaslam/installing-apache-kafka-on-windows-495f6f2fd3c8)

In kafka installed directory,  please go the config folder and make the following changes<br>
In /config/server.properties add the following line<br>
listeners=PLAINTEXT://127.0.0.1:9092

Create the following topics in kafka 

1. data-retrieve
2. retrieved-data
3. processed-data
4. retrieve-session
5. process-session
6. model-session
7. current-status



# Setting up each microservice

## 1. User Management

### Execute the service
```
Note: make sure port 5000 is unoccupied on the system

 1. open cmd/terminal in usermanagement directory
 2. run 'npm install' or 'npm i' command to install required packages
 3. run 'node server.js' command to start the service
```

## 2. Data Retrieval

### Execute the service
```
 1. open a new cmd/terminal in dataretrieval directory
 2. run 'python app.py db init' 
 3. run 'python app.py db migrate'
 4. run 'python app.py db upgrade'
 5. run 'python app.py retrieve_data'
```


## 3. Data Processing

### Execute the service
```
 1. open a new cmd/terminal in dataprocessing directory
 2. run 'python app.py db init' 
 3. run 'python app.py db migrate'
 4. run 'python app.py db upgrade'
 5. run 'python app.py process_data'
```

## 4. Data Modeling

### Execute the service
```
 1. open a new cmd/terminal in datamodeling directory
 2. run 'python app.py db init' 
 3. run 'python app.py db migrate'
 4. run 'python app.py db upgrade'
 5. run 'python app.py execte_model'
```

## 5. Session Management

### Execute the service
```
Note: make sure port 5010 is unoccupied on the system
 1. open the directory in Spring Tool Suite.
 2. Click on run -maven clean Install .
 3. Once build is success run it as Spring Boot Application.
```

## 6. API Gateway

### Execute the service
```
Note: make sure port 5000 is unoccupied on the system
 1. open cmd/terminal in apigateway directory
 2. run 'npm install' command to install required packages
 3. run 'node server.js' command to start the service
```


## 7. User Interface

### Execute the service
```
Note: make sure port 3000 is unoccupied on the system
 1. open cmd/terminal in frontend directory
 2. run 'npm install' command to install required packages
 3. run 'npm run start' command to start the service
```

***
## Accessing the service after the setup is done
 * Now you can go to localhost:3000 to access the services from the User Interface
 * You can create an account by clicking the Register link and providing the necessary details
 * You can login with your credentials
 * You can submit a task by selecting a provided radar stations on the 'Run command' button
 * After your task is submitted, you can view your results and pasts sessions on 'Sessions' button
 * Feel free to create issues [here](https://github.com/airavata-courses/Noodle/issues) related to errors and fixes with appropriate labels and brief description 