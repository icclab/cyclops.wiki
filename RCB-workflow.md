## Prerequisites
Now that you have [installed](https://github.com/icclab/cyclops/wiki/Dependencies), [configured](https://github.com/icclab/cyclops/wiki/Configuration) and [deployed](https://github.com/icclab/cyclops/wiki/Deployment) the RCB Cyclops framework, you can proceed with the Rating-Charging-Billing workflow.

## Usage
Based on your underlying system, whether you are measuring CloudStack or OpenStack - both being IaaS, or you have developed your [own collector](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) for any PaaS, SaaS or IoT scenario, all events and usage records will be processed and persisted by UDR micro service.

## Rating, Charging and Billing
Every core micro service is [listening](https://github.com/icclab/cyclops/wiki/Configuration) on two queues, one being [data queue](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) and second meant for execution of predefined [commands](https://github.com/icclab/cyclops/wiki/Executing-commands).

In case of UDR micro service, usage records are stored into InfluxDB time series database and based on developer's [preference](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) pushed into the next 

### UDR

### RC

### Billing