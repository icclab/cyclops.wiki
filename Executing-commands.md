## Configuration
Every micro service is listening on two [RabbitMQ](https://github.com/icclab/cyclops/wiki/Configuration#rabbitmq) queues, one for data ingestion and second for command execution.

## Command execution
You could ask why do we need commands at all? As we may be running more than just one instance of the individual micro services, or we might want to control the flow of the data (like batch processing with "flush" commands), we need to make sure only one micro service executes the following command.

In order to execute your desired command, simply send a valid JSON command over micro service's RabbitMQ commands queue, specified in your [configuration file](https://github.com/icclab/cyclops/wiki/Configuration#rabbitmq), or via [HTTP](https://github.com/icclab/cyclops/wiki/API-guide#commands).

As an example you could take Billing micro service's [invoice generation](https://github.com/icclab/cyclops/wiki/RCB-workflow#billing-micro-service) commands.

## Develop your own
If you decide to implement your own command, first select which micro service should be executing it. Let's say you are designing an event processing command for your UDR micro service, then proceed by creating a new class that inherits from <code>Commands</code> parent class, has name that corresponds with <code>_class</code> JSON field, and Java class file is located in:

    /core/udr/src/main/java/ch/icclab/cyclops/consume/command/model/

Now you can start developing your command and if you need to pass some arguments, simply register them in the Java class the same way as you would do it in a POJO class, where those object variables will be filled based on their corresponding JSON fields, or left as null/defaults.

#### InfluxDB
We will be providing couple of tools for you, one of which is standardised interface for time series data operations.

##### QueryBuilder
To access time series data you will need to create a query builder with measurement's <code>name</code>

    QueryBuilder query = new QueryBuilder(name);

Because a builder pattern is utilised, you can continue and add another statements:

* <code>select(String ... fields);</code>
* <code>where(String key, Object value);</code>
* <code>where(String key, String delimiter, Object value);</code>
* <code>and(String key, Object value);</code>
* <code>and(String key, String delimiter, Object value);</code>
* <code>timeFrom(Long time, TimeUnit unit);</code>
* <code>afterTime(Long time, TimeUnit unit);</code>
* <code>timeTo(Long time, TimeUnit unit);</code>
* <code>beforeTime(Long time, TimeUnit unit);</code>
* <code>groupBy(String ... keys);</code>
* <code>orderDesc();</code>
* <code>limit(Integer lmt);</code>
* <code>offset(Integer off);</code>
* <code>count(String field);</code>
* <code>sum(String field);</code>

It is not necessary to specify <code>select(*)</code> as all fields are returned by default, only use <code>select</code> method to slice data, where the same applies to default ascending order.

This is just one of the possible examples:

    QueryBuilder query = new QueryBuilder("OpenStackCeilometerCPU");
    query.timeFrom(1451650521, TimeUnit.SECONDS);
    query.timeTo(1467375357, TimeUnit.SECONDS);
    query.where("account", "martin");
    query.and("usage", ">", 15);

##### Executing and parsing
The next logical step is to execute prepared query and parse its result.

    InfluxDBClient client = new InfluxDBClient();
    InfluxDBResponse response = client.executeQuery(builder);

<code>InfluxDBResponse</code> object offers you many ways how to access/parse retrieved response:
* <code>String getTableAsJson();</code>
* <code>String getListOfObjectsAsJson();</code>
* <code>List getAsListOfType(Class clazz);</code>
* <code>List\<Map\> getListOfObjects();</code>

You can also pass a list of query builders into <code>client.executeQuery()</code> if you know you will be doing multiple queries at the same time.

##### Creating databases
If you decide to persist data sets programatically, start with database creation

* <code>createDatabases(String ... names);</code>

##### Persisting data sets
There are two ways how to persist data points into underlying database, either point by point

* <code>persistSinglePoint(Point.Builder builder);</code>

or by using batch processing

* <code>persistContainer(BatchPointsContainer container);</code>

where adding points looks like this

* <code>addPoint(Point.Builder builder);</code>

Make sure tags and fields are never <code>null</code>.

#### RabbitMQ
In order to send messages to micro service's exchanges programatically use <code>Messenger</code> class, where you have these two methods available

* <code>broadcast(Object content);</code>
* <code>publish(Object content, String routing);</code>

Where the first one is connected to <code>fanout</code> and the second one to <code>direct</code> exchange. When passing object as argument, do it in a raw format and don't transform it to JSON as that will be done automatically for you.

However, if you are executing commands over [RESTful API](https://github.com/icclab/cyclops/wiki/API-guide#commands) and not by using asynchronous RabbitMQ, you will also have an option to return JSON representation of specified object

* <code>restful(Object content);</code>

## Example
A command that looks into database based on provided parameters and forwards the response to micro service's broadcast exchange and reacts to JSON message on [commands queue] (https://github.com/icclab/cyclops/wiki/Configuration#rabbitmq)

    {  
        "_class": "BroadcastUsersData",
        "measurement": "OpenStackCeilometerCPU",
        "account": "martin"
    }

would be placed in <code>consume/command/model/</code> and would look like

    import ch.icclab.cyclops.consume.command.Command;
    import ch.icclab.cyclops.timeseries.InfluxDBClient;
    import ch.icclab.cyclops.timeseries.QueryBuilder;
    import ch.icclab.cyclops.publish.Messenger;
    import java.util.List;
    import java.util.Map;

    public class BroadcastUsersData extends Command{
        private String measurement;
        private String account;

        @Override
        protected void execute() {
            QueryBuilder query = new QueryBuilder(measurement).where("account", account);
            List<Map> list = InfluxDBClient.getInstance().executeQuery(query);
            Messenger.getInstance().broadcast(list);
        }
    }