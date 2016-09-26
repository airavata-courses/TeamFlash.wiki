# Registry

Registry is also a microservice which will persist all actions of the science gateway in the database and show a queriable audit trails. It will log all requests, responses for microservices along with times and can display them through API Gateway. Each microservice will communicate directly with registry to send their logs.

Technology:
* Java
* MySQL DB