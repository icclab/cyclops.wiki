## Run everything
Once the individual micro services have been configured (or left untouched for using defaults), you can start all components via:

* <code>bash start_cyclops.sh</code>

Which will run all micro services in *nohup* background mode, allowing you to close the terminal.

To make sure everything is running correctly either consult <code>nohup.out</code> console output, or if logging is [enabled](https://github.com/icclab/cyclops/wiki/Logging), check out <code>/var/log/cyclops/</code> directory.

In order to terminate micro services just run the following command:

* <code>bash stop_cyclops.sh</code>