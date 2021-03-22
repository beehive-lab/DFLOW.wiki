# Protocol

All messages between client and on-board begin with a command (e.g `stream-bike-sensor-data`) followed by a colon and then a number of parameters separated by colons.

## Streaming Data from on-board

The on-board collects data about the bike from the can-bus, decodes it, and makes it available for the client to request.

**Client data-stream request**

The layout for a client request to stream data from the on-board is structured: `stream-bike-sensor-data:<data_identifier_1>:...:<data_identifier_n>:<start/stop>`

* `stream-bike-sensor-data` specifies the type of request (this is a request to stream data)
* `<data_identifier>` identifies the type of data being requested e.g AIR_TEMPERATURE, LEAN_ANGLE etc...
* `<start/end>` whether to start streaming data or stop streaming data.

An example request to begin streaming AIR_TEMPERATURE and LEAN_ANGLE data from the on-board would look like: `data:AIR_TEMPERATURE:LEAN_ANGLE:start`

When the client wishes to end the stream they simply send a stop request. 

`data:AIR_TEMPERATURE:stop` tells the on-board to stop streaming AIR_TEMPERATURE. 
NOTE: In this example the on-board will continue streaming any other data types except AIR_TEMPERATURE

**on-board response**

The layout for the on-board's response to a client data request is structured:

`stream-bike-sensor-data:<identifier_1>:<data_1>:<timestamp_1>:...:<identifier_n>:<data_n>:<timestamp_n>:`

* `stream-bike-sensor-data` specifies the type of response (this is a data response)
* `<identifier_1>` identifies the type of data being sent e.g AIR_TEMPERATURE, LEAN_ANGLE etc...
* `<data_n>` is n'th data value recorded by the on-board during the time period requested
* `<data_n_timestamp>` is the timestamp when the n'th data value was recorded (hex encoded unix timestamp?)


An example response to an air temperature request might look like: `stream-bike-sensor-data:AIR_TEMPERATURE:34:6054BB80:LEAN_ANGLE:34:6054BB81` depending on the sampling interview

NOTE: connection is not closed when data-stream is stopped