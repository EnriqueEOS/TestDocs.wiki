# Data Lake Error Monitoring

We have a setup to monitor our Data Lake processes, when an event occur the monitoring tools write a message into our `#datalake-monitoring` Slack Channel to inform about the issue and take the corresponding actions.

## 1. Load error log table entry:
The ingestion process uses PostgreSQL functions. Each function has an error trap to report any errors that may occur. These errors are written to the load_error_log table in the RDS DB. We have a lambda that checks that table periodically for any new errors and write those errors to slack.

Example of entry :  

![image](https://user-images.githubusercontent.com/64421257/112366190-221d5080-8c9e-11eb-99f1-8ae71780290c.png)

## 2. Cloudwatch Lambda Alarms 

The Data Lake process contain several lambda functions, we need to know when errors are present. For this we are using the CloudWatch Alarms service, on Lambda failure this alarm send a SNS message that triggers a lambda and reports the error to Slack.

![image](https://user-images.githubusercontent.com/64421257/112370328-da4cf800-8ca2-11eb-8e03-eece8e07df56.png)

Example of entry: 

![image](https://user-images.githubusercontent.com/64421257/112370958-a45c4380-8ca3-11eb-97b1-6226a7763f5c.png)

## 3. SQS Dead Letter Queue Notification 

When an SQS message triggers a lambda and it fails to process the message, it will retry to process the message until it's successful, this may cause lambdas running on infinite loops. For this reason is advised to use the mechanism of Dead Letter Queues, we use this configuration to send a failed message into our DLQ after 3 unsuccessful attempts, when a message arrives to the DLQ we get a notification in Slack.

Example of entry: 

![image](https://user-images.githubusercontent.com/64421257/112384687-5865ca80-8cb4-11eb-8ea1-b9de64491cd2.png)
