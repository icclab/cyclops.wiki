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
Return <code>TimeUnit</code> of the respective timestamp field, or <code>null</code> if you want to have default behaviour (seconds).

#### getTagNames
Return <code>List\<String\></code> including tag names of your JSON message, or <code>null</code> if everything should be persisted as fields. To understand the difference between tags and fields, please read the [following article](https://blog.zhaw.ch/icclab/influxdb-design-guidelines-to-avoid-performance-issues/).

#### shouldPublish

#### doNotBroadcastButRoute

## Example