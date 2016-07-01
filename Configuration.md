## Installation
Before any configuration can take place you need to make sure all dependencies are [installed](https://github.com/icclab/cyclops/wiki/Dependencies).

## Configuration
For RCB Cyclops framework and its individual micro services (UDR, RC and Billing) to function properly, the following needs to be configured. If you are running the whole framework on the same machine as its dependencies, you don't need to configure anything, as defaults (localhost) will be used.

In case that you are running the framework in a distributed manner, you will need to update configuration files of individual micro services to reflect your deployment. You can always find configuration files in the <code>config</code> subdirectories. For example UDR micro service would have configuration located at <code>cat core/udr/config/udr.conf</code>

### Server port
All micro services are offering RESTful API either over <code>address:port</code> directly, or by registering to the load balancer. In any case, they are listening on a port that is specified in the configuration file as:

* **ServerHTTPPort**=_portnumber_

If you are writing a scripting support and want to orchestrate deployment yourself, you can specify the port on the command line by passing it a numeric parameter (read more in [deployment guide](https://github.com/icclab/cyclops/wiki/Deployment)).

### InfluxDB

### RabbitMQ