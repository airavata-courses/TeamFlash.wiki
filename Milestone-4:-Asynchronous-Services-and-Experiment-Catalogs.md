##Job Submission to Mesos
For this milestone we have updated Run weather forecast service which will be responsible for submitting job to mesos cluster through aurora framework. While running a complete cycle, user will enter all details through UI. Whenever the weather forecast service is called it will submit the job on Mesos cluster. To perform this task we have generated a thrift client in java. Whenever service submits a job to mesos it will save its generated id in a sql database. This id will be used to further to save status of the tasks in this job. 

##Job Monitoring
The id generated in the above task will be used to keep track of status. Again, Run Weather Forecast service is responsible to keep on monitoring the job and update the status in the database. Gateway will receive job status from this service and in turn Gateway will show the details on the UI. 

##Updates on UI
User can submit a request through UI and the submitted job id with status will be shown on the page. If user need to add a new job, user need to start a new request. While if user need to resubmit an existing job again then user have to raise a new request again with the same details.