## Design
At first, it is important to understand how flexible the RCB Cyclops framework really is. You may decide to develop a standalone usage collector that is only supposed to send out metrics, and later UDR micro service will process them. Or you can very well select to create those usage records directly in your collector and only feed the UDR micro service with these records.

As example we could use included CloudStack and OpenStack Event collection micro services. If you deploy CloudStack usage collector, it will feed UDR micro service with usage data records directly, where if you run OpenStack Event collection, it will only send collected events into UDR micro service which will be responsible for usage data records creation.

So, how you decide to design your own usage collection service is totally up to you. 

## Communication

## Format
