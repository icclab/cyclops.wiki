## Prerequisites
Now that you have [installed](https://github.com/icclab/cyclops/wiki/Dependencies), [configured](https://github.com/icclab/cyclops/wiki/Configuration) and [deployed](https://github.com/icclab/cyclops/wiki/Deployment) the RCB Cyclops framework, you can proceed with the Rating-Charging-Billing workflow.

## Usage
Based on your underlying system, whether you are measuring CloudStack or OpenStack - both being IaaS, or you have developed your [own collector](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) for any PaaS, SaaS or IoT scenario, all events and usage records will be processed and persisted by UDR micro service.

## Rating, Charging and Billing

Every single core micro service is [listening](https://github.com/icclab/cyclops/wiki/Configuration#rabbitmq) on two queues, one being [data queue](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) and second designated for execution of predefined [commands](https://github.com/icclab/cyclops/wiki/Executing-commands).

![](http://icclab.github.io/cyclops/assets/images/architecture_core_rate.png)

### UDR
In case of UDR micro service, usage data records are being stored into InfluxDB time series database and based on developer's [preference](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) pushed onto RabbitMQ for further processing.

The usage data records are made available to you via RESTful API [paginated queries](https://github.com/icclab/cyclops/wiki/API-guide) and more domain specific APIs, as well as batch processing "flush" commands are to come.

### RC

### Billing