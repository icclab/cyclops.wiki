## Usage collector
Registering your own data structures goes hand in hand with [write your own collector](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) guide.

## Mapping interface
Most likely you will be extending UDR micro service as it is the entry point of the RCB Cyclops framework. However, if you are playing with the Open Source code, you can use this guide for other micro services as well.

First, navigate to

    core/udr/src/main/java/ch/icclab/cyclops/consume/data/model

and create a new class that implements <code>DataMapping</code> interface. The name of the class corresponds with <code>_class</code> mandatory JSON field.

#### getTimeField
Specify which field in your JSON

#### getTimeUnit

#### getTagNames

#### shouldPublish

#### doNotBroadcastButRoute

## Example