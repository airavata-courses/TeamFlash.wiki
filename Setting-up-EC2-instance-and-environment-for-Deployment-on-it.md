# Setting up EC2 instance 

1) Follow the instructions by TeamApex for Milestone 5 to set up an EC2 instance, a S3 bucket and setup code deploy on the EC2 environment. 

[Link to Documentation](https://github.com/airavata-courses/TeamApex/wiki/Milestone-5-Guide-to-Setting-Up-Amazon's-CodeDeploy-Travis-Integration)

2) Connect to EC2 instance and follow the steps given below: 

##For java services
```
sudo yum install java-1.8.0
sudo yum install java-1.8.0-openjdk-devel
sudo /usr/sbin/alternatives --config java
```

```
yum install tomcat7
cd /usr/share/tomcat7/bin
vi start.sh
###update the script inside this file: 
sudo service tomcat7 start

vi stop.sh
###update the script inside this file: 
sudo service tomcat7 stop
```

##For mysql services
``` 
yum install mysql mysql-server
service mysqld start
###Then, try the one of the following following: (if you have not set password for mysql)
mysql -u root
### the mysql terminal opens. Execute the below commands
create database sg
create user test@localhost IDENTIFIED by '123456'
GRANT ALL PRIVILEGES ON sg.* TO test@'localhost'
use sg 
CREATE TABLE `user_request_log_dtls` (
  `request_id` varchar(500) NOT NULL,
  `username` varchar(100) DEFAULT NULL,
  `microservice` varchar(20) DEFAULT NULL,
  `log_description` varchar(500) DEFAULT NULL,
  `log_date` datetime DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
## For mongo services

```
cd /etc/yum.repos.d
vi mongodb-org-3.2.repo
###add following to the mongodb-org-3.2.repo file:
[mongodb-org-3.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.2.asc

sudo yum install -y mongodb-org
vi /etc/mongod.conf

###add private IP in bindIP field. You van find private IP in the description of your instance
```

##For node services
``` 
sudo yum install nodejs npm --enablerepo=epel
```