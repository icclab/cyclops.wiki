### Prerequisites
* Java 8 and Maven 3
* InfluxDB and RabbitMQ
* How to [install everything locally](https://github.com/icclab/cyclops/wiki/Dependencies) all at once

### Core components
The RCB Cyclops framework is a collection of UDR, RC and Billing micro services
* [Configuration](https://github.com/icclab/cyclops/wiki/Configuration) and [deployment](https://github.com/icclab/cyclops/wiki/Deployment)
* Auditing and [logging structure](https://github.com/icclab/cyclops/wiki/Logging)
* HTTP RESTful [API interface guide](https://github.com/icclab/cyclops/wiki/API-guide)
* Rating, Charging and Billing [workflow](https://github.com/icclab/cyclops/wiki/RCB-workflow)
* How to [register your own](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) data structures
* How to [write and execute](https://github.com/icclab/cyclops/wiki/Executing-commands) your own commands
* What to do when something is [not working](https://github.com/icclab/cyclops/wiki/Troubleshooting) as advertised

### Usage collectors
* [CloudStack](https://github.com/icclab/cyclops/wiki/CloudStack)
* [OpenStack Events](https://github.com/icclab/cyclops/wiki/OpenStack-Events)
* [OpenStack Ceilometer](https://github.com/icclab/cyclops/wiki/OpenStack-Ceilometer)
* How to [add your own](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) collector

### Supporting services
* [Static rating](https://github.com/icclab/cyclops/wiki/Static-rating) - used in RC micro service as a rating function
* [Rule engine](https://github.com/icclab/cyclops/wiki/Rule-engine) - write your own pricing strategies
* [Autoscaler](https://github.com/icclab/cyclops/wiki/Autoscaler) - autonomously scaling in and out
* [Dashboard](https://github.com/icclab/cyclops/wiki/Dashboard) - visualisation and forecasting
* [Load balancer](https://github.com/icclab/cyclops/wiki/Load-balancer) - forwarding requests to micro services

### Example scenarios
* [CloudStack](https://github.com/icclab/cyclops/wiki/CloudStack-scenario)
* [OpenStack Ceilometer](https://github.com/icclab/cyclops/wiki/Ceilometer-scenario)
* [OpenStack Events](https://github.com/icclab/cyclops/wiki/OpenStack-Events-scenario)