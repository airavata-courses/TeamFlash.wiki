#Milestone 3

##Zookeeper

##Architecture
Below diagram depicts the architecture for our application:

![Architecture](https://github.com/airavata-courses/TeamFlash/blob/master/Architecture.png)

As shown in architecture, we have used zookeeper in load-balancing  and have replicated different instances for all micro-services. 

##Load Balancing

##Fault Tolerance
Each instance of microservice is registered with the zookeeper server. For any microservice, if any instance goes down, zookeeper server will delete the node for that instance. Hence when the request is sent to Load balancer, zookeeper server will return the node of server which is up and running. Thus flow of the application will not be interrupted and fault tolerance for the application is achieved.    

##Continuous Upgrades without Downtime
Services are deployed on EC2 instance one at a time which enables the application to run while new code for service is getting updated on one instance. Hence application upgrades happen without any downtime. 
Also if the upgrades fail on the first instance, they do not proceed for the remaining instances

##How to stop a service

##Code to break service

##Service URL
