## Run everything
Once the individual micro services have been configured (or left untouched for using defaults), you can start all components via:

* <code>bash start_cyclops.sh</code>

Which will run all micro services in *nohup* background mode, allowing you to close the terminal.

To make sure everything is running correctly either consult <code>nohup.out</code> console output, or if logging is [enabled](https://github.com/icclab/cyclops/wiki/Logging), check out <code>/var/log/cyclops/</code> directory.

Now it is time to start the usage collection process, either by writing [your own](https://github.com/icclab/cyclops/wiki/How-to-write-your-own-collector) or by using one that has been already developed for you (see the sidebar).

In order to terminate micro services just run the following command:

* <code>bash stop_cyclops.sh</code>