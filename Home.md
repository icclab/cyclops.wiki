### Prerequisites
* Java 8 and Maven 3
* InfluxDB, Hibernate and RabbitMQ
* How to [install everything locally](https://github.com/icclab/cyclops/wiki/Dependencies) all at once

### Collectors
* CloudStack
* OpenStack Events
* OpenStack Ceilometer
* How to add your own collector

### Core components
The RCB Cyclops framework is a collection of UDR, RC and Billing micro services
* Configuration and deployment
* Logging structure and auditing
* HTTP RESTful API interface guide
* Rating, Charging and Billing workflow
* How to register your own data structures
* How to write and execute your own commands

### Supporting services
* Static rating - used in RC micro service as a rating function
* Rule engine - write your own pricing strategies
* Autoscaler - autonomously scaling in and out
* Dashboard - visualisation and forecasting
* Load balancer - forwarding requests to micro services