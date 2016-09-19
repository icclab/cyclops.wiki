## Prerequisites
Now that you have [installed](https://github.com/icclab/cyclops/wiki/Dependencies), [configured](https://github.com/icclab/cyclops/wiki/Configuration) and [deployed](https://github.com/icclab/cyclops/wiki/Deployment) the RCB Cyclops framework, you can proceed with the Rating-Charging-Billing workflow.

## Usage collection
Based on your underlying system, whether you are measuring CloudStack or OpenStack - both being IaaS, or you have developed your [own collector](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) for any PaaS, SaaS or IoT scenario, all events and usage records will be processed and persisted by UDR micro service.

## Rating, Charging and Billing
Every single core micro service is [listening](https://github.com/icclab/cyclops/wiki/Configuration#rabbitmq) on two queues, one being [data queue](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) and second designated for execution of predefined [commands](https://github.com/icclab/cyclops/wiki/Executing-commands).

![](http://icclab.github.io/cyclops/assets/images/architecture_core_rate.png)

### UDR micro service
In case of UDR micro service the usage data records are being stored into InfluxDB time series database and based on developer's [preference](https://github.com/icclab/cyclops/wiki/Incoming-data-structures), published over RabbitMQ.

##### Queries
The usage data records are made available to you via RESTful API [paginated queries](https://github.com/icclab/cyclops/wiki/API-guide)

##### Commands
The UDR micro service has a command support for generating UDR records out of available Usage Data frames. Those are automatically downsampled based on the combination of measurement type, account data belongs to, and its unique metadata. 

In order to request UDR micro service to process Usage Data and generate UDR, as well as push it to the next step (RC micro service, with either [Static Rating](https://github.com/icclab/cyclops/wiki/Static-rating) or [Rule Engine](https://github.com/icclab/cyclops/wiki/Rule-engine)), send the following [command](https://github.com/icclab/cyclops/wiki/Executing-commands):

    {
        "_class": "GenerateUDR",
        "broadcast": true,
        "from": 0,
        "to": 1514764799
    }

This way you can control the time period of UDR generation, by sending those commands with consecutive <code>from</code> and <code>to</code> parameters.

### RC micro service
As can be seen in the picture above, RC micro service consists of the following two components:

#### Rating function
Once UDR publishes usage data records over RabbitMQ, it's the rating function that takes care of calculating charge data records. You can either use included [Static rating] (https://github.com/icclab/cyclops/wiki/Static-rating) micro service, [Rule engine] (https://github.com/icclab/cyclops/wiki/Rule-engine) with your own pricing strategies, or write your own. 

#### CDR micro service
Rating function is also responsible for sending created charge data records to CDR micro service, which continues by persisting them into the time series database, as well as making them available over RESTful API [queries](https://github.com/icclab/cyclops/wiki/API-guide).

### Billing micro service
There are currently two ways how to invoke an invoice generation:

##### With Rule engine
If you've deployed a rule engine you can simply [send a command](https://github.com/icclab/cyclops/wiki/Executing-commands) to Billing micro service with the following format:

    {  
        "_class": "BillRequest",
        "subject": "martin",
        "from": 1465047094,
        "to": 1467639096
    }

Where Billing micro service will ask [Rule engine](https://github.com/icclab/cyclops/wiki/Rule-engine) to prepare an account statement for the specified subject, over the specified time window and by using predefined set of rules.

Created bill will be automatically stored and made available to you over RESTful API [queries](https://github.com/icclab/cyclops/wiki/API-guide).

If you are running a federated use case scenario (multiple providers and different name spaces of user accounts) you can also provide a <code>linked</code> parameter which takes an array of account names, in order for them to be included in a final bill.

##### Without Rule engine
If you decide not to use a rule engine and [configure](https://github.com/icclab/cyclops/wiki/Configuration#influxdb) Billing micro service to use the same database as CDR micro service, then you will be able to generate invoices locally too.

In order to do that simply [send a command](https://github.com/icclab/cyclops/wiki/Executing-commands) to Billing micro service with the following format:

    {  
        "_class": "LocalBillRequest",
        "subject": "martin",
        "from": 1465047094,
        "to": 1467639096
    }