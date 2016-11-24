# OAuth 2.0 - Implementation 
OAuth 2.0 is the next evolution of the OAuth protocol which was originally created in late 2006. OAuth 2.0 focuses on client developer simplicity while providing specific authorization flows for web applications, desktop applications, mobile phones, and living room devices. This specification is being developed within the IETF OAuth WG and is based on the OAuth WRAP proposal.

We have used google OAuth2 implementation.Google APIs use the OAuth 2.0 protocol for authentication and authorization. Google supports common OAuth 2.0 scenarios such as those for web server, installed, and client-side applications.
To begin, obtain OAuth 2.0 client credentials from the Google API Console. Then your client application requests an access token from the Google Authorization Server, extracts a token from the response, and sends the token to the Google API that you want to access. For our case we used google+ application request. But with the API you could even ask for access to "Google Drive" and any other google app.

For details please follow the link below : -

[Google OAuth](https://developers.google.com/identity/protocols/OAuth2)
# Dockerize

Our dockerizing architecture follows a basic principle that we encapsulate each of our microservice in a container and then deploy that container on the EC2 instance. 

* The primary reason why we decided on this architecture is because it syncs with the microservice concept of independent deployment and continuous integration and deployment. Also, since our environment for each microservice is different (multiple languages), it was much cleaner to have a separate container for each microservice.

* For continuous deployment of these containers, we are building the containers inside the EC2 instance and deploying them there. We are making sure that we removing all the previous rogue containers present on the instance which is helping us host all the containers on a micro EC2 instance. 

#Testing
### Acceptance Testing:
We have created UAT scripts to test following scenarios:
* Login
* Logout
* Trigger Forecast Request

Technologies used:
* Selenium WebDriver
* Java
* JUnit

The scripts are present at in Testing/UAT branch. For now, we have written scripts for Chrome browser. So, Chrome browser is a prerequisite to run these scripts.

### Unit Testing:
We have added unit tests in each micro service to test basic working functionality.
 
* For Java services we have used JUnit framework
* For Python services we have used Unittest and Nose framework

### Capacity Testing:

We have used SoapUI tool for testing capacities of our services. For this milestone we have plotted graphs for Java Services here as the logic we tried to exhaust the services is same in all services so the results will be almost same for all.

Graphs:

**Forecast Trigger:**

![Forecast Trigger](https://github.com/airavata-courses/TeamFlash/blob/master/Load%20Testing%20stats/LoadTestingForecastTrigger.jpeg)

[Statistics for Forecast Trigger](https://github.com/airavata-courses/TeamFlash/blob/master/Load%20Testing%20stats/EC2-Forecast%20Trigger%20statst.xml)

**Run Weather Forecast**

![Run Weather Forecast](https://github.com/airavata-courses/TeamFlash/blob/master/Load%20Testing%20stats/LoadTestingRunForecast.jpeg)

[Statistics for Run Forecast](https://github.com/airavata-courses/TeamFlash/blob/master/Load%20Testing%20stats/EC2-RunForecas%20statst.xml)

##Service URL
Please login the application at [http://ec2-52-55-196-63.compute-1.amazonaws.com:8888/](http://ec2-52-55-196-63.compute-1.amazonaws.com:8888/)
