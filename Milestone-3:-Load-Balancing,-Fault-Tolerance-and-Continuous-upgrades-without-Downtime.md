##Architecture
Below diagram depicts the architecture for our application:

![Architecture](https://github.com/airavata-courses/TeamFlash/blob/master/Architecture.png)

As shown in architecture, we have used zookeeper to achieve load-balancing and fault tolerance. We have replicated different instances for all micro-services. 

##Technology Used
* Zookeeper Server
* Curator Framework(For Java Services)
* Kazoo Framework(For Python Services)

##Load Balancing
We have deployed 3 instances each of following microservices: 
* Data Ingestor
* Storm Detection 
* Storm Clustering 
* Forecast Trigger 
* Run Weather Forecast

Whenever service is deployed it is deployed on all these three instances. Each instance of services registers itself to Zookeeper server along with its ip and port dynamically. Gateway contacts "Load Balancer Manager" service to get response from desired service. Load Balancer Manager service uses ServiceProvider implementation of Curator Framework. Round-robin Provider Strategy is used in service discovery which rotates instances available under given path so each gets some job to do.

##Fault Tolerance
Each instance of microservice is registered with the zookeeper server. For any microservice, if any instance goes down, zookeeper server will delete the node for that instance. Hence when the request is sent to Load balancer, zookeeper server will return the node of server which is up and running. Thus flow of the application will not be interrupted and fault tolerance for the application is achieved.    

##Continuous Upgrades without Downtime
Services are deployed on EC2 instance one at a time which enables the application to run while new code for service is getting updated on one instance. Hence application upgrades happen without any downtime. 
Also if the upgrades fail on the first instance, they do not proceed for the remaining instances

##Explanation as per CAP Theorem
###Consistency
For each of the microservice mentioned earlier are containerized through docker. This docker is replicated across the 3 instances. Thus every instance of the service will provide same and consistent results with each other. 

###Availability
We have used zookeeper servers for load balancing the services. The zookeeper servers maintains high availability for all three services. We have 3 instances of zookeeper servers as well which creates a quoram and elects a leader which communicates with its clients. Thus high availability of Zookeeper servers are maintained. Each microservice registers itself on these zookeeper nodes as per following structure:

/[Name of service]/worker/[unique id of instance of service]

Thus, each service node will have three unique ids registered. Zookeeper uses heartbeat mechanism to make sure that only available service is provided to the client. This is achieved by creating ephemeral nodes of each instance of service and using a ticktime of 2000s. Thus whenever any service goes down its node will be removed from the worker node of that service and thus zookeeper will not provide that instance to the client.

###Partition Tolerance
In our architecture, if gateway is goes down then the whole system will not work. In other cases, as explained above, if any of the service instance is down then other two instances will keep system running.

##How to stop a service
####Instance 1: 52.9.64.108 
This instance contains Gateway and registry along with all the other services. Please do not stop this instance. However if you want to stop individual services you can stop their docker containers. This instance also contains zookeeper server 2.

####Instance 2 and 3: 52.52.165.77 and 52.52.164.169
All the services are deployed on these instances. Services: Data Ingestor,Storm Detection, Storm Clustering, Forecast Trigger and Run Weather Forecast. All the services can be stopped on this server by stopping their individual dockers. You can also close the instance itself. 52.52.165.77 instance also contains zookeper server 3.
  
####Instance 4: 52.52.144.190
This instance contains Zookeeper server 1 along with Load Balancer Manager service. Please do stop this instance or services on this instance.

##Code to break service
We have used following code to break our services:


    private void doCapactiyTesting()
    {
        List<ArrayList<Integer>> bigList = new ArrayList<ArrayList<Integer>>();

        int result = 0;
        for (int k = 0; k < 500; k++) {
            ArrayList<Integer> list = new ArrayList<Integer>();
            for (int i = 0; i < 500; i++) {
                list.add(i);
                result += Math.pow(i, 10000);
            }
            bigList.add(list);
        }       
    }

We have added this code for testing purpose only and then commented it.

##Observations:
Here we have ran multiple load tests with different parameters through SoapUI Tool.
###Test Approach: 
Load Testing with Burst Strategy which creates high traffic in Bursts, after each Burst the baseline LoadTest can assert that the system handles and recovers as required
###Scenarios used for Load Testing:
* Test 1: Threads: 10, Limit on total number of runs per thread: 10
* Test 2: Threads: 100, Limit on total number of seconds to run: 10
* Test 3: Threads: 10, Limit on total number of seconds to run: 100
* Test 4: Threads: 100, Limit on total number of seconds to run: 100

Following tests are run on ForecastTrigger service.
![Capacity Testing Graph](https://github.com/airavata-courses/TeamFlash/blob/master/Capacity)

Observations for Load Balanced instance:

|Tests	  |Minimum |Maximum |Average |Last Request | Count |TPS   | Bytes | BPS   |
|---------|--------|--------|--------|-------------|-------|------|-------|-------|
|Test 1	  |69	   |919     |529.63  |342          |100    |16.85 |92,000 |15509  |
|Test 2	  |175     |175     |175     |175	   |1	   |5.34  |4532   |24235  |
|Test 3	  |69	   |1127    |138     |138	   |333    |7.04  |1728   |12169  |
|Test 4	  |81	   |9940    |126     |126	   |272    |7.87  |1728   |13606  |

Observations for Single instance:

|Tests	  |Minimum |Maximum |Average |Last Request | Count |TPS   | Bytes | BPS   |
|---------|--------|--------|--------|-------------|-------|------|-------|-------|
|Test 1	  |305	   |805     |690.03  |611          |100    |14.19 |1800   |255    |
|Test 2	  |2330    |2330    |2330    |2330	   |1	   |0.42  |18     |7      |
|Test 3	  |373	   |1027    |705     |705	   |301    |1.39  |18     |25     |
|Test 4	  |2622	   |9926    |7933    |7933         |173    |0.12  |18     |2      |

##Service URL
Please login the application at [http://52.9.64.108:8888/login](http://52.9.64.108:8888/login)