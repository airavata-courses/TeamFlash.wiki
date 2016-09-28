# Milestone 1

Milestone 1 consists of building an end-to-end system with following components:
* [User Interface](https://github.com/airavata-courses/TeamFlash/wiki/Component---User-Interface)
* [API Gateway](https://github.com/airavata-courses/TeamFlash/wiki/Component-API-Gateway)
* [Registry](https://github.com/airavata-courses/TeamFlash/wiki/Component-Registry)
* [Data Ingestor](https://github.com/airavata-courses/TeamFlash/wiki/Component-Data-Ingestor-Microservice)
* [Storm Detection](https://github.com/airavata-courses/TeamFlash/wiki/Component-Storm-Detection-Microservice)
* [Storm Clustering](https://github.com/airavata-courses/TeamFlash/wiki/Component-Storm-Clustering-Microservice) 
* [Forecast Trigger](https://github.com/airavata-courses/TeamFlash/wiki/Component-Forecast-Trigger-Microservice)
* [Run Weather Forecast](https://github.com/airavata-courses/TeamFlash/wiki/Component-Weather-Forecast-Microservice)

Major Activities:
* [Continous Integration](https://github.com/airavata-courses/TeamFlash/wiki/Continuous-Integration)
* [Code Deployment](https://github.com/airavata-courses/TeamFlash/wiki/Code-Deployment)

![alt text](https://github.com/airavata-courses/TeamFlash/blob/master/flash_logo.png "Logo Title Text 1")

##The Architecture Followed : 

1) Each Microservice interacts with the Gateway via REST. 

2) Gateway Microservice is responsible for collecting all the information sent by each microservice and finally post the result to our UI module.

