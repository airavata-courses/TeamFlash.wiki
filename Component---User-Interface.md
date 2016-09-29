# User Interface

Technologies used:
* HTML
* JavaScript

Login Screen:

The first page that the user is routed to is a login screen where he/she has to enter his credentials to access the Gateway application. The login screen routes the request to an authentication module in the back end Node JS framework. If the user is authenticated and has the required access rights he is routed to our main index page. If the user does not have the required access rights or is an invalid user he is redirected back to the login page.

Index Screen:

The index page is the place where the user can access the gateway application to make requests to other modules of our micro-services.

On user interface has these following fields:
* Date(DD/MM/YYYY) : Date has to be entered in this particular format.
* Time(Number)
* NEXRAD Station Name(Drop Down Menu)

UI interacts with API Gateway to authorize user, send inputs to the subsequent micro-services and receive acknowledgement from them.The final output is the weather prediction of the location if a positive response is obtained from forecast trigger micro-service or else "No" is printed to suggest that right now forecast trigger is not required i.e., it won't run

Back to Milestone 1 Page : [Milestone 1](https://github.com/airavata-courses/TeamFlash/wiki/Milestone%201)