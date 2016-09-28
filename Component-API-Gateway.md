# API Gateway

This component is the orchestrator to all the microservices. It will communicate with each microservice and provide inputs/receive responses from them. All microservices run individually and independent from each other with the help of API Gateway communicate with each other. It is also connected with MongoDB for user management services.

All communication to and from the gateway module is via REST.

Technology used:
* Node.js framework
* MongoDB

Node JS(Full Fledged Javascript Language):

Node JS is an light weight back-end framework which acts as a server of our web based enterprise application. All the requests and response from and to different micro-services are routed through this module.Each micro-service gets request from Node JS module and the it decides what needs to be done with that response(whether to send it to another micro-service or to an UI). 

Mongo DB:

This is our user management non-relational database module which gives us the power of scalability and high volume requests. We have authorization module of Node JS interact with the Mongo database for user validation and access.

Back to Milestone 1 Page : [Milestone 1](https://github.com/airavata-courses/TeamFlash/wiki/Milestone%201)