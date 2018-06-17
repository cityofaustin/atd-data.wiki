The Jobs API is a tool for logging the outcome of ETL scripting jobs. It is designed to support the task of "incremental" data loads—i.e., loading only new or updated records from a source database to a destination database. 

The typical ETL workflow using the Job API is:

1. At the beginning of your ETL job, query the Job API to retrieve the timestamp of the last time your script ran successfully.

2. Use this timestamp as a temporal filter to extract new/modifed records from the source database.

3. At the completion of your ETL job, register the successful outcome with the Job API.

## Querying the API

The test instance is available at http://transportation-data-test.austintexas.io/jobs, and it can queried using any PostGREST route, as described in the [PostgREST documentation](http://postgrest.org/en/v5.0/api.html). 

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

We've written a Python utility to interact with the jobs interface. It's included in our [transportation-data-utils (tdutils)](http://github.com/cityofaustin/transportation-data-utils) pacakge. `tdutils` requires Python 3 and can be installed with `$ pip install tdutils`.

```python
from tdutils import jobutil

job = jobutil.Job(
    name='my_etl_job',
    url='http://transportationd-data-test.austintexas.io',
    source='inventory_system',
    destination='data_warehouse',
    auth='secret-json-web-token-issued-by-admin')

``` 
