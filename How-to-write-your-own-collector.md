## Design
With RCB Cyclops framework you have generally two options - you may decide to develop a standalone usage collector that is only supposed to send out metrics, and later UDR micro service will process them. Or you can very well select to create those usage records directly in your collector and only feed the UDR micro service with these records.

As example we could use included CloudStack and OpenStack Event collection micro services. If you deploy CloudStack usage collector, it will feed UDR micro service with usage data records directly, where if you run OpenStack Event collection, it will only send collected events into UDR micro service which will be responsible for usage data records creation.

So, how you decide to design your own usage collection service is totally up to you. 

## Communication
It is highly recommended to push data to RCB Cyclops over RabbitMQ, but if it is really necessary you can also utilise HTTP RESTful [data ingestion](https://github.com/icclab/cyclops/wiki/API-guide#data-ingestion). Your first point of contact will be UDR micro service, that will be consuming available data frames over a predetermined [queue](https://github.com/icclab/cyclops/wiki/Configuration#rabbitmq).

## Format
In order to guarantee that data ingestion functions as expected, you will be asked to follow the specified JSON structure:

* mandatory <code>_class</code> field
* optional <code>time</code> field
* recommended <code>account</code> field
* recommended <code>usage</code> field
* plus any other fields you decide to include

#### Compulsory field
The only required and at all times mandatory field is <code>_class</code>, which represents an object representation and has to be always specified. This field is later reused and communicated over many different layers of the overall Rating-Charging-Billing workflow, between all the utilised micro services.

#### Timestamp
If you decide to provide also a time field, it needs to be in _Long_ digital representation and not as a _String_ text. What name you use is completely up to you, as you will need to let us know by implementing an [interface](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) in UDR micro service.

In case that you omit this time field, a timestamp will be generated on a data frame delivery fully automatically.

#### Recommended fields
The UDR micro service is capable of persisting any JSON messages, even nested ones. However, it is still a good practice to include an <code>account</code> _String_ field, as well as <code>usage</code> _Double_ value.

Whether you decide to call them this way is up to you, but we highly recommend it in case that you will be utilising the Static rating micro service as rating function, and a LocalBillRequest as account settlement command, as both of them are configured to use _account_ and _usage_ fields by default.

#### Example
Here you can see an example of DigitalOcean CPU usage
    
    {  
        "_class": "ExternalUDR",
        "time": 1467642128,
        "account": "martin",
        "source": "DigitalOceanCPU",
        "usage": 20
    }

#### Batch ingestion
It is highly recommended to push data in batches, where number of included data points is completely up to you. You don't have to configure anything, all the micro services are capable of batch processing. Do not forget that if you are running multiple micro service instances, every JSON array is only processed by one of the instances, effectively enabling you to split the load, let's say of 20'000 records in 5 batches of 4'000, where 5 UDR services would consume those records in parallel.

    [
        {  
            "_class": "ExternalUDR",
            "time": 1467642128,
            "account": "martin",
            "source": "DigitalOceanCPU",
            "usage": 20
        },
        {  
            "_class": "ExternalUDR",
            "time": 1467642129,
            "account": "martin",
            "source": "DigitalOceanRAM",
            "usage": 512
        }
    ]

#### Event processing
Imagine you want to push events into UDR micro service and then process it with a command. As long as your JSON messages have <code>_class</code> field, everything will be persisted and made available automatically. Then if you want to have different than default behaviour, simply register your [data structure](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) and potentially implement command that will [process](https://github.com/icclab/cyclops/wiki/Executing-commands) those events for you.