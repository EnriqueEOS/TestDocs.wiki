
## Data Lake Ingestion Process Diagram

![image](https://user-images.githubusercontent.com/64421257/111699604-f4e42480-87fd-11eb-8d67-ba35732fa2a3.png)


## Ingestion Process First Stage 

![image](https://user-images.githubusercontent.com/64421257/111701325-4a213580-8800-11eb-8bc7-6fdd40343fd5.png)

Notes:
1. All Lambda functions are written in Python v3.6. AWS supports up to v3.8. We use psycop2 to communicate with RDS PG and v3.6 is the most reliable version for interaction with the psycopg2 library.
2. The `eos-ingestion-distributor` uses the tags added to the file by the portal to determine the file type and place it in the appropriate bucket.
3. The `-uuid` lambdas Move the tags into the file and adds a UUID at the end of the file name to guarantee uniqueness of file name. The pandas library is used to do this.
4. The `eos-file-processing-queue` lambda writes the file name to the table waiting-to-process and the file type. The PS worker looks for new records added to this table.
5. All buckets are in us-east-1 AWS region. All buckets have a ObjectCreated event, when a new object gets in the bucket this calls the appropriate lambda function. 
6. RDS PG DB is located in us-west-2 AWS region.

## Ingestion Process Second Stage 

![image](https://user-images.githubusercontent.com/64421257/111703728-a89be300-8803-11eb-88ee-751e5aa4d344.png)

Notes:
1. Powershell functions live under the Tableau Server running on schedule, when one worker finds a new record to be processed the corresponding powershell job begins the ingestion.
2. Powershell contain calls to pg_functions in order to process the file.
2. Powershell functions connect the databaeses via ODBC.
3. Portal DB and RDS PG are connected via postgres Foreign Data Wrappers (FDW).
4. RDS DB uses aws_s3 extention to import files in a bucket directly into tables.

###  Detailed View of the 3rd Step 

![Data_Lake_III](https://user-images.githubusercontent.com/64421257/111703392-2f03f500-8803-11eb-90fe-43af461b7905.png)

Notes:
1. The last step in the ingestion process creates an SQS Message with the school_year and district_id value and get send to the corresponding queue.
2. The message is picked up by a Lambda and gets processed, the goal is to make available the new ingestion data in Athena.
3. Glue Python scripts use a language that is an extension of the PySpark Python dialect for extract, transform, and load (ETL) jobs.

## Portal User Updates

Portal users have the option to update Students, Staffs, Tests and Courses using the Portal, this modifications take place in the portal DB, we need a way to reflect this changes to the Data Lake since it is our trusted data source. To achieve this we send a message to an SQS queue to reflect this changes into the DL.


![Data_Lake_V](https://user-images.githubusercontent.com/64421257/112363375-0b292f00-8c9b-11eb-80fe-92b4a30a1048.png)

