## Installation
Before any configuration can take place you need to make sure all dependencies are [installed](https://github.com/icclab/cyclops/wiki/Dependencies).

If you want to have logging enabled, consult this [guide](https://github.com/icclab/cyclops/wiki/Logging).

## Configuration
For RCB Cyclops framework and its individual micro services (UDR, RC and Billing) to function properly, the following needs to be configured. If you are running the whole framework on the same machine as its dependencies, you don't need to configure anything, as defaults (localhost) will be used.

In case that you are running the framework in a distributed manner, you will need to update configuration files of individual micro services to reflect your deployment. You can find these files in the <code>config</code> subdirectories. Like for example with UDR it is <code>core/udr/config/udr.conf</code>

### Server port
All micro services are offering RESTful API either over <code>address:port</code> directly, or by registering to the load balancer. In any case, they are listening on a port that is specified in the configuration file:

* **ServerHTTPPort**=_portnumber_

If you are orchestrating instantiation of individual services yourself, you can specify the port on the command line by passing it a numeric parameter (read more in [deployment guide](https://github.com/icclab/cyclops/wiki/Deployment)).

### InfluxDB
Because of the nature of ingested and processed data the RCB Cyclops is working with time series databases. Once again, if you are running everything on the same machine and this database is accessible over localhost, you don't need to configure anything. 

On top of the regular connection settings, these specific configuration parameters are present:

* **InfluxDBTSDB**=_cyclops.name_ - database where time series data will be stored
* **InfluxDBDefaultMeasurement**=_unknown_ - name if <code>_class</code> field is omitted
* **InfluxDBPageSizeLimit**=_500_ - page limit size to guarantee performant queries

### RabbitMQ
It is paramount to set up RabbitMQ and its binding properly, as all RCB Cyclops micro services rely on it. During the installation process RabbitMQ is installed as well as bind, so if you are running everything together and RabbitMQ is being accessed over localhost, you don't need to configure anything.

However, if you decide to host the RabbitMQ on separate server, you will need to bind it via

* <code>bash install/setup_bindings.sh address port</code>

And configure individual core micro services (as well as your usage collectors) to connect to this RabbitMQ installation. To understand more about how individual flow of communication happens (data published on exchanges and consumed over queues) inspect <code>setup_bindings.sh</code> script.

In case that you decided to access RabbitMQ remotely, UDR, RC (Rate and CDR), as well as Billing micro services will have to know about the new location via their configuration files.

On top of the regular connection settings, these specific parameters are present for publishing

* **PublisherDispatchExchange**=_cyclops.name.dispatch_
* **PublisherBroadcastExchange**=_cyclops.name.broadcast_
* **PublisherByDefaultDispatchInsteadOfBroadcast**=_false_
* **PublisherIncludeAlsoUnknown**=_false_

If you are unsure what these parameters mean, please consult the [write your own collector](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) guide.

And these for consuming:
* **ConsumerDataQueue**=_cyclops.name.consume_
* **ConsumerCommandsQueue**=_cyclops.name.commands_

In order to understand more about how consuming queues work, please refer to [data structures](https://github.com/icclab/cyclops/wiki/Incoming-data-structures) and [custom commands](https://github.com/icclab/cyclops/wiki/Executing-commands) guides.