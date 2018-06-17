The Jobs API is a tool for logging the outcome of ETL scripting jobs. It is designed to support the task of "incremental" data loads—i.e., loading only new or updated records from a source database to a destination database. 

The basic workflow including the Job API in your ETL workflow is:

1. At the beginning of your ETL job, query the Job API to retrieve the timestamp of the last time your script successfuly ran.

2. Use this timestamp as a temporal filter to extract new/modifed records from the source database.

3. At the completion of your ETL job, register the successful outcome with the Job API.


## Querying the API

The test instance is available at http://transportation-data-test.austintexas.io/jobs, and it can queried using any PostGREST route, as described in the (PostgREST documentation)[http://postgrest.org/en/v5.0/api.html]. 

## Field Definition:

|Fieldname | Field Type | Description 
|-------------:|-------------:|-------------:|
|id | SERIAL PRIMARY KEY | System-generated incremental ID
|name | TEXT | Name descriptor of the job. 
|start_date | TIMESTAMP WITH TIME ZONE NOT NULL
|end_date | TIMESTAMP WITH TIME ZONE
|message | TEXT
|status | TEXT NOT NULL
|records_processed | INTEGER
|source | TEXT NOT NULL
|destination | TEXT


## Python Example

We've written a Python utility to interact with the jobs interface, it's included in our (transportation-data-utils (tdutils))[] pagackge. It requires Python 3 can be installed with

```pip install tdutils```

To interact with a 


1. 


## tdutils

We use the tdutils







The basic workflow including the Job API in your ETL workflow is:

1. At the beginning of your ETL job, query the Job API to retrieve the timestamp of the last time your script successfuly ran.

2. Use this timestamp as a temporal filter to extract new/modifed records from the source database.

3. At the completion of your ETL job, register the successful outcome with the Job API.


## Python Example


The test instance is available at http://transportation-data-test.austintexas.io/jobs

We'ce written a Python utility to interact with the jobs interface. You can install it with: `pip install tdutils`

To interact with a 


1. 


## tdutils

We use the tdutils




