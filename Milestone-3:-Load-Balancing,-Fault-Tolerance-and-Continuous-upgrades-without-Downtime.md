#Milestone 3

##Zookeeper

##Architecture

##Load Balancing

##Fault Tolerance
Each instance of microservice is registered with the zookeeper server. For any microservice, if any instance goes down, zookeeper server will delete the node for that instance. Hence when the request is sent to Load balancer, zookeeper server will return the node of server which is up and running. Thus flow of the application will not be interrupted and fault tolerance for the application is achieved.    

##How to stop a service

##Code to break service

##Service URL
