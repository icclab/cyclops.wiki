## Preparation
First make sure you've followed the [installation](https://github.com/icclab/cyclops/wiki/Dependencies) and [configuration](https://github.com/icclab/cyclops/wiki/Configuration) guides.

## Specify your own rates
You can specify different static rates for classes of your selection, as well as default rate for the rest. To do so, just open the <code>config/rate.conf</code> file and start editing defaults and adding your own rates in the following format (one per line):

    Class=rate

Like for example with default rate and CloudStackIPUsageData:

    DefaultRate=0.5
    CloudStackIPUsageData=0.75

## Deployment
The Static rating micro service is part of the core RCB Cyclops framework and therefore can be easily deployed using the following [guide](https://github.com/icclab/cyclops/wiki/Deployment).

## Extensibility
Generally what we are doing here is a simple rating function, which we implemented it in Java, expecting data on RabbitMQ queue which we bind with UDR exchange, and publishing calculated records back via its exchange we bind with CDR data queue.

If you follow these steps you can write your own rating function (in a language of your choosing) and simply connect it to the whole Rating-Charging-Billing [workflow](https://github.com/icclab/cyclops/wiki/RCB-workflow).

If you are developing your own usage collector, you may be interested in reading more about the class identification in the following [tutorial](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector).

We will be releasing a [Rule engine](https://github.com/icclab/cyclops/wiki/Rule-engine) in the upcoming months, that will allow for generic business processes and flexible pricing strategies.