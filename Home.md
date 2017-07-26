```diff
+ We are updating this page due to Cyclops 3.0 release.
```

### [Architecture diagram](https://raw.githubusercontent.com/icclab/cyclops/gh-pages/_site/assets/images/architecture/v3.png)

### Prerequisites
* Java 8 and Maven 3
* PostgreSQL 9.6: set up the database tables as per instructions in `Install/schema.sh`
* RabbitMQ 3.6: set up queues, exchanges and bindings as per instructions in `Install/bindings.sh` 

### Deployment
* Execute `mvn package assembly:single` in UDR, CDR, Coin and Billing folders
* Fill information and credentials in each microservice's configuration file
* Start compiled JARs with their respective configuration file `java -jar service.jar service.conf`

### Usage data
Upload usage data representing consumption of your services/users to the UDR micro service
* via RabbitMQ's queue `cyclops.udr.consume`
* via HTTP POST at `IP:PORT/usage`

Both accept data in JSON and require `metric`, `account`, `usage` and `unit` fields to be present. `Time` field is either provided in milliseconds or generated automatically, where remaining data you might have goes into `data`, as in the example below.

```json
{
  "metric": "Memory",
  "account": "Martin",
  "time": 1493450936000,
  "usage": 1024,
  "unit": "MB",
  "data": {
    "project": "ABC",
    "host": "gentoo"
  }
}
```



### Pricing rules

### Billing rules