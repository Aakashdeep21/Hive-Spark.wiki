## Hive Table Command
Customer Dataset
``` 
create table hive_spark.customers( 
customer_id string,
customer_unique_id string,
customer_zip_code_prefix string,
customer_city string,
customer_state string) 
row format delimited
fields terminated by ','
tblproperties('skip.header.line.count'='1');

```