# OAuth 2.0 - Implementation 

# Dockerize

* Our dockerizing architecture follows a basic principle that we encapsulate each of our microservice in a container and then deploy that container on the EC2 instance. 

* The primary reason why we decided on this architecture is because it syncs with the microservice concept of independent deployment and continuous integration and deployment. Also, since our environment for each microservice is different (multiple languages), it was much cleaner to have a separate container for each microservice.

 * For continuous deployment of these containers, we are building the containers inside the EC2 instance and deploying them there. We are making sure that we removing all the previous rogue containers present on the instance which is helping us host all the containers on a micro EC2 instance. 

#Testing

 

