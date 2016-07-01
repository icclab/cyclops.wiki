## Set up
Understanding what is happening with the micro services is very important and for that reason RCB Cyclops offers an advanced logging.

In order to enable logging for the whole framework, first you need to run the following command

* <code>bash setup_logging.sh</code>

Which will set up logging structure for UDR, RC (Rate and CDR) and Billing micro services. Log files will are then stored in <code>/var/log/cyclops/</code> folder.

If you are running the framework in a distributed manner, you can always set up logging just for that micro service separately. To do so just run <code>bash install/setup_logging.sh</code> 

## Structure
