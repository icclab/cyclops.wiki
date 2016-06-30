## Quick install
If you intend to run everything in the same machine just execute the following `bash install_dependencies.sh`

## Individual scripts
You can of course deploy all micro services on separate machines and only install subset of dependencies by using the following installation scripts (for Ubuntu/Debian).

### Environment
Individual micro services require Java 8 to run properly and Maven 3 if you decide to re-compile the source code. To install both just run the following script: `bash install/install_mvn_java.sh`

### Time series database
The RCB Cyclops framework stores all time series data sets in InfluxDB, so you will need an access to InfluxDB server, either by using available cloud offerings, or by installing `bash install/install_influxdb.sh`

### Exchanges and queues
The communication between individual micro services is done over AMQP, by utilising exchanges and queues, for which you will need a RabbitMQ server. You can install one by executing `bash install/install_rabbitmq.sh` and binding all things together via `bash setup_bindings.sh`

### Relational database
Some micro services such as CloudStack collector and Rule engine also require an access to rational database. Even though you can deploy and use any backend database (by providing credentials to Hibernate), the default database is PostgreSQL, which you can install by `install_postgresql.sh`

Do not forget that if you are deploying PostgreSQL on a remote server, you will need to open default port 5432 and enable remote connections via editing _/etc/postgresql/9.3/main/postgresql.conf_ and adding `host  all  all 0.0.0.0/0 md5`, as well as _/etc/postgresql/9.3/main/postgresql.conf_ with `listen_addresses = '*'`