## Installation
Openstack collector is written in Java 8 and requires connection to RabbitMQ. To install these dependencies please consult the [installation page](https://github.com/icclab/cyclops/wiki/Dependencies).

### Relational database
Openstack collector also requires an access to rational database. Even though you can deploy and use any backend database, the default database is PostgreSQL, which you can install and set up with 

    cd install
    bash install_postgresql.sh
    bash create_database.sh

Do not forget that if you are deploying PostgreSQL on a remote server, you will need to open default port 5432 and enable remote connections via editing the following files

Adding `host  all  all 0.0.0.0/0 md5` to _/etc/postgresql/9.3/main/postgresql.conf_

Adding `listen_addresses = '*'` to _/etc/postgresql/9.3/main/postgresql.conf_ 

### Configuration
For Openstack collector to function properly you will need to edit <code>config/openstack_event.conf</code> file and specify your Openstack settings, as well as RabbitMQ and Hibernate connection settings, both of which can be accessed remotely.

Even though the <code>config/openstack_event.conf</code> file is commented, it is still important to pay attention to:

* **OpenstackCollectorEventStart**=_powering-on_
* **OpenstackCollectorEventSpawn**=_spawning_
* **...**

You can also specify what is the first day of import by providing _YYYY-MM-DDTHH:MM:SS_ date:

* **OpenstackFirstImportDate**=_2016-05-15T20-18-13_

If you are running RabbitMQ and Hibernate (PostgreSQL) on the same machine as Openstack collector, then you can left other configuration parameter untouched, as they already point to the localhost.

### Bindings
Before starting Openstack event collection it is paramount to bind its exchanges to the RCB Cyclops queues as well as Cyclops queue to the "nova" exchange(the exchange can be reached on the sever with Openstack deployment). In order to do so simply run the following script:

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