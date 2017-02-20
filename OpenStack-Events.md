## Installation
Openstack collector is written in Java 8 and requires connection to RabbitMQ and InfluxDB. To install these dependencies please consult the [installation page](https://github.com/icclab/cyclops/wiki/Dependencies).

### Configuration
For Openstack collector to function properly you will need to edit <code>config/openstack_event.conf</code> file and specify your Openstack settings, as well as RabbitMQ and Influxdb connection settings, both of which can be accessed remotely.

Even though the <code>config/openstack_event.conf</code> file is commented, it is still important to pay attention to:

* **OpenstackCollectorEventRun**=_active_
* **OpenstackCollectorEventStop**=_stopped_
* **OpenstackCollectorEventPause**=_paused_
* **OpenstackCollectorEventDelete**=_deleted_
* **OpenstackCollectorEventSuspend**=_suspended_

These fields are responsible for mapping meters with particular events.

You can also specify what is the first time point of import by providing _YYYY-MM-DDTHH:MM:SS_ date:

* **OpenstackFirstImportDate**=_2016-05-15T20-18-13_

Also frequency of usage generation can be specified by providing schedule time in milliseconds.

* **OpenstackCollectorScheduleTime**=_30000_

If you are running RabbitMQ and Influxdb on the same machine as Openstack collector, then you can left other configuration parameter untouched, as they already point to the localhost.

### Bindings
Before starting Openstack event collection it is paramount to bind its exchanges to the RCB Cyclops queues as well as Cyclops queue to the Openstack exhanges:

* **cyclops.openstack.nova.data** -> *exchange*: nova, *key*: conductor
* **cyclops.openstack.neutron.data** -> *exchange*: neutron, *key*: notifications.info
* **cyclops.openstack.cinder.data** -> *exchange*: openstack, *key*: notifications.info

In order to do so simply run the following script:

    bash install/setup_bindings.sh localhost 

### Logging
To have the logging system enabled you need to run the following:

    bash install/setup_logging.sh
  
Then all Openstack event collector logs will be stored in <code>/var/log/cyclops/openstack_events/</code> directory.

## Deployment
Once all prerequisites are installed and collector is configured you can start using it.

### Run the JAR file
In order to run Openstack collector as embedded JAR:

    java -jar bin/openstack_event.jar config/openstack_event.conf

### Compile from the source code
If you want to compile the code on your own and your environment already has Java 8 and Maven 3 present, simply execute the following commands:

    cd scripts
    bash compile.sh
  
You will find the compiled JAR embedded file in the <code>bin</code> subdirectory.