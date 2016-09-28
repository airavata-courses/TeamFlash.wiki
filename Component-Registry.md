# Registry

Registry is also a micro-service which will persist all actions of the science gateway in the database and show a queriable audit trails. It will log all requests, responses for micro-services along with times and can display them through API Gateway. The gateway acts like an interface for each micro-service to access the registry module.Each micro-service will communicate with the gateway with a response or request and the gateway logs it to the registry module which is a micro-service in its own.

The gateway sends an request to our registry module, which then determines what kind of request(insert,delete,update,fetch) it is with its parameters. We have used REST as our communication mechanism.

Technology:
* Java
* MySQL DB
* Camel-Jetty as an enterprise integration pattern

Currently to view the logs, we haven't integrated it with the UI. To view the logs, we need to connect to our instance and run the following commands : 

```
sudo mysql -u test -p
password : *******

use sg

select * from user_request_log_dtls;
```

Each request which triggers the chain will have a different request ID, and is inserted into the Database. 

Back to Milestone 1 Page : [Milestone 1](https://github.com/airavata-courses/TeamFlash/wiki/Milestone%201)