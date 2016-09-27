# Data Ingestor

This module communicates with the gateway and forms the URL when provided with date, time and NEXRAD station as an input parameter. It forms and returns an URL which is then returned back to the gateway module, which then forwards the url to Storm Detection micro-service to fetch the KML file.  

Technology Used:  

1.Camel-Jetty as an enterprise integration pattern  
2.Java