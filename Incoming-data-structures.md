## Usage collector
Registering your own data structures goes hand in hand with [write your own collector](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) guide.

## Mapping interface
Most likely you will be extending UDR micro service as it is the entry point of the RCB Cyclops framework. However, if you are playing with the Open Source code, you can use this guide for other micro services as well.

First, navigate to

    core/udr/src/main/java/ch/icclab/cyclops/consume/data/model

and create a new class that implements <code>DataMapping</code> interface. The name of the class needs to correspond to the <code>_class</code> field of your JSON messages.

#### getTimeField
Return <code>String</code> name of the JSON field that holds <code>Long</code> timestamp, or <code>null</code> if you want to have timestamp generated for you automatically.

#### getTimeUnit
Return <code>TimeUnit</code> of the respective timestamp field, or <code>null</code> if you want to have default behaviour (automatic generation is based on milliseconds).

#### getTagNames
Return <code>List\<String\></code> including tag names of your JSON message, or <code>null</code> if everything should be persisted as fields. To understand the difference between tags and fields, please read the [following article](https://blog.zhaw.ch/icclab/influxdb-design-guidelines-to-avoid-performance-issues/).

#### preProcess
In case that you need to preprocess, harmonise or simply update incoming data frames, you can do so by implementing function that takes <code>Map original</code> parameter, and returns <code>Map</code> object. This could prove to be useful if your system is sending time stamps as Strings and you need to convert them into Long first. If you don't want to preprocess your data frames, simply return <code>null</code> and the original object will be used instead.

#### shouldPublish
Return <code>true</code> if your preference is to automatically publish incoming data frames to micro service's exchange, once they have been successfully persisted in time series database. This can be useful for cases of stream processing.

A rule of thumb is that if you are ingesting Usage Records records in UDR micro service and generating UDR records via GenerateUDR command, then you should have stream processing for this data frame set to <code>false</code>.

#### doNotBroadcastButRoute
Based on your preference in the previous method, you can select whether you want to have messages published over micro service's broadcast exchange (if returning <code>false</code>), or sent out using a routing key (class name) to its dispatch exchange (for <code>true</code>).

## Usage Data
An example would be a Usage Data class for UDR micro service, that corresponds to the following JSON:

    {  
        "_class": "OpenStackCeilometerCPU",
        "time": 1467642128,
        "account": "martin",
        "usage": 20,
        "unit": "s",
        "metadata":{  
            "project_id":"1",
            "resource_id":"A"
        },
    }

Here we are specifying that class in question is <code>ExternalUDR</code>, numeric time field is <code>time</code> in <code>TimeUnit.SECONDS</code>, and we want to have <code>account</code> stored as tag (everything else as fields). Also, our preference is to publish this UDR to the next step by broadcasting it over RabbitMQ exchange. 

    import ch.icclab.cyclops.consume.data.DataMapping;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.concurrent.TimeUnit;
    
    public class ExternalUDR implements DataMapping {
        @Override
        public String getTimeField() {
            return "time";
        }
    
        @Override
        public TimeUnit getTimeUnit() {
            return TimeUnit.SECONDS;
        }
    
        @Override
        public List<String> getTagNames() {
            List<String> list = new ArrayList<>();
            list.add("account");
            return list;
        }

        @Override
        public Map preProcess(Map original) {
            return null;
        }
    
        @Override
        public Boolean shouldPublish() {
            return true;
        }
    
        @Override
        public Boolean doNotBroadcastButRoute() {
            return false;
        }
    }

## Next steps
After this point you will need to recompile selected micro service and redeploy everything, to do so read the [following guide](https://github.com/icclab/cyclops/wiki/Deployment#compile-from-source).

If the compilation fails, or your mapping doesn't work, make sure you are implementing mentioned interface, class name corresponds to <code>_class</code> field and Java class is located as instructed above.