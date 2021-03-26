We use an optimized storage in S3 buckets with Apache Parquet format.
The Glue jobs use the RDS PG DB as data source and perform an ETL process to convert the data in parquet files. Folders where data is stored on S3 are mapped to partitions. This partition format give us some benefits, Athena leverages these partitions in order to retrieve the list of folders and optimize the queries.

This is an example of folder partition for student_demographic_model in this case we use 3 partition levels: `school_year` `district_id` and `school_id` the glue job creates 20 parquet files under the last partition folder.

![Data_Lake_Partition_Glue](https://user-images.githubusercontent.com/64421257/112684566-d0f59400-8e38-11eb-8836-d3111ac68971.png)