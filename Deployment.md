## Run everything
Once the individual micro services have been configured (or left untouched for using defaults), you can start all components via:

* <code>bash start_cyclops.sh</code>

Which will run all micro services in *nohup* background mode, allowing you to close the terminal.

To make sure everything is running correctly either consult <code>nohup.out</code> console output, or if logging is [enabled](https://github.com/icclab/cyclops/wiki/Logging), check out <code>/var/log/cyclops/</code> directory.

Now it is time to start the usage collection process, either by writing [your own](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) or by using one that has been already developed for you (see the sidebar).

In order to terminate micro services just run the following command:

* <code>bash stop_cyclops.sh</code>

## Run separately
If you decide to run individual micro services separately, or you want to orchestrate them in a distributed manner, make sure all [configuration files](https://github.com/icclab/cyclops/wiki/Configuration) are up to date and point where you have InfluxDB and RabbitMQ servers.

All the micro services follow the same way of execution, where you can simply invoke the following command:

* <code>java -jar microservice.jar configuration.conf [port]</code>

You will find each micro service precompiled as an embedded JAR file inside of <code>bin</code> subdirectories.

### Compile from source
If you've changed the source code, or you simply cannot use precompiled binary files (which were made available for Ubuntu/Debian) you can easily recompile everything. To do so, please navigate into respective subfolders and either use <code>scripts/compile.sh</code> script or execute the following:

* <code>mvn dependency:tree</code>
* <code>mvn package assembly:single</code>