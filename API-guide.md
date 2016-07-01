## Universal interface
All the core RCB Cyclops micro services offer the same HTTP RESTful API interface. You can rely on this structure to be always present, therefore you can write your own applications or visual interfaces on top of them, where it doesn't matter whether it is UDR, CDR or Billing micro service, as they all work in the same fashion.

## Performant queries
In order to guarantee that all API queries are performant (based on administrator's wishes), all responses are paginated. Which means that if your query execution would contain 20'000 records, but administrator specified page size limit of 5'000, you will only get a subset of data. However, you will also see the following metadata:

* **displayedRecords** - number of returned records
* **totalRecords** - number of total records
* **pageNumber** - what page are you looking at
* **pageSize** - what is the page limit size

If you are running autoscaler or are scaling in/out containers, effectively spawning new instances on peak loads, you can easily parallelise these queries and ask for more than just one page at the time. You will still need to collect all the data for queries you want to execute manually and traverse all the pages, in order to have a guarantee that micro services will have desired performance.

## List

## Status
At any time you can 


## Measurements
