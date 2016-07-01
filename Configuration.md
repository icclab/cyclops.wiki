## Installation
Before any configuration can take place you need to make sure all dependencies are [installed](https://github.com/icclab/cyclops/wiki/Dependencies).

## Configuration
For RCB Cyclops framework and its individual micro services (UDR, RC and Billing) to function properly, the following needs to be configured. If you are running the whole framework on the same machine as its dependencies, you don't need to configure anything, as defaults (localhost) will be used.

In case that you are running the framework in a distributed manner, you will need to update configuration files of individual micro services to reflect your deployment. You can always find configuration files in the <code>config</code> subdirectories. For example UDR micro service would have configuration located at <code>cat core/udr/config/udr.conf</code>

### Server port

### InfluxDB

### RabbitMQ