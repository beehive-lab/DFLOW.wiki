# Protocol

All messages between client and on-board begin with a command (e.g `data`) followed by a colon and then a number of parameters separated by colons.

##### Retrieving Data from on-board

The on-board collects data about the bike from the can-bus, decodes it, and makes it available for the client to request. The protocol for this is defined below. 

**Client request**

The layout for a client request for data is structured: `data:<data_identifier>:<time_period>`

* `data` specifies the type of request (this is a request for data)
* `<data_identifier>` identifies the type of data being requested e.g AIR_TEMPERATURE, LEAN_ANGLE etc...
* `<time_period>` states the time period (beginning from receipt of the message) in seconds for which this data should be collected 

An example request for air temperature data over 10 seconds would look like: `data:AIR_TEMPERATURE:10`

**on-board response**

The layout for the on-board's response to a client data request is structured:

`data:<data_identifier>:<data_1>:<data_1_timestamp>:...:<data_n>:<data_n_timestamp>`

* `data` specifies the type of response (this is a data response)
* `<data_identifier>` identifies the type of data being sent e.g AIR_TEMPERATURE, LEAN_ANGLE etc...
* `<data_n>` is n'th data value recorded by the on-board during the time period requested
* `<data_n_timestamp>` is the timestamp when the n'th data value was recorded (hex encoded unix timestamp?)


An example response to an air temperature request over 5 seconds might look like: `value:AIR_TEMPERATURE:34:6054BB80:34:6054BB81:36:6054BB81` depending on the sampling interview