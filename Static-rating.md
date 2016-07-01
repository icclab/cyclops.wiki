## Preparation
First make sure you've followed the [installation](https://github.com/icclab/cyclops/wiki/Dependencies) and [configuration](https://github.com/icclab/cyclops/wiki/Configuration) guides.

## Specify your own rates
You can specify different static rates for classes of your selection, as well as default rate for the rest. To do so, just open the <code>config/rate.conf</code> file and start editing defaults and adding your own rates in the following format (one per line):

* **Class**=_rate_

What happens behind the scenes, how are classes recognised (based on JSON messages with <code>_class</code> field), as well as where created charge records go, all of it is explained in the Rating-Charging-Billing [workflow guide](https://github.com/icclab/cyclops/wiki/RCB-workflow).

## Deployment
and [deployment](https://github.com/icclab/cyclops/wiki/Deployment) 
